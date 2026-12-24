# Stripe

Read [access-record.md](access-record.md) first. It explains the record and the two `store` functions this code calls.

## Set up a sandbox

1. Create one product with one price per plan. Prices can't be edited later: a new amount [needs a new price](https://docs.stripe.com/products-prices/manage-prices).
2. Give each price a [lookup key](https://docs.stripe.com/products-prices/manage-prices) (`pro_monthly`, `pro_yearly`, `pro_lifetime`). To change an amount, create a new price with the same lookup key and `transfer_lookup_key: true`. The code stays the same.
3. Give each price the metadata key `plan` with the plan name the extension sends: `monthly`, `yearly` or `lifetime`.
4. Add a webhook endpoint for these events:
   - `checkout.session.completed` and `checkout.session.async_payment_succeeded`
   - `customer.subscription.created`, `.updated`, `.deleted`, `.paused` and `.resumed`
   - `charge.refunded`
5. Create the secret key with [only the permissions this code needs](https://docs.stripe.com/keys/restricted-api-keys): write for Customers, Checkout Sessions and the customer portal, and read for Subscriptions, PaymentIntents, Charges and Prices. Such a key starts with `rk_`. Save it and the webhook secret in the server's secret store.

Use API version `2025-03-31.basil` or later: the period end [moved to the subscription's items](https://docs.stripe.com/changelog/basil/2025-03-31/deprecate-subscription-current-period-start-and-end) there.

## Server code

`stripe` is the Stripe SDK client, and the caller passes in the secrets. Create it with `new Stripe(key, { timeout: 10_000 })`: the account's row stays locked until Stripe answers, and the SDK would wait 80 seconds. In TypeScript, cast `latest_charge` to `Stripe.Charge`: it is an object here because the list call expands it.

```js
// server/billing.js: the only code that writes access records.
const PAID = new Set(["trialing", "active", "past_due"]);

export const isPaid = (access) =>
  Boolean(access.lifetime) || PAID.has(access.subscription?.status);

/** GET /access: what the extension may see. */
export const toClient = (access) => ({
  paid: isPaid(access),
  plan: access.lifetime ? "lifetime" : (access.subscription?.plan ?? null),
  status: access.subscription?.status ?? null,
  periodEnd: access.subscription?.periodEnd ?? null,
  endsAt: access.subscription?.endsAt ?? null,
});

/** What this customer has in Stripe right now. */
async function readFromStripe(stripe, access) {
  const customer = access.customerId;
  const { data: subscriptions } = await stripe.subscriptions.list({
    customer,
    status: "all",
    limit: 100,
  });
  const { data: payments } = await stripe.paymentIntents.list({
    customer,
    limit: 100,
    expand: ["data.latest_charge"],
  });

  const current = subscriptions.find((s) => PAID.has(s.status)) ?? subscriptions[0];
  const item = current?.items.data[0];
  const lifetime = payments.find(
    (p) =>
      p.metadata.plan === "lifetime" &&
      p.status === "succeeded" &&
      !p.latest_charge.refunded,
  );
  return {
    subscription: item
      ? {
          status: current.status,
          plan: item.price.metadata.plan ?? null,
          periodEnd: item.current_period_end,
          endsAt: current.cancel_at ?? (current.cancel_at_period_end ? item.current_period_end : null),
        }
      : null,
    lifetime: lifetime?.id ?? null,
    trialUsed: access.trialUsed || subscriptions.some((s) => s.trial_end !== null),
  };
}

/** Copies Stripe's current state into the account's record. Safe to run any number of times. */
export function syncAccess({ stripe, store, accountId }) {
  return store.update(accountId, async (access) =>
    access.customerId ? { ...access, ...(await readFromStripe(stripe, access)) } : access,
  );
}

/** POST /webhook. `rawBody` is the request body exactly as it arrived. */
export async function handleWebhook({ stripe, store, rawBody, signature, secret }) {
  let event;
  try {
    event = await stripe.webhooks.constructEventAsync(rawBody, signature, secret);
  } catch {
    return 400;
  }
  // The event only says whose state changed. It is never the state itself.
  const customerId = event.data.object.customer;
  const accountId = customerId && (await store.accountForCustomer(customerId));
  if (accountId) await syncAccess({ stripe, store, accountId });
  return 200;
}

const PLANS = new Map([
  ["monthly", { lookupKey: "pro_monthly", trialDays: 7 }],
  ["yearly", { lookupKey: "pro_yearly", trialDays: 7 }],
  ["lifetime", { lookupKey: "pro_lifetime", oneTime: true }],
]);

/** POST /checkout. `account` comes from the verified sign-in token, `plan` from the extension. */
export async function createCheckout({ stripe, store, account, plan, siteUrl }) {
  const choice = PLANS.get(plan);
  if (!choice) return { status: 400, error: "unknown plan" };

  // Save the customer before checkout starts, so every later event finds its account.
  await store.update(account.id, async (access) => {
    if (access.customerId) return access;
    const customer = await stripe.customers.create({
      email: account.email,
      metadata: { accountId: account.id },
    });
    return { ...access, customerId: customer.id };
  });

  const access = await syncAccess({ stripe, store, accountId: account.id });
  if (choice.oneTime ? access.lifetime : isPaid(access)) {
    return { status: 409, error: "already paid" };
  }

  const { data: prices } = await stripe.prices.list({
    lookup_keys: [choice.lookupKey],
    active: true,
  });
  if (!prices[0]) return { status: 409, error: "plan not on sale" };

  const session = await stripe.checkout.sessions.create({
    mode: choice.oneTime ? "payment" : "subscription",
    customer: access.customerId,
    line_items: [{ price: prices[0].id, quantity: 1 }],
    success_url: `${siteUrl}/thanks`,
    ...(choice.oneTime && { payment_intent_data: { metadata: { plan } } }),
    ...(!choice.oneTime &&
      !access.trialUsed && { subscription_data: { trial_period_days: choice.trialDays } }),
  });
  return { status: 200, url: session.url };
}
```

What this gives you:

- **The raw body.** Stripe signs the exact bytes, so give `handleWebhook` the body [before any JSON parser touches it](https://docs.stripe.com/webhooks): `express.raw({ type: "application/json" })` in Express, `await request.text()` in handlers that get a web `Request`, `request.rawBody` in [Cloud Functions](https://docs.cloud.google.com/run/docs/write-functions). A Supabase Edge Function also needs [`verify_jwt = false`](https://supabase.com/docs/guides/functions/examples/stripe-webhooks), because Stripe doesn't send a Supabase token.
- **Any order works.** Stripe [doesn't promise the order of events](https://docs.stripe.com/webhooks) and can send one twice. Each run saves the customer's current state, so neither matters.
- **One customer per account.** The customer is created and saved before checkout, so every later event finds its account.
- **The trial is given once**, and a customer who already pays can't buy the same thing again. Two open checkout tabs can still end in two subscriptions. Stripe has a [setting that limits customers to one subscription](https://docs.stripe.com/payments/checkout/limit-subscriptions): turn it on too.

Also call `syncAccess` when the success page loads. Stripe [recommends this next to the webhook](https://docs.stripe.com/checkout/fulfillment), because webhooks can be delayed. Add `?session_id={CHECKOUT_SESSION_ID}` to `success_url`, and [Stripe fills in the session ID](https://docs.stripe.com/payments/checkout/custom-success-page). The page sends it to your server, which reads the session from Stripe and finds the account by its customer. Host the page on your website: Supabase [turns HTML from its functions into plain text](https://supabase.com/docs/guides/functions/limits).

## Decisions to make

- **What counts as Pro.** Any paid subscription of this customer does. If one account system sells several products, compare the plan too.
- **Failed renewals.** `past_due` keeps access here while Stripe retries the card. Access ends when the status becomes `canceled` or `unpaid`. Stripe describes each status in [subscription webhooks](https://docs.stripe.com/billing/subscriptions/webhooks).
- **Trial without a card.** Add `payment_method_collection: "if_required"` to the session, and `trial_settings: { end_behavior: { missing_payment_method: "cancel" } }` inside `subscription_data`. See [free trials](https://docs.stripe.com/payments/checkout/free-trials).
- **From a subscription to lifetime.** The code lets a subscriber buy lifetime. When that payment succeeds, cancel the subscription, or the customer pays twice.
- **Refunds.** A full refund of the lifetime purchase removes it. A partial refund keeps it, because `refunded` on a charge is [true only for a full refund](https://docs.stripe.com/api/charges/object). To end a subscription, [cancel it and choose the refund there](https://docs.stripe.com/billing/subscriptions/cancel).
- **Sales tax.** Stripe can be the merchant of record through [Managed Payments](https://docs.stripe.com/payments/managed-payments/update-checkout). Check [which products and countries it covers](https://docs.stripe.com/payments/managed-payments/eligibility) first. With Stripe Tax instead, set `automatic_tax: { enabled: true }` and also `customer_update: { address: "auto" }`. The customer already exists here, and Stripe otherwise [uses the saved address, not the one typed at checkout](https://docs.stripe.com/tax/checkout/page).
- **Showing prices.** `unit_amount` counts the currency's smallest unit, and [some currencies have no decimals](https://docs.stripe.com/currencies#zero-decimal): `1000` is $10.00 but ¥1000. Use Stripe's list for this. `Intl.NumberFormat` disagrees with it for a few currencies.

## Manage and cancel

Give customers a "Manage subscription" button. The server creates a [customer portal](https://docs.stripe.com/customer-management) session with `stripe.billingPortal.sessions.create({ customer, return_url })`, using the customer ID from the record and never one from the request. The extension opens the returned `url` in a tab. Create a new session for every click, because [the link expires after minutes](https://docs.stripe.com/customer-management/integrate-customer-portal).

A cancellation in the portal keeps the status `active` and [sets `cancel_at`, or `cancel_at_period_end` in classic billing mode](https://docs.stripe.com/customer-management/integrate-customer-portal). The code above reads both into `endsAt`.
