---
title: Check Your Setup
description: chronicle:doctor checks keys, checkpoints, verification, anchoring and encryption, and says how to fix what is wrong.
---

# Check Your Setup

A wrong setup often shows late: a missing private key at the first checkpoint, a public key of another pair at the first verification, a replaced encryption key at the next entry. `chronicle:doctor` finds these now and says how to fix each one. New in v1.18.

```bash
php artisan chronicle:doctor
```

```text
Database
  ✓ All tables and columns are there
Signing
  ✗ The public key of chronicle-dev-key does not belong to its private key
    Set the public key that chronicle:key:generate printed with the private key.
Checkpoints
  ! 120 entries of the default stream have waited for a checkpoint for 12 days
    Schedule chronicle:checkpoint, or check that the scheduler runs.
Verification
  ✓ The last verifications passed, and nothing has waited longer than 7 days for one
Anchoring
  - Off
Encryption
  ✓ The key works, and opens the stored subject keys

1 failure, 1 warning.
```

| Mark | Meaning                                          |
|------|--------------------------------------------------|
| `✓`  | Fine                                             |
| `!`  | A warning: it looks wrong, but nothing is broken |
| `✗`  | A failure: something is broken                   |
| `-`  | Off, or not checked because of another failure   |

## When to run it

- After installing Chronicle, once the keys are set.
- After a change of keys, encryption, anchoring or the database.
- In your deploy script, after the migrations.

```bash
php artisan migrate --force
php artisan config:cache
php artisan chronicle:doctor
```

It exits with an error when there is a failure. Warnings don't stop a deploy, unless you ask for it:

| Option             | Description                                                                                                 |
|--------------------|-------------------------------------------------------------------------------------------------------------|
| `--strict`         | Exit with an error on warnings too                                                                          |
| `--max-age=<days>` | How long an entry may wait for a checkpoint, and a stream for a verification (default `7`, at most `36500`) |

Set `--max-age` above the interval you run them at. With a checkpoint each month, use `--max-age=35`.

## What it checks

### Database

| Failure                      | Fix                                                                                                                                  |
|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| A table or column is missing | Run `php artisan chronicle:install --migrate`. If the tables exist elsewhere, check `CHRONICLE_DB_CONNECTION` and `chronicle.tables` |
| The database can't be read   | Check `CHRONICLE_DB_CONNECTION` and that connection in `config/database.php`                                                         |

After a failure here, the checks that read the tables are shown as not checked.

### Signing

It signs a short text with the active key and verifies it with the public key. For each key that signed checkpoints, it also verifies the signature of the oldest and the newest one.

| Failure                                                      | Fix                                                                                                                                   |
|--------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| The active key can't be loaded                               | Set its keys. `php artisan chronicle:key:generate` makes a pair. If the key already signed checkpoints, put its own keys back instead |
| The active key can't sign                                    | Give it a private key, or make a key that has one the active key                                                                      |
| The public key does not belong to the private key            | Set the public key that was printed with the private key                                                                              |
| The signature can't be verified                              | Set the public key that belongs to its private key                                                                                    |
| The key signs with another algorithm than the config says    | Correct its `algorithm`. Its signatures can't be verified until you do                                                                |
| The provider gives another key ID than the one in the config | Let its `keyId()` return the `key_id` of the config it gets                                                                           |
| Another key can't be loaded                                  | A retired key still needs its `provider`, `algorithm` and `public_key`                                                                |
| Checkpoints were signed with a key that is not in the config | Add the key back with its `public_key`. Its private key is not needed                                                                 |
| A key does not accept the signature of a stored checkpoint   | If its keys were replaced, put the old ones back and give the new pair an ID of its own. If not, run `php artisan chronicle:verify`   |
| The signature of a stored checkpoint can't be verified       | Check the `public_key` of that key. A PEM needs real line breaks                                                                      |

:::warning
Never replace a key pair under the same ID. The checkpoints of the old pair can then no longer be verified. Give the new pair its own ID, as in [Rotate Signing Keys](./guide-rotate-signing-keys.md).
:::

### Checkpoints

| Warning                                                          | Fix                                                                                                                 |
|------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Entries have waited for a checkpoint for longer than `--max-age` | [Schedule](./guide-schedule-checkpoints-exports.md) `chronicle:checkpoint`, with `--all-streams` if you use streams |
| Checkpoints from before 1.11 are not backfilled                  | Run `php artisan chronicle:checkpoints:backfill`                                                                    |
| There are no entries yet, and the command is not in the schedule | Schedule it, unless you run it in another way                                                                       |

The schedule only counts while there are no entries. If you run the command from system cron, it can't be seen, but the checkpoints it makes can.

