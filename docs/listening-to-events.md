---
title: Listening to Events
---

# Listening to Events

Chronicle dispatches Laravel events you can listen to:

- `EntryRecorded`, after a successful persist
- `EntryRejected`, when a validator or policy blocks an entry
- [Verification events](./events.md#verification-events-v118), when a verification passes or fails (v1.18)

## Registering listeners

### In `EventServiceProvider`

```php
use Chronicle\Events\EntryRecorded;
use Chronicle\Events\EntryRejected;

protected $listen = [
    EntryRecorded::class => [
        App\Listeners\ForwardToAuditWebhook::class,
        App\Listeners\InvalidateAuditCache::class,
    ],
    EntryRejected::class => [
        App\Listeners\LogRejectedEntry::class,
    ],
];
```

### Via `Event::listen()`

```php
use Chronicle\Events\EntryRecorded;
use Chronicle\Events\EntryRejected;
use Illuminate\Support\Facades\Event;

Event::listen(EntryRecorded::class, function (EntryRecorded $event) {
    // $event->entry is the persisted Entry model
    cache()->forget('audit:latest');
});

Event::listen(EntryRejected::class, function (EntryRejected $event) {
    // $event->reason  - the exception that caused the rejection
    // $event->payload - raw entry attributes at rejection time
    logger()->warning('Chronicle entry rejected', [
        'reason' => $event->reason->getMessage(),
        'action' => $event->payload['action'] ?? null,
    ]);
});
```

## Important: queued driver timing

With a synchronous driver, `EntryRecorded` fires in the request, inside the write transaction. When `driver = 'queued'`, it fires in the **queue worker** instead, after the entry's transaction has committed - so a listener cannot rely on request state such as the authenticated user or the current request. Before v1.14 the event was not fired at all with the queued driver. See [Events Reference](./events.md#when-it-fires) for the full explanation.

## Full event documentation

For payload details, property types, and more examples see the [Events Reference](./events.md).

## See also

- [Events Reference](./events.md) - the payload of every event
- [Alert when verification fails](./compliance-evidence.md#alert-when-verification-fails) - an alert by mail
- [Storage Drivers](./storage-drivers.md) - queued driver and its effect on event timing
- [Extension Architecture](./extending-chronicle.md) - using extensions as an alternative hook point
