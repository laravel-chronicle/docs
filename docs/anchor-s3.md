---
title: S3 Object Lock Adapter
---

# S3 Object Lock Adapter

`laravel-chronicle/anchor-s3` is an [external anchor](./anchoring.md) that writes each checkpoint's digest - `sha256(id . chain_hash . created_at)` - to a **locked, versioned** S3 object. Because the object is write-once (WORM), even an attacker who rewrites the ledger and re-signs every checkpoint with a valid key cannot alter the locked object, so `chronicle:verify --anchors` fails on the tampered checkpoint.

See [External Anchoring](./anchoring.md#the-anchored-value) for what the digest binds and why it cannot be replayed onto another checkpoint.

## Requirements

- PHP 8.2+
- `laravel-chronicle/core` ^1.11
- `aws/aws-sdk-php` ^3.0

```bash
composer require laravel-chronicle/anchor-s3
```

The package auto-registers `AnchorS3ServiceProvider`. Each provider gets its own `Aws\S3\S3Client`, from `AWS_DEFAULT_REGION` and standard AWS credentials. The package's own config (`chronicle-anchor-s3.php`) shapes the defaults of that client; bucket, mode, retention and the provider's `client` options come from the provider entry below. Every key has a default:

| Key | Env var | Default |
|---|---|---|
| `region` | `AWS_DEFAULT_REGION` | `us-east-1` |
| `connect_timeout` | `CHRONICLE_S3_ANCHOR_CONNECT_TIMEOUT` | `2` seconds to connect (anchor-s3 1.2.0 or later) |
| `timeout` | `CHRONICLE_S3_ANCHOR_TIMEOUT` | `5` seconds for a whole request (anchor-s3 1.2.0 or later) |

About the timeouts:

- Without them an S3 call that hangs blocks its caller with no limit: a queue worker anchoring a checkpoint, `chronicle:verify --anchors`, or `chronicle:doctor` in a deploy script. Before 1.2.0 the client had no timeouts.
- The SDK retries a failed call, so one call can take a few times the timeout.
- Decimals are fine. `0` turns a timeout off. An empty value means the default. Anything else, a negative number included, stops the client from being built, and `chronicle:doctor` names the setting.

Credentials never come from this config: they follow the standard AWS credential chain, unless the provider's `client` options set them.

From anchor-s3 1.2.0, the package does not bind `Aws\S3\S3Client` for your application: other code that resolves it doesn't get the anchor's client, and an `S3Client` your application or another package binds is not used for anchors. Before 1.2.0 it did, and re-binding `Aws\S3\S3Client` was the way to configure the anchor's client. From 1.2.0, move those options to the provider's `client` setting, or bind `Chronicle\AnchorS3\S3ClientFactory` to a subclass whose `make()` returns your client.

## Choosing a retention mode

- **`GOVERNANCE`** (default) - a principal with `s3:BypassGovernanceRetention` can shorten or remove the retention. Start with this mode, and use only this one while you evaluate the package or run anything you may want to clean up.
- **`COMPLIANCE`** - no one, including the AWS account root user, can shorten or remove the retention until it expires. This is the mode for a regulated production setup, such as a SOC 2 profile. Never point it at a test bucket: an object with a ten-year COMPLIANCE retention is billed and can't be deleted for ten years.

Any `mode` other than the exact string `COMPLIANCE` means `GOVERNANCE`, so a typo falls back to the mode you can undo. Before anchor-s3 1.1.0 the default was `COMPLIANCE`.

## Bucket setup (one-time)

Object Lock needs a versioned bucket. Create the bucket with Object Lock, which turns versioning on too:

```bash
aws s3api create-bucket \
  --bucket my-chronicle-anchors \
  --object-lock-enabled-for-bucket \
  --region eu-west-1 \
  --create-bucket-configuration LocationConstraint=eu-west-1
```

A default retention rule on the bucket is optional: the adapter sets the retention on every object it writes. If you set one in COMPLIANCE mode, be sure it is the bucket you mean:

```bash
# Production only. COMPLIANCE retention on these objects can't be removed by anyone
# until it expires. Don't run this on a bucket you may want to delete.
aws s3api put-object-lock-configuration \
  --bucket my-chronicle-anchors \
  --object-lock-configuration '{"ObjectLockEnabled":"Enabled","Rule":{"DefaultRetention":{"Mode":"COMPLIANCE","Days":3650}}}'
```

## Registration

Enable anchoring and register the provider in `config/chronicle.php`:

```php
'anchoring' => [
    'enabled' => true,
    'providers' => [
        's3-object-lock' => [
            'provider'    => \Chronicle\AnchorS3\S3ObjectLockAnchor::class,
            'bucket'      => env('CHRONICLE_S3_ANCHOR_BUCKET'),
            'prefix'      => 'chronicle/anchors', // optional (default 'chronicle/anchors')
            'mode'        => 'GOVERNANCE',         // or 'COMPLIANCE'; unset means GOVERNANCE
            'retain_days' => env('CHRONICLE_S3_ANCHOR_RETAIN_DAYS', 3650), // optional (default 3650)
            'client'      => ['region' => 'eu-central-1'], // optional: any Aws\S3\S3Client option (1.2.0+)
        ],
    ],
],
```

`retain_days` takes an int or a string of digits, so a value from `env()` works (anchor-s3 1.2.0 or later; before, a string fell back to 3650 days). Anything else, such as `0` or `36.5`, means the default.

`client` takes any `Aws\S3\S3Client` constructor option, over the defaults: `region` for a bucket in another region than `AWS_DEFAULT_REGION`, `credentials` for an account of its own, `endpoint` for an S3-compatible store, or `http` timeouts (anchor-s3 1.2.0 or later). Providers with the same plain options share a client.

New checkpoints are then anchored automatically on the queue, or on demand with `chronicle:checkpoint --anchor`. Retry outstanding anchors with `chronicle:anchor:retry`.

## Required IAM actions

On the anchor bucket (object ARN `arn:aws:s3:::my-chronicle-anchors/*` and the bucket ARN):

| Action                  | Used by    | Why                                    |
|-------------------------|------------|----------------------------------------|
| `s3:PutObject`          | `anchor()` | Write the digest object                |
| `s3:PutObjectRetention` | `anchor()` | Apply per-object Object Lock retention |
| `s3:GetObject`          | `verify()` | Re-read the object                     |
| `s3:GetObjectVersion`   | `verify()` | Read the exact `VersionId`             |
| `s3:GetObjectRetention` | `verify()` | Confirm lock metadata is present       |

For [`chronicle:doctor`](#doctor), also `s3:GetBucketVersioning` and `s3:GetBucketObjectLockConfiguration` on the bucket ARN.

Grant **no** `s3:DeleteObject*` - anchors are write-once by design.

## How it works

- `anchor()` -> `PutObject` of the digest with `ObjectLockMode` and `ObjectLockRetainUntilDate`. The receipt records `reference = "bucket/key@versionId"` and `proof = ETag`.
- `verify()` -> `GetObject` of that exact version; it passes only if the stored bytes equal the recomputed digest, the lock metadata is present, **and** the ETag matches.

Unlike the core RFC 3161 anchor, `verify()` makes **one S3 read** - it is *not* offline. That is the deliberate trade for an independent, account-isolated trust domain. A checkpoint whose object no longer attests its current digest is reported as `anchor_invalid`, never silently passed.

## Verifying

```bash
php artisan chronicle:verify --checkpoints-only --anchors
php artisan chronicle:anchor:verify
```

## Doctor

With anchor-s3 1.2.0 or later, [`chronicle:doctor`](./doctor.md) also checks each provider on `S3ObjectLockAnchor`, under the heading "S3 Object Lock". It calls `GetBucketVersioning` and `GetObjectLockConfiguration` once for each bucket, and fails a bucket that:

- can't be reached with the current credentials, region and permissions, or does not exist (it shows the AWS error code, never the AWS message),
- has versioning off or suspended,
- has Object Lock off.

More:

- It reports the mode and days the provider locks anchors with, and warns when `mode` or `retain_days` is set to a value the provider does not take and so falls back to the default: a lowercase `compliance`, or a `retain_days` that is not a whole number above 0.
- Nothing is checked while anchoring is off. A provider that can't be loaded, for example one without a bucket, is reported under "Anchoring".
- The check needs `s3:GetBucketVersioning` and `s3:GetBucketObjectLockConfiguration` on the bucket, and writes nothing.

## See also

- [External Anchoring](./anchoring.md) - the anchoring pipeline, digest, and commands
- [Scalable Verification](./scalable-verification.md#--anchors) - the `--anchors` pass
- [Security Model](./security-model.md#external-anchoring-and-full-internal-compromise) - how anchoring defeats a full internal compromise
- [Checkpoints](./checkpoints.md) - the signed boundaries anchoring attests
