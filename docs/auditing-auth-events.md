---
title: Auditing Auth Events
description: Record Laravel's logins, logouts, failed logins, lockouts, password resets, registrations and email verifications with one line of setup.
---

# Auditing Auth Events

Laravel fires an event when someone signs in, fails to, or resets a password. Since v1.18 Chronicle can record these events for you. It is **opt-in**: nothing is recorded until you turn it on.

## Turn it on

```dotenv
CHRONICLE_AUTH_EVENTS=true
```

That is all, also when you published `config/chronicle.php` before v1.18. If you cache your configuration, run `php artisan config:cache` again.

## What is recorded

| Laravel event | Action | Actor | Subject | Metadata |
|---|---|---|---|---|
| `Login` | `auth.login` | The user | The user | `guard`, `remember` |
| `Logout` | `auth.logout` | The user | The user | `guard` |
| `Failed`, the account exists | `auth.failed` | Guest | The account | `guard` |
| `Failed`, no such account | `auth.failed` | Guest | Guest | `guard` |
| `Lockout` | `auth.lockout` | Guest | Guest | |
| `PasswordReset` | `auth.password_reset` | The signed-in user, or else the account | The account | |
| `Registered` | `auth.registered` | The signed-in user, or else the account | The account | |
| `Verified` | `auth.verified` | The signed-in user, or else the account | The account | |

A guest has the type `guest` and the id `guest`. A failed login is the act of a guest, also on an existing account: whoever typed the password did not prove to be its owner.

These are normal entries. They go through your validators, policies and context resolvers, and `chronicle:verify` covers them. Turn on [`RequestContextResolver`](./context-resolvers.md) to record the IP address and user agent with each one.

To find the failed logins on an account:

```php
Chronicle::query()
    ->action('auth.failed')
    ->forSubject($user)
    ->get();
```

## Choose the events

Publish the config and remove the events you don't want:

```php
// config/chronicle.php
use Illuminate\Auth\Events\Failed;
use Illuminate\Auth\Events\Login;

'auth_events' => [
    'enabled' => env('CHRONICLE_AUTH_EVENTS', false),
    'events' => [
        Login::class,
        Failed::class,
    ],
    'identifiers' => [],
],
```

An event Chronicle cannot record throws an `InvalidArgumentException` when the application boots, so a typo does not go unnoticed. Without the `events` key, all seven are recorded.

## Keep what was typed

For a failed login on an account that does not exist, and for a lockout, the entry does not say which email address was tried. List the login fields to keep them:

```php
'identifiers' => ['email'],
```

They are stored in the metadata of `auth.failed` and `auth.lockout` entries:

```json
{"guard": "web", "identifiers": {"email": "someone@example.com"}}
```

Only text and numbers are kept, up to 255 characters. A field whose name says it holds a secret, such as `password`, `passcode`, `api_token`, `pin` or `otp`, is refused.

:::caution Personal data
An entry cannot be edited or removed on its own later, so decide first whether you need this.

- People sometimes type their password into the email field.
- With [encryption](./crypto-shredding.md) on, entries are encrypted with the key of their subject. Entries about unknown accounts and lockouts all share the key of the guest, so you cannot erase one person's address alone.
- [Erasing](./gdpr-erasure.md) a subject is final, the guest included: later entries about it are stored in clear text. Chronicle then leaves the typed fields out of them, but what your context resolvers add, such as the IP address, is readable.
:::

## When an entry cannot be written

Signing in does not depend on the ledger. When an entry cannot be written, for example because the audit database is down, an `AuthEventNotRecordedException` goes to your exception handler and the request goes on. It names the event, and the cause is its previous exception. Nobody is locked out, but the event is missing from the ledger, so make sure someone sees these errors.

An entry refused by a validator or policy is reported the same way, and [`EntryRejected`](./events.md) fires.

There is one exception. When the error also undid a transaction your application opened, as after a deadlock or a lost connection, it is thrown. The work of your transaction is gone, and going on would hide that.

## Good to know

- **Throttle your login route.** Every failed login is an entry, and Chronicle does not drop any, so an attack adds one per attempt. The [`queued` driver](./guide-queue-driver.md) keeps the writes out of the request.
- **Check what your login does with blocked attempts.** Laravel's `throttle` middleware answers them without firing an event, so they are not recorded. Breeze fires `Lockout` for each one. Fortify does so only when `limiters.login` in `config/fortify.php` is `null`. The config it publishes uses the `throttle` middleware instead.
- **`OnlyAuthenticatedUsersPolicy` refuses every entry made while nobody is signed in.** With it on, failed logins and lockouts are not recorded, and neither is a password reset or registration by a guest. It looks at your default guard, so a login on another guard is refused too.
- **`RateLimitPolicy` counts per actor**, and all guests are one actor. Under an attack it drops failed logins above the limit.
- **Remember-me sign-ins** are recorded as `auth.login` with `remember` set to `true`.
- **A wrong two-factor code in Fortify is not a `Failed` event.** Fortify fires its own `Laravel\Fortify\Events\TwoFactorAuthenticationFailed`, with the account in `$user`, and Chronicle does not record it. Listen for it and [record an entry](./recording-entries.md) yourself.
- **A stream resolver runs for these entries too.** Nobody is signed in on a failed login or a lockout, so a resolver that reads `auth()->user()->tenant_id` fails, and the entry is reported instead of recorded. Use `auth()->user()?->tenant_id` and return `null` for the default stream.
- **API tokens** (Sanctum, Passport) don't fire these events, so requests with a token are not recorded.
- **Laravel fires these events, or your starter kit does.** With your own controllers, check that they dispatch `Registered`, `PasswordReset` and `Lockout`.

## See also

- [Recording Entries](./recording-entries.md) - record any other event yourself
- [Context Resolvers](./context-resolvers.md) - add the IP address and user agent
- [Compliance Evidence](./compliance-evidence.md) - which controls this helps with
- [Config Reference](./config-reference.md#auth_events)
