---
title: Integrity Verification
---

# Integrity Verification

Chronicle can verify the live ledger directly from the database.

Use:

```bash
php artisan chronicle:verify
```

## What the verifier checks

Chronicle walks the chain in the order of `sequence`.

For each entry it verifies:

- the canonical payload still hashes to `payload_hash`
- the expected chain hash still matches `chain_hash`
- any linked checkpoint exists
- any linked checkpoint signature verifies against the checkpoint chain hash

## Failure types

Full verification can fail with:

- `payload_hash_mismatch`
- `chain_hash_mismatch`
- `checkpoint_missing`
- `checkpoint_signature_invalid`
- `unknown_key` - no key in `chronicle.signing.keys` has the checkpoint's algorithm and key id
- `key_unusable` (v1.18) - the key is there but cannot verify, for example with an empty or broken `public_key`. The signature could not be checked, so this is not `checkpoint_signature_invalid`: the data may be fine. `failureDetail()` on the result, and the command's `Reason:` line, name the key and say why
- `stream_mismatch` (v1.18) - an entry or its checkpoint belongs to another [stream](./streams.md)
- `nothing_bound` (v1.21) - from `verifyRetained()` only: a [pruned](./pruning.md#verify-a-pruned-ledger) stream has nothing after its first entry after the gap, so nothing the chain binds is left to verify until the next entry is recorded. It is still a failure, as nothing was verified

The command also reports the entry id where corruption begins.

Chronicle v1.11 adds cheaper, scoped verification modes (`--checkpoints-only`, `--since-last-checkpoint`, `--from-checkpoint`/`--to-checkpoint`, `--resume`) and an external-anchor pass (`--anchors`), each with its own failure reasons (`checkpoint_chain_broken`, `checkpoint_head_mismatch`, `segment_discontinuous`, `anchor_invalid`). See [Scalable Verification](./scalable-verification.md).

## Verifying an entry range (v1.13)

When you have two entries rather than two checkpoints, `verifyEntryRange` verifies the span between them without your having to work out checkpoint bounds:

```php
use Chronicle\Verification\IntegrityVerifier;

app(IntegrityVerifier::class)->verifyEntryRange($fromSequence, $toSequence);
```

```bash
php artisan chronicle:verify --from=<entry-ulid> --to=<entry-ulid>
```

Chronicle resolves the **signed** checkpoints that enclose the range and recomputes the chain between them, so verification of the requested entries rides on the signed anchors - never on a selected entry's own stored hash. It fails closed if the derived anchors don't actually enclose the range. A range extending past the last checkpoint is recomputed to the head, carrying the same trust as `--since-last-checkpoint`. See [Scalable Verification](./scalable-verification.md#verify-an-entry-range).

## Verifying streams (v1.18)

`chronicle:verify` checks the `default` [stream](./streams.md). If you use others:

```bash
php artisan chronicle:verify --stream=tenant:12
php artisan chronicle:verify --all-streams
```

Each stream is verified as its own chain. With `--all-streams` the command goes on after a failure, names the streams that failed and exits with an error.

## The last verification

Since v1.18 `chronicle:verify` records its outcome, passed or failed, once per stream. Your application can read it, for example to alert someone or to show it on a status page:

```php
use Chronicle\Facades\Chronicle;

$run = Chronicle::lastVerification();            // the default stream
$run = Chronicle::lastVerification('tenant:12'); // null if it never ran

$run->isPassed();
$run->mode;             // 'full', 'resume', 'checkpoints-only', ...
$run->finished_at;
$run->failure_code;     // 'chain_hash_mismatch'
$run->failure_id;       // the entry or checkpoint it stopped at
$run->failure_sequence; // the position of that entry in its stream
```

Checking a single entry with `--entry` records nothing.

After a failure, `--resume` verifies the whole stream again until that passes. A failure is therefore never hidden by a later run that skipped the damaged part.

A [pruned](./pruning.md#verify-a-pruned-ledger) stream can no longer pass from its start. There `--resume` verifies what is left, from the entry after the oldest one, and so does `IntegrityVerifier::verifyRetained()` from code. With only the oldest entry left, `verifyRetained()` fails with `nothing_bound` (v1.21): nothing the chain binds can be verified until the next entry is recorded.

## Why this differs from export verification

`chronicle:verify` validates the live ledger in the source system.

`chronicle:verify-export` validates a portable export dataset.

You usually want both:

- live verification for operational integrity checks
- export verification for off-system auditability

## Operational use

Run live verification:

- on a schedule
- after database restore procedures
- before or after creating formal exports
- during incident response if tampering is suspected

Every verification fires an event when it passes or fails (v1.18), so you can alert on a failure. See [Verification events](./events.md#verification-events-v118).

## Interpreting a failure

When verification fails, the reported entry id is where Chronicle first detects broken integrity. The actual root cause may be that entry or an earlier out-of-band change that cascaded into later chain failures.

That means the failure location is a forensic starting point, not always the full story.
