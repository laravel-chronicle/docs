---
title: Pruning & Retention
---

# Pruning & Retention

`chronicle:prune` deletes old audit entries to keep the ledger from growing unbounded. Pruning is entirely opt-in - Chronicle never deletes entries automatically.

## Basic usage

```bash
# Delete entries older than 90 days
php artisan chronicle:prune --older-than=90

# Delete entries created before a specific date
php artisan chronicle:prune --before=2025-01-01

# Preview what would be deleted without deleting anything
php artisan chronicle:prune --older-than=90 --dry-run
```

## Options

| Option           | Description                                                                    |
|------------------|--------------------------------------------------------------------------------|
| `--older-than=N` | Delete entries with `created_at` older than N days from now, from 1 to 36500   |
| `--before=Y-m-d` | Delete entries with `created_at` before the start of the given date            |
| `--stream=NAME`  | Prune this [stream](./streams.md) only; by default all are pruned (v1.18)      |
| `--dry-run`      | Print a count of what would be deleted; do not delete                          |
| `--force`        | Delete entries even if they are anchored by a checkpoint                       |

`--older-than` and `--before` are mutually exclusive resolution paths. If neither is passed and no `default_retention_days` is configured, the command exits with an error.

The command does not guess: with a number of days or a date it cannot read, such as `--older-than=30days`, `--before=tomorrow` or `--before=2025-02-30`, it exits with an error and prunes nothing. The same goes for `default_retention_days`.

## Checkpoint protection

By default, entries that are anchored to a checkpoint (`checkpoint_id IS NOT NULL`) are **protected from pruning**. If the prune range includes anchored entries and `--force` is not passed, the command reports the count and exits without deleting anything:

```
5 entries in the prune range are anchored by a checkpoint. Use --force to override.
```

Pass `--force` to override checkpoint protection:

```bash
php artisan chronicle:prune --older-than=90 --force
```

## Configuration

Set defaults in `config/chronicle.php`:

```php
'prune' => [
    'default_retention_days' => env('CHRONICLE_RETENTION_DAYS'),
    'respect_checkpoints'    => true,
],
```

| Key                      | Default  | Description                                                                         |
|--------------------------|----------|-------------------------------------------------------------------------------------|
| `default_retention_days` | `null`   | When set, `chronicle:prune` (with no options) will use this as the retention target |
| `respect_checkpoints`    | `true`   | Whether to protect checkpoint-anchored entries; `--force` overrides this at runtime |

With `default_retention_days` set, you can schedule pruning without options:

```bash
php artisan chronicle:prune
```

## Scheduling

Add to your console kernel to prune on a schedule:

```php
// routes/console.php
Schedule::command('chronicle:prune --older-than=365')->monthly();
```

## What pruning does not do

- Pruning does not re-hash the remaining chain. After pruning, the chain hash of the oldest surviving entry still references the deleted previous entry - full ledger verification will fail for the pruned region.
- Pruning is appropriate for retention policy compliance, not for ledger cleanup while preserving chain integrity.

## Verify a pruned ledger

A plain `chronicle:verify` starts at the first entry, so on a pruned ledger it fails with `chain_hash_mismatch` at the oldest entry that is left. Use one of these:

```bash
# From a checkpoint whose last entry is still there
php artisan chronicle:verify --from-checkpoint=<id>

# On a schedule
php artisan chronicle:verify --resume
```

After a failed run, `--resume` verifies what is left of the ledger and says from which sequence entries are gone. When that passes, the next `--resume` continues from the newest checkpoint as usual. New in v1.18.

- It needs a checkpoint whose last entry is still there. Without one there is no signature to verify against, and the run fails.
- Only entries missing at the front count as pruned. Entries under a [legal hold](./gdpr-erasure.md) may be left between them. An entry missing anywhere else is a failure.
- The oldest entry that is left cannot be tied to the one before it, and neither can an entry a legal hold kept in front of the gap. Their own hash is checked, but anyone who can change the row can compute that again, so they are not counted as verified: the count starts at the entry after the oldest one.
- With only the oldest entry left, nothing can be verified until the next entry is recorded. Until then the run fails, and says so.
- Pruning leaves no record in the ledger. Chronicle cannot tell entries you pruned from entries someone else deleted at the front. Compare the sequence in the message with what you pruned.

From code, `verifyRetained()` does the same check, also on a stream that never failed:

```php
use Chronicle\Verification\IntegrityVerifier;

$result = app(IntegrityVerifier::class)->forStream('tenant:12')->verifyRetained();

$result->isValid();
$result->fromSequence(); // the first entry the chain binds
```

The result covers the entries after the oldest one left: nothing ties that one, or an entry kept by a legal hold in front of the gap, to the chain, so only their own hash is checked. When nothing after the oldest entry is left, as on a quiet stream pruned to its checkpoint head, it fails with `nothing_bound` (v1.21; before, `chain_hash_mismatch`). The failure is at the first entry after the gap, which is the oldest one unless a legal hold kept entries in front of it. Nothing the chain binds can be verified until the next entry is recorded. It is still a failure, as nothing was verified. On a stream that was not pruned it is `verify()`. Use `verify()` where the whole stream has to be there. New in v1.18.

## See also

- [Checkpoints](./checkpoints.md) - creating signed anchors before pruning
- [Config Reference](./config-reference.md) - `prune` config block
