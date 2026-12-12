---
title: Streams
description: Keep several independent hash chains in one ledger, for example one per tenant, each with its own checkpoints, exports and verification.
---

# Streams

By default a ledger is one hash chain. Every entry links to the one before it, so an export or a verification covers everyone's entries, and every write waits for the same chain head.

Since v1.18 a ledger can hold several chains. A **stream** is a named, independent hash chain. The usual case is one stream per tenant:

- each tenant's trail can be verified and exported without anyone else's entries
- tampering in one stream fails that stream and no other
- writes to different streams don't wait for each other

Every stream has its own `sequence` (1, 2, 3, ...), checkpoints, exports and verification runs. Signing keys, encryption keys and tables are shared.

You don't have to use streams. Entries recorded without one go to the `default` stream, which is the chain your ledger already has.

For a step-by-step setup, see [Give Each Tenant Its Own Audit Trail](./guide-multi-tenant.md).

## Record in a stream

```php
use Chronicle\Facades\Chronicle;

Chronicle::stream('tenant:12')->record()
    ->actor($user)
    ->action('invoice.sent')
    ->subject($invoice)
    ->commit();
```

Or on the builder:

```php
Chronicle::record()
    ->stream('tenant:12')
    ->actor($user)
    ->action('invoice.sent')
    ->subject($invoice)
    ->commit();
```

The first entry creates the stream. There is nothing to set up.

### Stream names

A name is 1 to 100 characters long, from letters, digits and `:` `.` `_` `-`. It is case-sensitive. Anything else throws an `InvalidStreamException`.

Use a stable id, such as `tenant:12`, and not a company name or slug. The name is part of every hash in the stream, so a stream cannot be renamed. It is also stored in clear text, with encryption on too, and it is in every export.

## Choose the stream in one place

Naming the stream at every call is easy to forget. Configure a resolver instead:

```php
namespace App\Chronicle;

use Chronicle\Contracts\StreamResolver;
use Illuminate\Support\Facades\Context;

final class TenantStreamResolver implements StreamResolver
{
    public function resolve(array $entry): ?string
    {
        $tenant = Context::get('tenant_id');

        return $tenant === null ? null : "tenant:{$tenant}";
    }
}
```

```php
// config/chronicle.php
'streams' => [
    'resolver' => App\Chronicle\TenantStreamResolver::class,
],
```

- It runs for every entry recorded without a stream, including those from [`HasChronicle` and the model observer](./auditing-eloquent-models.md).
- It receives the entry's attributes: actor, action, subject, metadata, context, diff, tags and correlation id.
- Return a stream name, or `null` for the `default` stream.
- A stream named in the call always wins, `->stream('default')` included.
- It comes from the container, so it can have constructor dependencies.
- With the [`queued` driver](./guide-queue-driver.md) it runs when the entry is dispatched, not in the worker.

An exception in the resolver stops the entry from being recorded. Allow for a missing user or tenant: entries are also recorded by commands and jobs, and for guests.

## Commands

| Command                                                                  | Without a stream option   | Options                      |
|--------------------------------------------------------------------------|---------------------------|------------------------------|
| `chronicle:verify`, `chronicle:checkpoint`, `chronicle:encrypt-backfill` | The `default` stream only | `--stream=`, `--all-streams` |
| `chronicle:export`, `chronicle:report`                                   | The `default` stream only | `--stream=`                  |
| `chronicle:stats`                                                        | All streams together      | `--stream=`, `--by-stream`   |
| `chronicle:prune`, `chronicle:legal-hold`                                | All streams               | `--stream=`                  |

```bash
php artisan chronicle:verify --all-streams
php artisan chronicle:checkpoint --stream=tenant:12
php artisan chronicle:export storage/app/tenant-12 --stream=tenant:12
php artisan chronicle:stats --by-stream
```

`--all-streams` handles each stream as its own chain. When a stream fails, `chronicle:verify` goes on with the others, names the failed ones at the end and exits with an error:

```
1 of 3 stream(s) failed verification: tenant:13
```

:::warning Add `--all-streams` to your scheduled commands
Without it, `chronicle:verify` checks only the `default` stream. It prints a note that other streams exist, but it passes, even when every entry is in another stream and it checked none.

A misspelled `--stream=` passes too, with `Entries checked: 0`.
:::

## In code

