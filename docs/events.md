---
title: Events Reference
---

# Events Reference

Chronicle dispatches these Laravel events from `Chronicle\Events\`:

- [`EntryRecorded`](#entryrecorded) and [`EntryRejected`](#entryrejected), when an entry is written or refused
- [Verification events](#verification-events-v118), when a verification of the ledger, an export or the anchors passes or fails (v1.18)

## `EntryRecorded`

```php
Chronicle\Events\EntryRecorded
```

Fired after a Chronicle entry has been successfully persisted.

### Payload

```php
public readonly Entry $entry
```

The fully persisted `Chronicle\Entry\Entry` model.

### When it fires

When and where it fires depends on the storage driver:

| Driver                  | Dispatched by                                    | Where                                               | If a listener throws                                                   |
|-------------------------|--------------------------------------------------|-----------------------------------------------------|------------------------------------------------------------------------|
| `eloquent` / `database` | The `PersistEntry` pipeline stage                | In the request, inside the write transaction        | The entry is rolled back and the exception reaches the `commit()` call |
| `queued`                | `PersistChronicleEntryJob` (since v1.14)         | In the queue worker, after its transaction commits  | The job fails, but the entry stays in the ledger                       |
| `null`                  | Not fired - nothing is persisted                 | -                                                   | -                                                                      |

**Queued driver:** the job computes the chain hash and stores the entry in a transaction, then dispatches the event once that transaction has committed. The job runs with `tries = 1`, so a failed listener is not retried; the failure shows up in `failed_jobs`. Before v1.14 the job never dispatched `EntryRecorded`, so listeners received nothing with this driver.

### Listening

```php
use Chronicle\Events\EntryRecorded;

// In EventServiceProvider
protected $listen = [
    EntryRecorded::class => [
        App\Listeners\NotifyAuditWebhook::class,
    ],
];

// Or inline with a closure
Event::listen(EntryRecorded::class, function (EntryRecorded $event) {
    Log::info('Entry recorded', ['action' => $event->entry->action]);
});
```

---

## `EntryRejected`

```php
Chronicle\Events\EntryRejected
```

Fired when a Chronicle entry is rejected by a validator or policy extension before persisting.

### Payload

```php
public readonly Throwable $reason
public readonly array     $payload
```

| Property   | Type        | Description                                        |
|------------|-------------|----------------------------------------------------|
| `$reason`  | `Throwable` | The exception that caused the rejection            |
| `$payload` | `array`     | The raw entry attributes at the point of rejection |

### When it fires

`EntryRejected` is dispatched by `ChronicleManager` when `commit()` is called and an extension (validator or policy) throws an exception. The entry is never persisted when this event fires.

### Listening

```php
use Chronicle\Events\EntryRejected;

