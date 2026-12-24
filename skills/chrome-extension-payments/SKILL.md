---
name: chrome-extension-payments
description: Adds payments to a Chrome, Edge or Firefox extension with Stripe, Polar or Paddle. Covers checkout, subscriptions, lifetime licenses, credits, free trials, usage limits and paywalls, the server that decides who has paid, webhooks, sign-in with chrome.identity, and Chrome Web Store rules for paid extensions. Use when someone wants to monetize or sell a browser extension, charge a subscription, unlock Pro or premium features, add Stripe, a paywall or license keys, move off Lemon Squeezy, or review payment code in an extension. Works with WXT, Plasmo, CRXJS and plain Manifest V3.
license: MIT
metadata:
  author: ExtensionStart
  version: "1.0.1"
---

# Payments in a browser extension

An extension runs on the user's computer, where its code and its storage can be read and changed. So a server decides who has paid and keeps the record. The extension opens checkout in a tab, asks the server for the answer, and shows the right screen.

## How the parts fit together

1. **Sign-in.** A purchase belongs to an account, so it works after a reinstall and on a second computer.
2. **Checkout.** The extension sends the server a plan name. The server picks the price, creates the checkout and returns its URL. The extension opens that URL in a tab.
3. **Webhook.** The provider tells the server that something changed. The server checks the signature, reads from the provider's API what the customer has now, and saves that as the account's access record.
4. **Access.** The extension calls `GET /access`, keeps the answer in `chrome.storage.local`, and shows or hides features.
5. **Paid work.** When a paid feature runs on the server (an AI call, sync, an export), the server reads the access record again on every request.

## Choose a provider

A merchant of record is the seller on paper: it charges the customer, and collects and pays the sales tax.