```php
use Chronicle\Checkpoints\CheckpointCreator;
use Chronicle\Entry\Entry;
use Chronicle\Exports\ExportManager;
use Chronicle\Facades\Chronicle;
use Chronicle\Query\LedgerStats;
use Chronicle\Reports\ComplianceReport;
use Chronicle\Verification\CheckpointChainVerifier;
use Chronicle\Verification\IntegrityVerifier;

Chronicle::streams();                                             // ['default', 'tenant:12', ...]

Chronicle::stream('tenant:12')->query()->action('invoice.sent')->get();
Chronicle::query()->inStream('tenant:12')->get();
Entry::query()->inStream('tenant:12')->get();

app(IntegrityVerifier::class)->forStream('tenant:12')->verify();
app(CheckpointChainVerifier::class)->forStream('tenant:12')->verify();
app(CheckpointCreator::class)->create('tenant:12');
app(ExportManager::class)->export($path, 'tenant:12');
app(ComplianceReport::class)->generate($path, stream: 'tenant:12');

LedgerStats::compute(stream: 'tenant:12');
LedgerStats::countsByStream();

Chronicle::lastVerification('tenant:12');                         // the latest run, or null
```

`Chronicle::streams()` reads a small table with one row per stream, so it stays fast on a large ledger.

:::warning Queries cover every stream
`Chronicle::query()`, `Chronicle::reader()`, `Entry::query()` and the [web interface](./web-ui.md) return the entries of all streams unless you name one. A stream separates the chains. It does not decide who may read them. When you show entries to a tenant, filter by stream and authorize the request yourself.
:::

## What is shared between streams

- **Erasure.** A subject has one encryption key for the whole ledger. [Erasing](./gdpr-erasure.md) a subject makes its data unreadable in every stream. All streams still verify.
- **Legal holds.** A hold covers all streams unless you limit it with `--stream=`. A hold on any stream blocks erasure.
- **Signing keys.** One key ring signs the checkpoints and exports of all streams.

## Rotate signing keys

`chronicle:key:rotate` creates its boundary checkpoint in the `default` stream only. Create one in every stream first, while the old key is still active:

```bash
php artisan chronicle:checkpoint --all-streams
php artisan chronicle:key:rotate my-key-2026
```

If your `default` stream has no entries, `chronicle:key:rotate` stops with `Cannot create checkpoint: ledger is empty`. Run the first command, then change `CHRONICLE_ACTIVE_KEY` yourself. See [Rotate Signing Keys](./guide-rotate-signing-keys.md).

## Prune one stream

```bash
php artisan chronicle:prune --older-than=365 --stream=tenant:12
```

This leaves the other streams whole. As with any [pruning](./pruning.md), a stream that lost its oldest entries no longer verifies from the start.

A stream stays in `Chronicle::streams()` after its last entry was pruned. `chronicle:checkpoint --all-streams` skips it.

## Throughput

Writes to the same stream still happen one at a time. Writes to different streams don't wait for each other.

With the `queued` driver on an SQS FIFO queue, each stream gets its own message group: the configured group, `:` and the stream name, such as `chronicle:tenant:12`. Several workers can then persist different streams at the same time. The `default` stream keeps the configured group. On other queues, [run a single worker](./guide-queue-driver.md#option-a-a-single-worker) as before.

## How a stream is bound to its name

The `default` stream is hashed and signed exactly as a ledger without streams. For any other stream:

- the first entry chains from `SHA256("chronicle:stream:" + name)` instead of `0`
- the name is in the hashed payload of every entry
- the name is in the signed data of every checkpoint, export and report

An entry, a checkpoint or an export of one stream therefore cannot pass as another's. See [Hashing](./hashing.md#chain-hash) and [Export Format](./export-format.md#streams).

## Use streams on an existing ledger

Run the 1.18 migrations first, see the [Upgrade Guide](./upgrade-guide.md#upgrading-to-118). Until then, recording in a named stream throws a `StreamsNotMigratedException`.

Entries already in the ledger are in the `default` stream. They stay there and keep verifying. They cannot be moved to another stream, as that would change their hashes. New entries go to the stream you name, or to the one your resolver picks.

## See also

- [Give Each Tenant Its Own Audit Trail](./guide-multi-tenant.md)
- [Artisan Commands](./artisan-commands.md)
- [Integrity Verification](./integrity-verification.md#the-last-verification)
- [Config Reference](./config-reference.md#streams)
