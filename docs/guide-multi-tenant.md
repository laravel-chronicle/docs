---
title: Give Each Tenant Its Own Audit Trail
description: Set up one hash chain per tenant, so each tenant's audit trail can be verified, exported and pruned on its own.
---

# Give Each Tenant Its Own Audit Trail

This guide sets up one [stream](./streams.md) per tenant in an application where all tenants share a database. You need Chronicle 1.18 or later, with its migrations run.

If every tenant has a database of its own, and Chronicle's tables are in it, each tenant already has a separate ledger. You don't need streams.

## 1. Make the tenant known

Add the tenant's id to Laravel's [context](https://laravel.com/docs/context) where you find out which tenant a request is for, for example in a middleware:

```php
use Illuminate\Support\Facades\Context;

Context::add('tenant_id', $tenant->id);
```

Laravel passes the context on to the jobs you dispatch, so entries recorded in a job land in the right stream too.

A scheduled command has no tenant. Set it when you loop over them:

```php
foreach (Tenant::all() as $tenant) {
    Context::add('tenant_id', $tenant->id);

    // work for this tenant
}

Context::forget('tenant_id');
```

## 2. Add the resolver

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

If you published `config/chronicle.php` before 1.18, add the `streams` block to it.

Entries without a tenant, such as those of your own staff, go to the `default` stream. Look there now and then: a tenant's entry in it means the tenant was not set.

```bash
php artisan chronicle:stats --by-stream
```

## 3. Schedule checkpoints and verification

```php
// routes/console.php
use Illuminate\Support\Facades\Schedule;

Schedule::command('chronicle:checkpoint --all-streams')->daily();

Schedule::command('chronicle:verify --all-streams --resume')
    ->dailyAt('03:00')
    ->emailOutputOnFailure('ops@example.com');
```

Keep `--all-streams` on both. Without it they only work on the `default` stream.

A stream with no new entries keeps its latest checkpoint and does not get a new one. With [anchoring](./anchoring.md) on, every new checkpoint is anchored, so expect up to one anchor per stream and run.

To show a tenant when their trail was last checked:

```php
$run = Chronicle::lastVerification("tenant:{$tenant->id}");

$run?->isPassed();
$run?->finished_at;
```

## 4. Show a tenant their entries

Queries cover every stream, so always name the tenant's:

```php
$entries = Chronicle::stream("tenant:{$tenant->id}")
    ->query()
    ->latest()
    ->cursorPaginate(50);
```

Take the tenant from the signed-in user, not from the request. The [web interface](./web-ui.md) shows all streams and is meant for your own staff.

## 5. Hand over an export

```bash
php artisan chronicle:export storage/app/exports/tenant-12 --stream=tenant:12
php artisan chronicle:verify-export storage/app/exports/tenant-12
```

The export holds only that tenant's entries. Its signature covers the stream name, so it cannot be passed off as another tenant's. Give the tenant the directory and your public key. How they check it is in the [Export Verification Guide](./export-verification.md).

For a summary instead of the entries, use `chronicle:report report.html --stream=tenant:12`.

## 6. Keep retention per tenant

```bash
# Keep one year for this tenant
php artisan chronicle:prune --older-than=365 --stream=tenant:12

# Protect a subject in this tenant's stream only
php artisan chronicle:legal-hold place "App\\Models\\User" 42 --stream=tenant:12
```

Entries covered by a checkpoint are protected, so pruning them needs `--force`. A pruned stream no longer verifies from its start. The other streams are not affected. Read [Pruning & Retention](./pruning.md) first.

When a tenant leaves, export their stream before you prune it.

## A user in several tenants

A subject has one encryption key for the whole ledger. If user 42 belongs to two tenants and one of them asks for erasure, the user's data becomes unreadable in both streams. Check for other memberships before you run `chronicle:subject:erase`.

The proof of the erasure goes to the stream your resolver picks. From the command line that is usually `default`. To put it in the tenant's stream:

```php
Chronicle::eraseSubject('App\\Models\\User', '42', 'dpo@example.com', 'Art. 17 request #123', stream: 'tenant:12');
```

## Test it

```php
use Chronicle\Entry\Entry;
use Chronicle\Facades\Chronicle;
use Illuminate\Support\Facades\Context;

it('records in the stream of the tenant', function () {
    Context::add('tenant_id', 12);

    Chronicle::record()
        ->actor(User::factory()->create())
        ->action('invoice.sent')
        ->subject(Invoice::factory()->create())
        ->commit();

    expect(Entry::query()->sole()->stream)->toBe('tenant:12');
});
```

## See also

- [Streams](./streams.md) - all options, and what streams share
- [Schedule Checkpoints & Exports](./guide-schedule-checkpoints-exports.md)
- [GDPR Erasure](./gdpr-erasure.md)
