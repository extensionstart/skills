# Polar

Polar is the merchant of record: it sells to the customer and handles the sales tax. Read [access-record.md](access-record.md) first.

There are two ways to use it:

- **With your server:** accounts, webhooks and the access record. Start here for subscriptions and paid work on a server.
- **With license keys and no server:** the extension checks the key directly. See the end of this page.

## Set up the sandbox

The [sandbox](https://polar.sh/docs/integrate/sandbox) is separate from production, with its own account and its own tokens.

1. Create a [feature flag benefit](https://polar.sh/docs/features/benefits/feature-flags) called "Pro features".
2. Create one product per plan (monthly, yearly, one-time) and attach the benefit to each. The code then checks one benefit, whatever the customer bought.
3. Add a webhook endpoint for `customer.state_changed`. Polar says [this event alone is usually enough](https://polar.sh/docs/integrate/webhooks/events) to give and remove access.
4. Save the access token and the webhook secret in the server's secret store.

## Checkout

The server does this:

1. It makes sure that the Polar customer exists. It asks for the customer by your account ID (`GET /v1/customers/external/{accountId}`), and when Polar answers `404`, it [creates the customer](https://polar.sh/docs/features/customer-management) with the account's verified email and your account ID as `external_id`. You don't need to store a Polar customer ID.
2. It maps the plan name to a product ID and creates a [checkout session](https://polar.sh/docs/features/checkout/session) with:
   - `products`: the one product for this plan.
   - `external_customer_id`: your account ID.
   - `success_url`: your thank-you page. Reaching it isn't proof of payment.
   - `allow_trial: false` when this account has already had a trial.
   - `customer_ip_address`: the buyer's address, taken from the request. Polar picks the currency and the billing country by it, and [would see your server's address](https://polar.sh/docs/features/checkout/session#currency-and-customer-ip-address) otherwise.

The extension opens the returned `url` in a tab. Create a new session for every click, because sessions expire after 24 hours.

**Don't skip the first step.** For a customer it knows, Polar [locks the email field](https://polar.sh/docs/features/checkout/session#external-customer-id). Otherwise the buyer can type any email, and when that email already belongs to a customer, [the purchase goes to that customer](https://github.com/polarsource/polar/blob/main/server/polar/checkout/service.py). The account that paid then stays locked.

If the email is taken, Polar answers `422` when you create the customer. Look the existing one up by email (`GET /v1/customers/?email=...`) and set its `external_id`. This works [once per customer](https://polar.sh/docs/features/customer-management#external-id). If it already has another one, save Polar's own customer ID with this account and use that everywhere: `customer_id` at checkout, `data.id` in the webhook, and `/v1/customers/{id}/state` to read the state.

## Webhook

Verify the signature with the SDK and the raw body: `webhooks.validateEvent(rawBody, headers, secret)` from `@polar-sh/sdk/2026-10`, which needs Node 24 or later. Answer `403` when it throws `PolarWebhookVerificationError`. Polar [tries 10 times](https://polar.sh/docs/integrate/webhooks/delivery) and gives each attempt 10 seconds, and it turns the endpoint off after 10 failed events in a row.

Then take the account ID from the event (`data.external_id`), read the current state, and save it inside `store.update`:

```js
// server/polar.js: what this account has in Polar right now.
const PRO_BENEFIT_ID = "00000000-0000-0000-0000-000000000000"; // your "Pro features" feature flag

export async function readFromPolar(accountId, { token, api = "https://api.polar.sh" }) {
  const response = await fetch(
    `${api}/v1/customers/external/${encodeURIComponent(accountId)}/state`,
    {
      headers: { Authorization: `Bearer ${token}`, "Polar-Version": "2026-10" },
      signal: AbortSignal.timeout(10_000),
    },
  );
  if (response.status === 404) return { paid: false }; // never bought anything
  if (!response.ok) throw new Error(`Polar answered ${response.status}`);
  const state = await response.json();
  return { paid: state.granted_benefits.some((g) => g.benefit_id === PRO_BENEFIT_ID) };
}
```

For the sandbox, pass `api: "https://sandbox-api.polar.sh"`. The same answer also lists the [active subscriptions](https://polar.sh/docs/integrate/customer-state), for the plan name and the period end. When `cancel_at_period_end` is true there, the plan ends on that day instead of renewing.

With Polar, the record can be as small as this `paid` value. Test one case in the sandbox: someone buys lifetime while a subscription runs, and then the subscription ends. Pro must stay.

## Decisions to make

- **Failed renewals.** Polar removes the benefit as soon as a renewal fails, unless you set a [grace period](https://polar.sh/docs/features/subscriptions/failed-payments). It retries the card for about three weeks, so a grace period of a few days keeps honest customers working. When such a customer presses Upgrade, open the customer portal, where they can fix the card. Polar refuses [a second subscription](https://polar.sh/docs/features/subscriptions/introduction#multiple-subscriptions-per-customer), but it still sells them lifetime, while the old subscription goes on trying the card.
- **From a subscription to lifetime.** When the lifetime payment succeeds, cancel the subscription, or the customer pays twice.
- **Cancellations.** `subscription.canceled` doesn't end access. The customer keeps it [until `subscription.revoked`](https://polar.sh/docs/integrate/webhooks/events). The benefit check above already follows this.
- **Refunds.** For a one-time purchase, choose [Revoke Benefits](https://polar.sh/docs/features/refunds), or set `revoke_benefits` in the API, where it is off by default. A refund of a subscription payment doesn't end the subscription: cancel or revoke it. When a customer wins a chargeback, Polar [takes the benefits back by itself](https://github.com/polarsource/polar/blob/main/server/polar/dispute/service.py).
- **Repeated trials.** Turn on [Prevent trial abuse](https://polar.sh/docs/features/subscriptions/trials).

## Manage and cancel

Every organization has a hosted [customer portal](https://polar.sh/docs/features/customer-portal/introduction) at `https://polar.sh/<org-slug>/portal`. Customers sign in there with their email, or the server creates [a link that signs them in](https://polar.sh/docs/features/customer-portal/navigate-customers).

## License keys without a server

Create a [license key benefit](https://polar.sh/docs/features/benefits/license-keys) with an activation limit, and attach it to the product. The customer gets the key after paying and types it into the extension.

These [public endpoints](https://polar.sh/docs/features/benefits/validate-license-keys) need no access token, so nothing secret ships. They accept requests from any origin, so the extension needs no host permission.

```js
// extension/license.js: Polar license keys, checked without a server of your own.
const API = "https://api.polar.sh/v1/customer-portal/license-keys";
const ORGANIZATION_ID = "your-organization-id"; // public, safe to ship

const post = (path, body) =>
  fetch(`${API}/${path}`, {
    method: "POST",
    headers: { "Content-Type": "application/json", "Polar-Version": "2026-10" },
    body: JSON.stringify({ organization_id: ORGANIZATION_ID, ...body }),
    signal: AbortSignal.timeout(10_000),
  });

/** The customer typed a key. Takes one of its device slots. */
export async function activateKey(key) {
  const response = await post("activate", { key, label: "Browser extension" });
  if (!response.ok) return false;
  const { id } = await response.json();
  await chrome.storage.local.set({ license: { key, activationId: id, valid: true } });
  return true;
}

/** Call it when the browser starts and when the popup opens. */
export async function checkKey() {
  const { license } = await chrome.storage.local.get("license");
  if (!license) return false;
  try {
    const { status } = await post("validate", {
      key: license.key,
      activation_id: license.activationId,
    });
    if (status !== 200 && status !== 404) return license.valid; // Polar has a problem
    const valid = status === 200;
    await chrome.storage.local.set({ license: { ...license, valid } });
    return valid;
  } catch {
    return license.valid; // offline: keep the last answer
  }
}
```

- Without an activation limit, `activate` answers `403`. Then skip it, and leave `activation_id` out of `validate`.
- When you sell more than one product with keys, also send `benefit_id`. Otherwise a key for one product unlocks the other.
- To move to another device, call `deactivate` with the same `key`, `organization_id` and `activation_id`.
- The check runs in the browser, so a person who edits the extension can remove it. Say this to the developer before they choose it.