### Verification

| Warning                                                    | Fix                                                                       |
|------------------------------------------------------------|---------------------------------------------------------------------------|
| A stream failed verification                               | Run `php artisan chronicle:verify --resume` and look into what it reports |
| The last verification is older than `--max-age`            | Schedule `chronicle:verify`                                               |
| A stream with entries that old was never verified          | Schedule `chronicle:verify`, with `--all-streams` if you use streams      |
| Nothing was verified yet, and the command is not scheduled | Schedule it, unless you run it in another way                             |

On a [pruned](./pruning.md#verify-a-pruned-ledger) stream the fix says `chronicle:verify --resume`, as a plain run fails there.

A failed verification stays a warning until the whole stream passes again. See [The last verification](./integrity-verification.md#the-last-verification).

### Anchoring

Only when [anchoring](./anchoring.md) is on.

A provider that was added to an old ledger has no anchors yet, so it gives the last warning in this table until the first `chronicle:checkpoint --anchor`. Add `--all-streams` if you use streams.

| Result  |                                                                  | Fix                                                                                                          |
|---------|------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| Failure | No provider is configured, or one can't be loaded                | Correct `chronicle.anchoring.providers`                                                                      |
| Failure | The latest anchor of a provider failed                           | Run `php artisan chronicle:anchor:retry`. It prints the reason                                               |
| Warning | Older anchors failed                                             | The same                                                                                                     |
| Warning | Anchors have been pending for over an hour                       | Run `php artisan chronicle:anchor:retry --status=pending`                                                    |
| Warning | The newest checkpoint over an hour old of a stream has no anchor | Check that a queue worker runs for the anchoring queue, then run `php artisan chronicle:checkpoint --anchor` |

### Encryption

When [encryption](./crypto-shredding.md) is on, or was on and keys of subjects are stored.

| Failure                            | Fix                                                                                                                                                                          |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| The encryption key can't be loaded | Set `CHRONICLE_ENCRYPTION_KEY`                                                                                                                                               |
| It can't encrypt and decrypt       | Set `CHRONICLE_ENCRYPTION_KEY`, or check `chronicle.encryption.kek`                                                                                                          |
| It can't open a stored subject key | Put back the key it was stored with, and keep the current one too: newer subject keys may need it. To change the key, run `chronicle:encryption:rotate-kek` with the old one |

## What it does not do

- It does not verify the ledger, only a few signatures. Use [`chronicle:verify`](./integrity-verification.md).
- It changes nothing, and makes no test anchor.
- It prints no keys.

With [AWS KMS](./kms-aws.md) each run makes a few paid requests: one to sign, and with encryption one to encrypt, one to decrypt, and up to two for each key ID that stored subject keys have. The kms-aws check adds one `DescribeKey` for each KMS key it checks. They show up in CloudTrail. The [anchor-s3](./anchor-s3.md#doctor) check adds two read calls for each bucket.

## Write your own check

A package, or your application, can add checks. Implement `Chronicle\Contracts\DoctorCheck`:

```php
namespace App\Audit;

use Chronicle\Contracts\DoctorCheck;
use Chronicle\Doctor\DoctorResult;

class QueueDoctorCheck implements DoctorCheck
{
    public function group(): string
    {
        return 'Queue';
    }

    public function run(): iterable
    {
        if (config('chronicle.driver') !== 'queued') {
            return [];
        }

        $connection = config('chronicle.queue.connection') ?? config('queue.default');

        yield $connection === 'sync'
            ? DoctorResult::warning(
                'Entries are queued on the sync connection, so they are written during the request',
                'Set CHRONICLE_QUEUE_CONNECTION to a queue with a worker.',
            )
            : DoctorResult::ok("Entries are queued on $connection");
    }
}
```

Tag it in a service provider:

```php
use App\Audit\QueueDoctorCheck;

public function register(): void
{
    $this->app->tag([QueueDoctorCheck::class], 'chronicle.doctor');
}
```

- `group()` is the heading. Use a name from above, such as `Signing`, to add to that group.
- `DoctorResult::ok()` and `::skipped()` take a message. `::warning()` and `::failure()` also take one sentence on how to fix it.
- Return nothing when there is nothing to check.
- Do the work in `run()`, not in the constructor. If `run()` throws, that is a failure with the message of the exception, and the other checks go on.
- Don't change anything, and keep keys out of the messages.

An older Chronicle does nothing with the tag. A package can set it without requiring 1.18.

## See also

- [Installation](./installation.md)
- [Signing and Keys](./signing-and-keys.md)
- [Artisan Commands](./artisan-commands.md)
