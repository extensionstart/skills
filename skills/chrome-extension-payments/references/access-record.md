# The access record

One row per account, on the server, says what that account has paid for. Everything else reads it.

## What to store

| Field | Meaning |
| --- | --- |
| `customerId` | The provider's customer ID, when the provider has its own |
| `subscription` | The current subscription as `{ status, plan, periodEnd, endsAt }`, or `null` |
| `lifetime` | The ID of a paid one-time purchase that wasn't refunded, or `null` |
| `trialUsed` | `true` once this account has had a trial |

- Keep `subscription` and `lifetime` apart. With a single `plan` field, the end of an old subscription wipes out a lifetime purchase.
- A plan that was cancelled stays `active` until its last day. `endsAt` is that day, or `null` while the plan renews. Show it: a customer who cancels and still reads "Renews on" thinks it didn't work.
- Create the row together with the account, so there is always a row to lock.
- Let only the server write it. On Supabase, [turn on row level security](https://supabase.com/docs/guides/database/postgres/row-level-security) for the table and add no policy that lets a user write. In Firestore, refuse client writes in the [security rules](https://firebase.google.com/docs/firestore/security/get-started). The project's public key ships in the extension, so an open table lets anyone give themselves Pro.
- Which statuses count as paid is a decision. The samples here use `trialing`, `active` and `past_due`. A `past_due` customer keeps access while the provider retries the card, and sees a message asking them to update it.

## Write it in one place

One function writes the record. It runs after a webhook, when the success page loads, and before a new checkout. Each time it reads the customer's subscriptions and purchases from the provider and saves the result. That makes duplicates, late events and events in the wrong order harmless, because every run saves the current state.

The samples call two storage functions that you write for your database:

- `store.accountForCustomer(customerId)` finds the account that has this customer ID.
- `store.update(accountId, change)` does four things:
  1. It starts a transaction and locks the account's row.
  2. It calls `change` with the row.
  3. It saves what `change` returns, and returns it.
  4. If `change` throws, it saves nothing.

**The lock matters.** Two events can arrive together. Without a lock, the slower handler can save older data last. In Postgres, use [`SELECT ... FOR UPDATE`](https://www.postgresql.org/docs/current/explicit-locking.html). In Firestore, read the document inside a server-side [transaction](https://firebase.google.com/docs/firestore/transaction-data-contention). The lock covers one account, so other customers don't wait.

**Limit the wait.** Give every call to the provider a time limit, about 10 seconds. The row stays locked until the provider answers, and the webhook has to answer too.

**Let errors through.** If the provider or the database fails, the webhook must answer with a 5xx status, so that the provider sends the event again.

**If the handler can't call the provider's API**, save the event's content together with its time, and skip an event that is older than the saved one. Apply an event with the same time. Paddle documents [`occurred_at`](https://developer.paddle.com/webhooks/about/respond-to-webhooks) for this. For Stripe, read the current state instead: its docs say [not to order events by `created`](https://docs.stripe.com/webhooks).

## Answer the extension

`GET /access` checks the sign-in token, reads the record and returns only what the screen needs:

```json
{ "paid": true, "plan": "yearly", "status": "active", "periodEnd": 1798761600, "endsAt": null }
```

Leave out customer IDs and anything else from the provider. A call from an extension page or the service worker is a cross-origin request, so answer with CORS headers for your extension's origin. Then the extension [doesn't need a host permission](https://developer.chrome.com/docs/extensions/develop/concepts/network-requests) for your server.

## Read it in the extension

```js
// extension/access.js: runs in the service worker.
const API = "https://api.example.com";
const GRACE_DAYS = 7;

/** Asks the server who has paid. `getToken` resolves to null when nobody is signed in. */
export async function refreshAccess(getToken) {
  try {
    const token = await getToken();
    if (!token) return await chrome.storage.local.remove("access");
    const response = await fetch(`${API}/access`, {
      headers: { Authorization: `Bearer ${token}` },
    });
    if (!response.ok) return; // the server has a problem: keep the last answer
    const { paid, plan } = await response.json();
    await chrome.storage.local.set({ access: { paid, plan, checkedAt: Date.now() } });
  } catch {
    // Offline: keep the last answer. A network error never means "not paid".
  }
}

/** For showing and hiding things. The server checks again before it does paid work. */
export async function hasPro() {
  const { access } = await chrome.storage.local.get("access");
  if (!access?.paid) return false;
  return Date.now() - access.checkedAt < GRACE_DAYS * 24 * 60 * 60 * 1000;
}
```

- Call `refreshAccess` when the browser starts, when the popup or side panel opens, and after sign-in.
- Every screen calls `hasPro`. Screens that stay open listen to `chrome.storage.onChanged`.
- Content scripts can read `chrome.storage.local` by default. Keep the sign-in token away from them with [`setAccessLevel`](https://developer.chrome.com/docs/extensions/reference/api/storage), and treat messages from content scripts [as possibly crafted by the page](https://developer.chrome.com/docs/extensions/develop/security-privacy/stay-secure). The page can also press the buttons that you add to it, so check [`event.isTrusted`](https://developer.mozilla.org/en-US/docs/Web/API/Event/isTrusted) before a click spends credits or opens checkout.
- If the extension listens to Firestore instead of calling `GET /access`, skip snapshots with [`metadata.fromCache`](https://firebase.google.com/docs/firestore/manage-data/enable-offline). When the browser starts offline they are empty, and a paying customer would look free.

## Wait for a payment

The customer pays in a tab, and the popup closes. When it opens again, show "Waiting for your payment" and call `refreshAccess` every few seconds until `paid` is true or the person cancels. Save that waiting state in storage, because the service worker may stop meanwhile.

To unlock faster in Chrome and Edge, the success page can send the extension a message through [`externally_connectable`](https://developer.chrome.com/docs/extensions/reference/manifest/externally-connectable). The message only says "check again". Firefox [doesn't support this key](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/externally_connectable), so keep the polling.

## Protect paid work

Each server endpoint that does paid work checks the sign-in token, reads the record, and answers `402` when the account hasn't paid. Do this even when the extension has already checked. A changed extension can call the endpoint directly.

## Free limits

- **Work on the server:** count uses per account in the database, in the same transaction that checks the limit.
- **Work in the browser:** a counter in extension storage is enough to show the paywall. It starts again after a reinstall, and that is usually fine.

Show the number that is left before the last free use, so the paywall is no surprise.

## Credits

Credits add up, so "read the current state" isn't enough. Keep a list of entries on the server, one for each grant and each spend:

- Give each entry a unique ID: the paid invoice or payment ID for a grant, and an ID that the extension makes for a spend. Skip an entry whose ID is already there. Then a repeated event adds nothing, and a repeated request costs nothing.
- Take the credits before the work starts, in one transaction with the balance check. Give them back with a new entry if the work fails.
- Never collect spends while offline.

## Trials

Let the provider run the trial, and let the server decide who gets one. `trialUsed` stays true after the trial ends, and checkout leaves the trial out for that account. Someone can still make a second account with another email. A trial that asks for a card makes that harder.
