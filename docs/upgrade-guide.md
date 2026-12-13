---
title: Upgrade Guide
---

# Upgrade Guide

## Versioning policy

Chronicle's public API and export format are versioned and stable within a major version. Breaking changes are only made in major releases. Export manifests carry a `version` field so downstream verifiers can detect incompatible changes.

---

## Upgrading to 1.9

### New config keys

Three new top-level keys were added to `config/chronicle.php`. If you published the config before 1.9, add them manually:

**`queue`** - required when using `driver = 'queued'`:

```php
'queue' => [
    'connection' => env('CHRONICLE_QUEUE_CONNECTION'),
    'name'       => env('CHRONICLE_QUEUE', 'chronicle'),
],
```

**`prune`** - used by `chronicle:prune`:

```php
'prune' => [
    'default_retention_days' => env('CHRONICLE_RETENTION_DAYS'),
    'respect_checkpoints'    => true,
],
```

**`ui`** - used by the read-only web interface:

```php
'ui' => [
    'enabled'    => env('CHRONICLE_UI_ENABLED', false),
    'prefix'     => env('CHRONICLE_UI_PREFIX', 'chronicle'),
    'middleware' => ['web', 'auth', 'can:view-chronicle'],
    'per_page'   => env('CHRONICLE_UI_PER_PAGE', 25),
],
```

If these keys are absent, Chronicle falls back to defaults - but you will not be able to configure them via environment variables without publishing the updated config.

---

## Upgrading to 1.11

1.11 is additive. A 1.10 ledger with anchoring disabled and no incremental flags verifies **identically** to 1.10 - no artifact format change, and no re-export is needed.

### 1. Run the migration

1.11 adds range columns to the checkpoints table (`head_id`, `entry_count`, `previous_checkpoint_id`), an index on the existing `checkpoint_id` entries column (the foreign key does not create one on all database drivers), and two new tables (`chronicle_checkpoint_anchors`, `chronicle_verification_runs`):

```bash
php artisan chronicle:install --force   # re-publish config + migrations (only if you previously published them)
php artisan migrate
```

Chronicle does not load its migrations from the package. They run only once they are published.

### 2. Backfill historical checkpoints

New checkpoints populate the range columns and `checkpoint_id` automatically. Backfill checkpoints created under 1.10 once - it is chunked and idempotent:

```bash
php artisan chronicle:checkpoints:backfill --dry-run   # preview
php artisan chronicle:checkpoints:backfill
```

Until a ledger is backfilled, the incremental verification modes fall back to a full verify with a warning.

### 3. checkpoint_id is now populated on creation

1.10 left `checkpoint_id` unpopulated; 1.11 stamps it onto the entries a checkpoint covers at creation time (and the backfill does the same for history). **`checkpoint_id` is not part of any hashed payload** - populating it does not change any `payload_hash` or `chain_hash`, so existing signatures and exports remain valid.

### 4. Anchoring is opt-in

External anchoring is off unless you set `anchoring.enabled` (`CHRONICLE_ANCHORING_ENABLED=true`) and configure a provider. With it off, behaviour is unchanged. See [External Anchoring](./anchoring.md).

### New config keys