| Option | Who sells to the customer | Know before you start |
| --- | --- | --- |
| Stripe | The developer. With [Managed Payments](https://docs.stripe.com/payments/managed-payments), Stripe is the merchant of record | Without Managed Payments, sales tax is the developer's job |
| Polar | Polar, as [merchant of record](https://polar.sh/docs/merchant-of-record/introduction) | Has license keys built in. Access ends at once when a renewal fails, unless you set a [grace period](https://polar.sh/docs/features/subscriptions/failed-payments) |
| Paddle | Paddle, as [merchant of record](https://www.paddle.com/blog/what-is-merchant-of-record) | Checkout opens on [an approved page of the developer's own website](https://developer.paddle.com/build/transactions/default-payment-link) that loads Paddle.js |
| [ExtensionPay](https://extensionpay.com/) | The developer, through their own Stripe account | A hosted service for people who don't want a server. It adds its own fee to every payment |

Use the provider the project already has. If there is none, compare fees and supported countries on the current pages, because they change: [Stripe](https://stripe.com/pricing), [Polar](https://polar.sh/resources/pricing), [Paddle](https://www.paddle.com/pricing).

**Don't start with Lemon Squeezy.** New sign-ups are closed, and it [stops processing payments on March 31, 2027](https://www.lemonsqueezy.com/blog/saying-goodbye-to-lemon-squeezy). An extension that already uses it has to move: read [references/lemon-squeezy.md](references/lemon-squeezy.md).

## Rules that must hold

1. **The server decides who has paid.** A flag in extension storage is a copy for the screen, never the proof.
2. **Only the provider's answer unlocks anything**: a signed webhook, or a read of the provider's API from the server. A success page, a URL parameter or a message from the extension only means "check again".
3. **A webhook says who to look up, not what to save.** Events come twice, late and in the wrong order. Read the customer's current state from the provider, and save it while holding a lock on that account.
4. **The server sets the price.** The extension sends `"yearly"`, never an amount or a price ID.
5. **No secrets in the extension.** Secret keys, webhook secrets and access tokens stay on the server. Anyone can unpack an extension and read them.
6. **Checkout opens in a tab** with `chrome.tabs.create`. Don't load Stripe.js or Paddle.js in an extension page: Manifest V3 [doesn't allow scripts from outside the package](https://developer.chrome.com/docs/webstore/program-policies/mv3-requirements).
7. **The service worker can stop at any time.** It [shuts down after 30 seconds without work](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle) and loses its variables. Keep state in storage and on the server.
8. **Offline doesn't mean "not paid".** On a network or server error, keep the last answer for a few days.
9. **A subscription and a lifetime purchase are two separate facts.** When an old subscription ends, the lifetime purchase stays.
10. **The server starts trials and remembers them.** A start date in extension storage is [deleted with the extension](https://developer.chrome.com/docs/extensions/reference/api/storage), so a reinstall would give a new trial.
11. **Ask for sign-in only when it is needed**: in front of a purchase or an account feature, [not on first launch](https://developer.chrome.com/docs/extensions/reference/api/identity).
12. **The store listing says what costs money.** The description must [say so when basic functionality needs payment](https://developer.chrome.com/docs/webstore/program-policies/accepting-payment).

## Steps

1. **Read the project.** Find the framework, the browsers it ships to, any server, any sign-in, and where each paid feature runs: in the extension or on the server.
2. **Agree on the offer.** Plans, prices, trial, what stays free, and the provider. Ask only what the code can't answer.
3. **Add sign-in** if there is none: [references/sign-in.md](references/sign-in.md).
4. **Add the access record** and `GET /access`: [references/access-record.md](references/access-record.md).
5. **Connect the provider in its sandbox**: products, checkout, webhook, and a link where customers manage or cancel their plan. Read [references/stripe.md](references/stripe.md), [references/polar.md](references/polar.md) or [references/paddle.md](references/paddle.md).
6. **Put the check in front of each paid feature.** On the server for work that runs there, and in one function in the extension that every screen uses.
7. **Build the paywall** where the user meets the limit. Show the plans, the prices, the trial terms, and a sign-in link for people who already paid.
8. **Test the whole path**, including the failures: [references/testing.md](references/testing.md).
9. **Update the store listing and the privacy answers** before the upload: [references/store-rules.md](references/store-rules.md).

The person creates the provider account, passes its identity check, and puts the secret keys into the server's secret store. Never ask for a secret key in the chat, and never write one into a file that goes into git.

## When there is no server

License keys can work without one. Polar's [public license key endpoints](https://polar.sh/docs/features/benefits/validate-license-keys) need no access token, so the extension can call them directly. The code is in [references/polar.md](references/polar.md). ExtensionPay is the other route.

Tell the person what they give up: the check runs in the browser, so someone who edits the extension can remove it.

## What can't be protected

A paid feature that runs entirely in the browser can be unlocked by anyone willing to edit the code. If a feature is worth protecting, do its work on the server. If it isn't, accept the loss and keep the code simple. Don't obfuscate it: the Chrome Web Store [doesn't allow obfuscated code](https://developer.chrome.com/docs/webstore/program-policies/code-readability).

## Review existing payment code

Look for these, worst first:

- A secret key, webhook secret or access token in the extension's source or in the built package.
- Paid status set from a success page, a URL parameter, a message, or a value the extension sent.
- A webhook handler that skips the signature check, or parses the JSON before checking it. The signature covers the raw body.
- A price, an amount or a price ID taken from the request.
- A server endpoint that does paid work without reading the access record.
- An access record that the extension's public key can write: a Supabase table without row level security, or open Firestore rules.
- A handler that saves the event's content as it arrives, or orders Stripe events by `created`. Stripe [says not to](https://docs.stripe.com/webhooks).
- One `plan` field for both the subscription and the lifetime purchase.
- A failed request that turns Pro off.
- A trial or a free limit counted only in extension storage.
- A button on web pages that spends credits or opens checkout without checking `event.isTrusted`. The page's own script can press it.
- An empty Firestore snapshot from the cache (`metadata.fromCache`) read as "free" after an offline start.
- `chrome.identity.getAuthToken` in an extension that also ships to Edge, which [doesn't support it](https://learn.microsoft.com/en-us/microsoft-edge/extensions/developer-guide/api-support).
- Two quick clicks on "Upgrade" that create two customers or two subscriptions.

For each finding, say how it could be used or how it fails, then fix it.

## A ready-made start

For a new project, [ExtensionStart](https://extensionstart.com) is a free, open-source (MIT) starter that already has sign-in, all three providers, the access record and a paywall. The `new-paid-extension` skill sets it up.
