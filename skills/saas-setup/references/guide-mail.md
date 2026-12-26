---
version: 2.1.0
---

# Sending email

Every email goes out through one provider, **AWS SES or Resend**, from one module: `features/mail` (`sendMail`), with the `mail_messages` log table and the `{project}-mail` queue. That covers sign-in links, notices, product messages and platform news. Read this before adding an email, a sender or anything that calls the provider.

**The rule:** nothing calls `sendEmail()` except `features/mail/mail.queue.ts` and the admin test email (`cli email`), which skips the log on purpose to check the provider end to end.

## The provider: AWS SES or Resend

Pick one per project and write only its adapter, `apps/api/src/integrations/email/ses.ts` or `resend.ts`. Both export the same `sendEmail()`, which returns the provider's message id. Nothing outside the adapter and its webhook handler names the provider. If the project hasn't chosen, ask the user.

| | AWS SES | Resend |
| --- | --- | --- |
| Choose it for | the lowest price at volume, or a team already on AWS | the quickest setup |
| Before the first send | verify the domain, then ask AWS to lift the sandbox | verify the domain; a sending subdomain such as `mail.example.app` is recommended |
| Secrets | AWS access key id and secret | `RESEND_API_KEY`, and the webhook signing secret |
| Call | the SES v2 API, signed with SigV4 | `POST https://api.resend.com/emails` with `fetch`, no SDK |
| Provider-side dedupe | none; our `idempotencyKey` does it | also send our key as the `Idempotency-Key` header (256 characters at most, kept 24 hours) |
| Hard bounce | bounce event, type `Permanent` | `email.bounced` with `data.bounce.type` of `Permanent` |
| Complaint | complaint event | `email.complained` |
| Webhook check | the SNS message signature | the `svix-*` headers, verified against the raw body |
| Test addresses | `bounce@simulator.amazonses.com`, `complaint@simulator.amazonses.com` | `bounced@resend.dev`, `complained@resend.dev` |

On Resend, a `429` means the rate limit (10 requests a second per team by default). Let the mail queue retry it.

## `sendMail()`

```ts
await sendMail(env, db, {
  stream: "transactional",
  kind: "welcome",                    // what `cli mail list --kind` filters on
  to,
  ...renderWelcome({ … }),            // subject, html, text
  // from: default hello@, replyTo: default contact@ (EMAIL_ADDRESSES)
  idempotencyKey: `welcome:${userId}`,
});
```

It writes a `mail_messages` row and puts its id on the mail queue; the consumer sends it and records the provider's message id. The caller never waits for the provider, and a failed send is retried with backoff (up to 8 times, then the recovery cron re-queues it for up to a day).

- **`idempotencyKey`:** pass one whenever the same email could be asked for twice (a retried webhook, a cron overlapping itself). The second call returns the first row with `duplicate: true`.
- **`immediate`:** sends inside the request and throws if the provider fails. Only for mail a person is waiting on (the sign-in link), so the form can show the error.
- **`sensitive`:** the body is never stored. Needs `immediate`. Use it for anything that grants access.
- **Streams:** `transactional` (everything today) and `marketing` (platform news to users, not built yet). Marketing will need a one-click unsubscribe (`List-Unsubscribe` headers) before its first send.

## Suppression

`mail_suppressions` holds addresses that must not get mail, keyed by the normalized address. The mail queue checks it before every send, and `sendMail` checks it when the row is written.

| Event | What happens |
| --- | --- |
| Hard bounce | `all`: nothing more goes to the address |
| Complaint | `all` |
| Any other bounce, or a delay | nothing |
| By hand | `pnpm cli mail suppress <email>` / `unsuppress` |

A suppressed send is stored with status `suppressed`, so the log still shows it was asked for. The provider's webhook (`features/webhooks/webhooks.route.ts`) writes the suppressions.

The provider may keep its own suppression list too. Resend adds an address after a hard bounce or a complaint, so `unsuppress` must also remove it there, or mail stays blocked.

## Retention and local dev

- Bodies are cleared after 30 days (cron at 03:00 UTC); the row (who, what, when, status) stays.
- Without provider keys, or when the sender is under `localhost`, nothing is sent: the email, text included, is written to the api log and the row is marked `sent`. Copy sign-in links from there.
- Local dev with the provider keys in `apps/api/.dev.vars` sends platform mail for real, since `auth@` and `hello@` are always on the verified domain. Their bounces reach the production webhook, not your local database (on SES, because local sends name the production configuration set).

## Adding an email

1. Write the template next to its peers (`features/mail/templates.ts`) returning `{ subject, html, text }`.
2. Call `sendMail()` with a new `kind` in snake case and an `idempotencyKey` built from the ids that make it unique.
3. If it's marketing, stop: build the unsubscribe first.

## Why it's built this way

| Decision | Why |
| --- | --- |
| A module in `apps/api`, not its own Worker | `apps/api` owns every binding and secret. While `sendMail()` is the only way in, it can move to a Worker later. |
| Sign-in sends inside the request | The form must fail if the provider fails, instead of promising a link that never comes. It also keeps the link out of the queue and the log. |
| One provider per project, behind one adapter | A second live provider means two webhooks and two reputations to look after. Switching means one new adapter and its webhook handler. |
| One suppression list for all mail | A dead inbox is dead for every kind of mail. One bounce is enough. |
| Only permanent bounces are suppressed | A full inbox or a busy server is temporary. Revisit if the bounce rate climbs. |
| Every platform address in `packages/shared/src/addresses.ts`, the same in every environment | The production domain is the verified identity (with Resend on a sending subdomain, that subdomain is, and the senders move to it) and the only one with an inbox (Google Workspace: `admin@` is the mailbox, the others are its aliases). Sign-in from `auth@`, other platform mail from `hello@`, so inbox filters can tell access links from notices; replies go to `contact@`. |

## Checking what went out

```sh
pnpm cli mail list --to someone@example.com
pnpm cli mail list --kind sign_in --status failed
pnpm cli mail show <id>
pnpm cli mail            # the same as a menu
pnpm cli mail guide      # the bounce and complaint test, step by step
```