Add an `anchoring` block and the two new table keys to a previously-published `config/chronicle.php` (full details in the [Config Reference](./config-reference.md#anchoring)):

```php
'anchoring' => [
    'enabled' => env('CHRONICLE_ANCHORING_ENABLED', false),
    'queue' => env('CHRONICLE_ANCHORING_QUEUE'),
    'providers' => [
        // 'rfc3161' => [ /* see Config Reference */ ],
    ],
],
```

---

## Deprecations

### `EntryBuilder::modelChanges()` -> `modelDiff()`

`modelChanges()` is deprecated since 1.x and **will be removed in 2.0**.

Replace all calls:

```php
// Before (deprecated)
Chronicle::record()
    ->actor($user)
    ->action('order.updated')
    ->subject($order)
    ->modelChanges($order)   // ← deprecated
    ->commit();

// After
Chronicle::record()
    ->actor($user)
    ->action('order.updated')
    ->subject($order)
    ->modelDiff($order)      // ← use this
    ->commit();
```

The two methods are functionally identical. `modelChanges()` triggers an `E_USER_DEPRECATED` notice and delegates to `modelDiff()`.

## Upgrading to 1.13

1.13 is **additive and fully backward-compatible**. With the new config keys unset, behaviour is byte-for-byte identical to 1.12 - no migration, no artifact format change, no re-export.

What's new and entirely opt-in:

- **`models.entry`** - point Chronicle at a subclass of `Chronicle\Entry\Entry`. See [Custom Entry Model](./custom-entry-model.md).
- **`verifyEntryRange` / `chronicle:verify --from --to`** - verify an arbitrary entry span, anchored on the enclosing signed checkpoints. See [Scalable Verification](./scalable-verification.md#verify-an-entry-range).
- **Reverse reference resolution** - `Chronicle::resolveReference()` / `referenceLabel()` / `referenceModel()`, plus `references.label_attribute`. See [Reference Resolution](./reference-resolution.md#reverse-resolution).
- **`Chronicle\Testing\LedgerSeeder`** - seed a verifiable ledger in tests. See [Testing Helpers](./testing-helpers.md#seeding-a-verifiable-ledger-v113).

No action is required to adopt 1.13; reach for each feature when you need it.

---

## Upgrading to 1.14

1.14 needs no migration and changes no artifact format. It affects only applications using the `queued` driver.

### 1. `EntryRecorded` now fires with the queued driver

Before 1.14 the queued job never dispatched `EntryRecorded`. It now does, in the queue worker, after the entry's transaction has committed.

If you use `driver = 'queued'` and already register an `EntryRecorded` listener, it will **start running** after you upgrade. Check that it does not depend on request state (the authenticated user, the current request), because it runs in the worker. A listener that throws fails the job but cannot roll back the entry. See [Events Reference](./events.md#when-it-fires).

### 2. FIFO queues are supported

The queued driver can now dispatch to an SQS FIFO queue, including a Laravel Cloud managed FIFO queue. This is opt-in: point `CHRONICLE_QUEUE` at a `.fifo` queue. See [Run Chronicle Writes on a Queue](./guide-queue-driver.md#option-b-a-fifo-queue).

### 3. A message group is sent on standard SQS queues

Chronicle's queued jobs now carry an SQS message group on standard queues as well as FIFO ones. AWS treats it on a standard queue as a fair-queue marker: no ordering and no throughput limit. SQS-compatible emulators that predate fair queues (older ElasticMQ or LocalStack) can reject it, so update them if local sends start failing. Non-SQS queue drivers are unaffected.

### 4. A blank queue name uses the connection default

An empty or `null` `chronicle.queue.name` now dispatches to the queue connection's default queue. Previously `null` threw an exception and an empty string targeted a queue literally named `""`.

### New config key

If you published `config/chronicle.php` before 1.14, add `message_group` to the `queue` block to control it through the environment:

```php
'queue' => [
    'connection'    => env('CHRONICLE_QUEUE_CONNECTION'),
    'name'          => env('CHRONICLE_QUEUE', 'chronicle'),
    'message_group' => env('CHRONICLE_QUEUE_MESSAGE_GROUP', 'chronicle'),
],
```

Without the key, Chronicle uses the default group `chronicle`.

---

## Upgrading to 1.15

1.15 needs no migration and changes no artifact format. It affects only models that use the `HasChronicle` trait.

### 1. `HasChronicle` properties work on the model again

Declaring `$chronicleEvents`, `$chronicleIgnore` or `$chronicleRedact` on the class that uses `HasChronicle` failed with a PHP "define the same property" error in 1.9.1 through 1.14.0. It works again in 1.15:

```php
class Order extends Model
{
    use HasChronicle;

    protected array $chronicleEvents = ['created', 'deleted'];
    protected array $chronicleIgnore = ['last_synced_at'];
    protected array $chronicleRedact = ['tax_id'];
}
```

If you worked around the error by putting `use HasChronicle;` on a base model and declaring the properties on the model that extends it, that keeps working and you can leave it in place.

### 2. Settings can be defined as methods

Each of the three settings can also be defined by overriding `chronicleEvents()`, `chronicleIgnore()` or `chronicleRedact()`. This is opt-in. If a model defines both a method and a property, the method wins. See [Auditing Eloquent Models](./auditing-eloquent-models.md#using-methods-instead-of-properties).

### 3. Declare the properties you assign

The trait no longer declares the three properties itself. It reads them from the model when the model declares them, and uses the defaults otherwise.

If you assign one at runtime without declaring it, declare it on the model or override the matching method. Undeclared, the assignment is treated as an Eloquent attribute and the save fails:

```php
// Before: worked through 1.14, fails on 1.15
public function __construct(array $attributes = [])
{
    parent::__construct($attributes);

    $this->chronicleRedact = ['tax_id'];
}

// After: override the method
protected function chronicleRedact(): array
{
    return ['tax_id'];
}
```

Models that declare the properties, or do not set them at all, need no change.

### 4. Properties are validated

A declared property that is not an array of strings now throws a `LogicException` when the model is saved.

---

## Upgrading to 1.18

1.18 adds [streams](./streams.md): several independent hash chains in one ledger. Your existing ledger becomes the `default` stream. Nothing is re-hashed, and every entry, checkpoint and export you have still verifies.

### 1. Run the migrations

Deploy them together with the new version:

```bash
php artisan vendor:publish --tag=chronicle-migrations
php artisan migrate
```

Migrations you published before are left as they are. Four are new:

- `add_stream_to_chronicle_tables`
- `create_chronicle_streams_table`
- `add_stream_created_at_index_to_chronicle_entries`
- `add_outcome_to_chronicle_verification_runs`

On PostgreSQL the indexes on the entries table are built concurrently, so writes go on. If a build was interrupted, drop the invalid index it left behind and run the migration again.

If the code goes live before the migrations ran, entries are still recorded, in the `default` stream and a little slower. Recording in a named stream throws a `StreamsNotMigratedException`, and `chronicle:verify`, checkpoints and exports need the migrations too.

The streams migration cannot be rolled back once a stream other than `default` has entries.

### 2. Verify the ledger once if you schedule `--resume`

```bash
php artisan chronicle:verify
```

In earlier versions, a checkpoint created while `chronicle:verify` was running could make the next `--resume` skip entries for good. That is fixed, but a resume point you already have may lie past such entries. One full run checks them.

On a [pruned ledger](./pruning.md#verify-a-pruned-ledger) that run fails at the first entry that is left, as the entries before it are gone. Run `chronicle:verify --resume` right after it: it then verifies what is left, from the entry after the oldest one.

### 3. Check the setup

```bash
php artisan chronicle:doctor
```

It finds missing migrations, broken keys and commands that don't run, and says how to fix them. See [Check Your Setup](./doctor.md).

### 4. PostgreSQL ledgers outside the `public` schema

The lock that keeps writes in order now includes the schema, so ledgers in different schemas of one database no longer wait for each other. Stop the workers of the old version before you start the new one. While both are writing, an entry can lose the race, and with the `queued` driver it then lands in `failed_jobs`. A ledger in `public` is not affected.

### New config keys

If you published `config/chronicle.php` before, add these to use them. Without them Chronicle uses the defaults shown:

```php
'streams' => [
    'resolver' => null,
],

'tables' => [
    // ...
    'streams' => env('CHRONICLE_TABLE_STREAMS', 'chronicle_streams'),
],
```

---

## See also

- [Recording Entries](./recording-entries.md) - full `EntryBuilder` API
- [Config Reference](./config-reference.md) - all config keys with defaults
