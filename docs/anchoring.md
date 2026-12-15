---
title: External Anchoring
---

# External Anchoring

A [checkpoint](./checkpoints.md) proves the ledger's chain head was signed at a point in time - but it lives in the same database it protects. An attacker who fully compromises that database could rewrite every entry **and** re-sign every checkpoint with a valid key. **Anchoring** closes that gap by copying a small, checkpoint-binding digest into an independent trust domain the application cannot rewrite.

Anchoring is **opt-in** and new in v1.11. With it disabled, Chronicle behaves exactly as it did in 1.10.

## The anchored value

Anchoring never copies entries or payloads. It anchors a single per-checkpoint **digest**:

```text
digest = SHA256(checkpoint.id . checkpoint.chain_hash . checkpoint.created_at)
```

This binds a receipt to exactly one checkpoint (it cannot be replayed onto another) and changes if any covered byte - notably `chain_hash` - is rewritten. The integer Unix timestamp is used so the digest round-trips identically across databases.

## How anchoring fits the pipeline

When `anchoring.enabled` is true, each newly-created checkpoint dispatches a queued, retryable job **after the checkpoint transaction commits** - so an anchor failure can never roll a checkpoint back. The job writes a row to `chronicle_checkpoint_anchors` that moves `pending -> anchored` (or `failed`, left retryable). [`chronicle:verify --anchors`](./scalable-verification.md#--anchors) later re-reads each anchor and confirms it still attests the checkpoint's current digest.

:::note
Anchoring is asynchronous by default, on the queue named in `anchoring.queue` (or the default queue). Use `chronicle:checkpoint --anchor` to anchor synchronously instead.
:::

## Providers

A provider implements `name()`, `anchor()`, and `verify()`, and is resolved from `anchoring.providers`. Two ship in core; a reference adapter ships separately.

### RFC 3161 timestamp anchor (core)

`Rfc3161TimestampAnchor` POSTs the digest to an RFC 3161 Time-Stamping Authority (TSA) and stores the returned token as proof. `verify()` validates that token **offline** (no network) with `openssl ts -verify` against the configured TSA certificate - applying the timestamping certificate purpose, CA trust, and the `messageImprint == digest` check in one step.

```php
'anchoring' => [
    'enabled' => env('CHRONICLE_ANCHORING_ENABLED', false),
    'providers' => [
        'rfc3161' => [
            'provider' => \Chronicle\Anchoring\Rfc3161TimestampAnchor::class,
            'tsa_url' => env('CHRONICLE_TSA_URL'),
            'tsa_certificate' => env('CHRONICLE_TSA_CERTIFICATE'), // path to the TSA CA PEM
            'max_delay_days' => 7, // optional (default 7)
        ],
    ],
],
```

Verifying a token needs the `openssl` CLI; creating one needs only HTTP access to the TSA.

A TSA timestamps whatever it is sent, so `verify()` also checks when the token was issued: its time, signed by the TSA, must be between 15 minutes before the checkpoint's `created_at` and `max_delay_days` (default 7) after it. Without that, someone who rewrites the ledger and re-signs it could get fresh tokens for the new digests. Before Chronicle 1.20 the time was not checked ([GHSA-hgxr-g4mm-6q99](https://github.com/laravel-chronicle/core/security/advisories/GHSA-hgxr-g4mm-6q99)).

`anchor()` refuses a checkpoint older than `max_delay_days`, because its token would never verify. The anchor row then stays `failed`. If anchoring was down longer than the window, raise `max_delay_days` and run `chronicle:anchor:retry` again.

Unlike an S3 Object Lock anchor, a token is not kept outside the database. A rewrite that also moves each checkpoint's `created_at` to the time of the rewrite still gets tokens that pass. The time check makes a rewritten history look recently made; it can't show that an older one existed.

### S3 Object Lock anchor (adapter)

The separate package `laravel-chronicle/anchor-s3` writes the digest to a versioned, **Object Lock (WORM)** S3 object. Because the object is write-once, even a full database rewrite cannot alter it, so `chronicle:verify --anchors` fails on the tampered checkpoint. Register it after installing:

```php
's3-object-lock' => [
    'provider' => \Chronicle\AnchorS3\S3ObjectLockAnchor::class,
    'bucket' => env('CHRONICLE_S3_ANCHOR_BUCKET'),
    'mode' => 'GOVERNANCE', // or 'COMPLIANCE'; unset means GOVERNANCE
    'retain_days' => 3650,
],
```

See the dedicated [S3 Object Lock Adapter](./anchor-s3.md) page for bucket setup, the `prefix` option, and the required IAM actions.

### NullAnchor (dev/test only)

`NullAnchor` records the digest as its own proof in the same database. It is a faithful stand-in for tests and local development but provides **no external trust** - never use it in production.

## Commands

| Command                                         | Purpose                                                                                                             |
|-------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| `chronicle:checkpoint --anchor`                 | Create a checkpoint and anchor it synchronously with every configured provider                                      |
| `chronicle:anchor:retry [--status=failed]`      | Re-attempt outstanding anchors (default retries `failed`; pass `--status=pending` for stuck-pending)                |
| `chronicle:anchor:verify [--checkpoint=<ULID>]` | Verify stored anchors against their providers                                                                       |
| `chronicle:verify --anchors`                    | Verify external anchors for the checkpoints in scope (composes with `--checkpoints-only` and the incremental modes) |

A checkpoint with no valid anchor is reported as `anchor_invalid` - never silently passed.

A provider that keeps its own record outside the database (an `IndexedAnchorProvider`, such as the S3 Object Lock adapter from 1.2) is checked from that record by checkpoint id, and its anchor rows are not looked at. `chronicle:verify --anchors` also lists that record, and fails with `anchor_without_checkpoint` on an anchor whose checkpoint is gone, or with `anchor_index_unreadable` when it can't be listed. Checkpoints known to be gone, such as after a database restore, go in the provider's `missing_checkpoints` config. Providers whose proof is stored in the database, such as RFC 3161, are checked from their `anchored` rows.

## See also

- [Verification events](./events.md#verification-events-v118) - be told when an anchor does not verify (v1.18)
- [Checkpoints](./checkpoints.md) - the signed anchors that anchoring attests
- [Scalable Verification](./scalable-verification.md) - the verification modes, including `--anchors`
- [Security Model](./security-model.md#external-anchoring-and-full-internal-compromise) - how anchoring defeats a full internal compromise
- [Artisan Commands](./artisan-commands.md) - full command reference
