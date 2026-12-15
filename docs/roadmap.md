---
title: Roadmap
description: What's planned for Laravel Chronicle - now, next and later - and how to influence it.
---

# Roadmap

What's planned for Chronicle, in three horizons. Live status for every item is on the [Roadmap board](https://github.com/orgs/laravel-chronicle/projects/3/views/6). To push something up or suggest something new, reply in the [roadmap discussion](https://github.com/laravel-chronicle/core/discussions/104). A real use case moves an item up.

_Last updated: 15 December 2026._

## Principles

- **Verification stays free.** Integrity, verification and security fixes are always in core, under the MIT license.
- **Core stays lean.** Features that need a third-party SDK or are used once live in their own packages.
- **Built on request.** Adapters for more clouds are built when someone needs them.

## Shipped in anchor-s3 1.2.0 (15 December 2026)

| Item | What it gives you |
|---|---|
| **[S3 bucket in the doctor](./anchor-s3.md#doctor)** ([anchor-s3#4](https://github.com/laravel-chronicle/anchor-s3/issues/4)) | `chronicle:doctor` checks that each anchor bucket can be reached, has versioning and Object Lock on, and that anchor versions can be listed, and reports the retention it locks anchors with |

## Shipped in core 1.19 and kms-aws 1.3.0 (14 December 2026)

| Item | What it gives you |
|---|---|
| **[KMS keys in the doctor](./kms-aws.md#doctor)** ([kms-aws#6](https://github.com/laravel-chronicle/kms-aws/issues/6)) | `chronicle:doctor` checks that each KMS key can be reached, is enabled and is of the right kind |
| **[Wrapped keys bound to their subject](./kms-aws.md#bind-wrapped-keys-to-their-subject-optional)** ([kms-aws#8](https://github.com/laravel-chronicle/kms-aws/issues/8)) | Opt-in: a wrapped key only opens for its own subject, and CloudTrail shows which subject each KMS call was for |

## Shipped in 1.18 (13 December 2026)

| Item | What it gives you |
|---|---|
| **[Streams](./streams.md)** ([#281](https://github.com/laravel-chronicle/core/issues/281)) | One hash chain per stream, for example per tenant, each verified, exported and reported on its own |
| **[Auth event auditing](./auditing-auth-events.md)** ([#271](https://github.com/laravel-chronicle/core/issues/271)) | Laravel's login, logout, failed login, lockout, password reset, registration and email verification events, with one line of setup |
| **[Verification events](./events.md#verification-events-v118)** ([#272](https://github.com/laravel-chronicle/core/issues/272)) | `VerificationPassed` / `VerificationFailed` events, so you can route alerts to mail, Slack or a pager |
| **[`chronicle:verify-report`](./compliance-reports.md#verification)** ([#273](https://github.com/laravel-chronicle/core/issues/273)) | Check a compliance report's hash, values and signature before you send it to an auditor |
| **[`chronicle:doctor`](./doctor.md)** ([#274](https://github.com/laravel-chronicle/core/issues/274)) | One command that checks tables, keys, checkpoints, verification, anchoring and encryption, and says how to fix what is wrong |

## Now (December 2026)

| Item | What it gives you |
|---|---|
| **[Import from `spatie/laravel-activitylog`](https://github.com/laravel-chronicle/core/issues/275)** | A separate package that moves existing activity log history into Chronicle |

## Next (January - March 2027)

| Item | What it gives you |
|---|---|
| **[Archive before prune](https://github.com/laravel-chronicle/core/issues/276)** | Export and verify old entries, then prune them, and the live ledger still verifies |
| **[Verification spec and test vectors](https://github.com/laravel-chronicle/core/issues/277)** | A byte-exact description of every hash and signature, with test cases, so anyone can build a verifier that agrees with core |
| **[Offline browser verifier](https://github.com/laravel-chronicle/core/issues/278)** | One HTML file that verifies exports and reports locally, with nothing to install, for auditors |
| **[JSON reports](https://github.com/laravel-chronicle/core/issues/279)** | `chronicle:report --format=json` for compliance tools |
| **[Public-log anchor](https://github.com/laravel-chronicle/core/issues/280)** | Anchor checkpoints to a free public log (OpenTimestamps or Sigstore Rekor), no cloud account needed |
| **Filament Pro** (paid) | Alerts, an audit evidence pack, auditor access and more, if there is enough interest: [join the waitlist](https://github.com/laravel-chronicle/core/discussions/270) |

## Later

Built when someone needs it:

- Signing with Google Cloud KMS, Azure Key Vault or HashiCorp Vault
- Anchoring to Google Cloud Storage or Azure immutable storage
- Streaming entries to a SIEM (Datadog, Splunk, Elastic)
- Multiple ledgers in one app
- A Laravel Pulse card and a Nova tool

## Not planned

- **A local filesystem anchor.** An anchor on the same host shares a fate with the ledger it protects. See [Security Model](./security-model.md#why-a-same-host-filesystem-anchor-is-not-shipped).
- **Paid verification features.** See Principles.