protected $listen = [
    EntryRejected::class => [
        App\Listeners\LogRejectedEntry::class,
    ],
];
```

Example listener:

```php
class LogRejectedEntry
{
    public function handle(EntryRejected $event): void
    {
        Log::warning('Chronicle entry rejected', [
            'reason'  => $event->reason->getMessage(),
            'action'  => $event->payload['action'] ?? null,
            'actor'   => $event->payload['actor_type'] ?? null,
        ]);
    }
}
```

---

## Verification events (v1.18)

Six events say how a verification went, so you can alert on a failure.

| Event                       | Fired when                                          |
|-----------------------------|-----------------------------------------------------|
| `VerificationPassed`        | A verification of the ledger, or of one entry, passed |
| `VerificationFailed`        | It failed                                           |
| `ExportVerificationPassed`  | A verification of an export passed                  |
| `ExportVerificationFailed`  | It failed                                           |
| `AnchorVerificationPassed`  | A verification of checkpoint anchors passed         |
| `AnchorVerificationFailed`  | It failed                                           |

They carry ids, codes and counts, never the content of an entry. They are safe to queue and to post to a chat.

### Payload: ledger

| Property                       | Type                | On     | Description                                                                                     |
|--------------------------------|---------------------|--------|-------------------------------------------------------------------------------------------------|
| `$scope`                       | `VerificationScope` | both   | What was verified, see below                                                                    |
| `$stream`                      | `string`            | both   | The stream. Null on a failure when you verify an entry id that does not exist                   |
| `$checked`                     | `int`               | passed | Entries checked. Checkpoints, for `checkpoints-only`                                            |
| `$failureCode`                 | `string`            | failed | Why it failed, such as `chain_hash_mismatch`. See [Failure types](./integrity-verification.md#failure-types) |
| `$entryId`, `$sequence`        | `?string`, `?int`   | failed | The entry it stopped at, and its position in the stream                                         |
| `$checkpointId`                | `?string`           | failed | The checkpoint it stopped at, when it is not an entry                                           |
| `$fromSequence`, `$toSequence` | `?int`              | both   | The entries the verification covers. Null when it read none                                     |
| `$runId`                       | `?string`           | both   | The id of the recorded `VerificationRun`. Null outside `chronicle:verify`                       |

`$entryId` and `$checkpointId` are both null when nothing is left to point at, such as a range whose entries were all deleted.

`$scope` is a `Chronicle\Verification\VerificationScope`. Its `->value` is one of:

| Value                   | What was verified                                                                               |
|-------------------------|-------------------------------------------------------------------------------------------------|
| `full`                  | The whole stream                                                                                |
| `resume`                | From the last passed run on, with `--resume`                                                    |
| `since-last-checkpoint` | From the last checkpoint on                                                                     |
| `from-checkpoint`       | From a given checkpoint on, or up to a second one                                               |
| `entry-range`           | A range of entries. It is read from the checkpoint before it to the one after, so `$fromSequence` and `$toSequence` can be wider than what you asked for |
| `segment`               | `IntegrityVerifier::verifySegment()`                                                            |
| `checkpoints-only`      | The checkpoints, without the entries                                                            |
| `entry`                 | A single entry. An id that does not exist fails with `not_found`                                |

### Payload: exports

| Property       | Type      | On     | Description                                                                     |
|----------------|-----------|--------|---------------------------------------------------------------------------------|
| `$path`        | `string`  | both   | The directory that was verified                                                 |
| `$stream`      | `string`  | passed | The stream the export holds                                                     |
| `$entryCount`  | `int`     | passed | Entries in the export                                                           |
| `$datasetHash` | `string`  | passed | SHA-256 of `entries.ndjson`                                                     |
| `$chainHead`   | `?string` | passed | Chain hash of the last entry, null for an empty export                          |
| `$failureCode` | `string`  | failed | Why it failed. See [Failure modes](./export-verification.md#failure-modes)      |

### Payload: anchors

| Property       | Type                  | On     | Description                                                              |
|----------------|-----------------------|--------|--------------------------------------------------------------------------|
| `$checked`     | `int`                 | passed | Checkpoints whose anchors were checked                                   |
| `$stream`      | `?string`             | passed | Their stream, null when they are of several                              |
| `$failureCode` | `string`              | failed | `anchor_invalid`, or from v1.20 `anchor_without_checkpoint` and `anchor_index_unreadable` |
| `$failures`    | `list<AnchorFailure>` | failed | One for each anchor: `$checkpointId`, `$provider` and `$stream`. `$provider` is null when the checkpoint has no anchor |

`chronicle:anchor:verify` checks every anchor and lists all that failed in one event. `chronicle:verify --anchors` and `AnchorVerifier` stop at the first one.

### When they fire

| What you run                                                              | Events                                                                 |
|---------------------------------------------------------------------------|------------------------------------------------------------------------|
| `chronicle:verify`                                                        | One, after the run is [recorded](./integrity-verification.md). With `--all-streams`, one per stream |
| `chronicle:verify --anchors`                                              | The one of the ledger, then the one of the anchors if the ledger passed |
| `chronicle:verify --entry`, `chronicle:verify-export`, `chronicle:anchor:verify` | One                                                             |
| `IntegrityVerifier`, `EntryVerifier`, `ExportVerifier`, `AnchorVerifier::verify()` in your code | One per call                                     |
| `CheckpointChainVerifier`, `AnchorVerifier::checkpointHasValidAnchor()`   | None. They are cheap enough to run on every page load                  |

To verify in your code without events, ask for a copy that fires none:

```php
app(IntegrityVerifier::class)->withoutEvents()->verify();
```

### When nothing fires

No event is fired when nothing was verified: the command crashed or never started, the stream or checkpoint you named does not exist, or there are no anchors to verify. The command exits with an error in these cases. Keep an alert on the exit code of your scheduled runs too, as in [Alert when verification fails](./compliance-evidence.md#alert-when-verification-fails).

### If a listener throws

The exception goes to your exception handler. The verification goes on, and its result, the recorded run and the exit code stay the same. This differs from `EntryRecorded`: a broken alert must not hide the failure it was about.

### Listening

```php
use Chronicle\Events\AnchorVerificationFailed;
use Chronicle\Events\ExportVerificationFailed;
use Chronicle\Events\VerificationFailed;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Log;

// In the boot() method of a service provider
Event::listen(function (VerificationFailed|ExportVerificationFailed|AnchorVerificationFailed $event) {
    Log::critical('Chronicle verification failed', (array) $event);
});
```

For a complete example by mail, see [Alert when verification fails](./compliance-evidence.md#alert-when-verification-fails).

## See also

- [Integrity Verification](./integrity-verification.md) - what is checked, and what each failure means
- [Storage Drivers](./storage-drivers.md) - queued driver behaviour and `EntryRecorded` timing
- [Validation](./validation.md) - built-in validators that trigger `EntryRejected`
- [Policies](./policies.md) - built-in policies that trigger `EntryRejected`
