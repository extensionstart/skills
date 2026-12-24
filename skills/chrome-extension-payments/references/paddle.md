# Paddle

Paddle is the merchant of record: it sells to the customer and handles the sales tax. Read [access-record.md](access-record.md) first.

## Before the first checkout

Paddle opens checkout on the developer's own website, so an extension alone isn't enough.

1. Build a page for checkout, for example `https://example.com/pay`, that loads Paddle.js from [Paddle's own address](https://developer.paddle.com/paddle-js/about/include-paddlejs):

   ```html
   <script src="https://cdn.paddle.com/paddle/v2/paddle.js"></script>
   <script>
     Paddle.Initialize({
       token: "your-client-side-token",
       checkout: {
         settings: { allowLogout: false, successUrl: "https://example.com/thanks" },
       },
     });
   </script>
   ```

   While testing, call [`Paddle.Environment.set("sandbox")`](https://developer.paddle.com/paddle-js/methods/paddle-environment-set) before `Initialize`. The client-side token is [safe to publish](https://developer.paddle.com/paddle-js/about/client-side-tokens). The API key is not.
2. Set this page as the [default payment link](https://developer.paddle.com/build/transactions/default-payment-link). Without it, checkout fails. A live account needs the website approved first. The sandbox [needs no approval, but it doesn't take a localhost address](https://developer.paddle.com/build/go-live-checklist).
3. Publish the terms of service, the privacy policy and the refund policy: Paddle asks for them [before live payments](https://developer.paddle.com/build/go-live-checklist).

## Set up the sandbox

The [sandbox](https://developer.paddle.com/sdks/sandbox) is a separate account.

1. Create two products, one for the subscription and one for lifetime. Add a monthly and a yearly price to the first. Put `{ "plan": "monthly" }` or `{ "plan": "yearly" }` in each price's custom data. Limit every price to a quantity of 1: [by default](https://developer.paddle.com/api-reference/prices/create-price) a buyer can take up to 100 and pays for each.
2. Add a webhook destination for `subscription.created`, `subscription.updated`, `transaction.completed`, `adjustment.created` and `adjustment.updated`.
3. Save the API key and the webhook secret in the server's secret store.

## Checkout

The server does this:

1. It creates the Paddle customer with the account's verified email, and saves the ID in the access record. If Paddle answers [`customer_already_exists`](https://developer.paddle.com/errors/customers/customer_already_exists), it [looks the customer up by email](https://developer.paddle.com/api-reference/customers/list-customers) and saves that ID.
2. It maps the plan name to a price ID, and [creates a transaction](https://developer.paddle.com/build/transactions/create-transaction) with `customer_id` and `items`.
3. It returns `checkout.url` from the answer. This is the default payment link with the transaction ID added.

The extension opens that URL in a tab, and Paddle.js opens the checkout by itself. `allowLogout: false` on the page [stops the customer from switching to another email](https://developer.paddle.com/build/transactions/pass-transaction-checkout), so the purchase stays on the saved customer.

**Don't trust what the browser can set.** The client-side token is public, so anyone can open a checkout with other prices and other custom data. Decide access by the product that was bought, as the code below does, and never by custom data on a transaction.

## Webhook

Verify the `Paddle-Signature` header with [Paddle's SDK](https://developer.paddle.com/webhooks/about/signature-verification) and the raw body. Paddle wants a `200` [within 5 seconds](https://developer.paddle.com/webhooks/about/respond-to-webhooks). If your handler can take longer, save the event, answer, and do the work after that.

Find the account by `data.customer_id`, read the current state, and save it inside `store.update`:

```js
// server/paddle.js: what this customer has in Paddle right now.
const SUBSCRIPTION_PRODUCT = "your-subscription-product-id";
const LIFETIME_PRODUCT = "your-lifetime-product-id";
const PAID = new Set(["trialing", "active", "past_due"]);

const isFor = (productId) => (purchase) =>
  purchase.items.some((item) => item.price.product_id === productId);

// The money went back: a full refund, or a chargeback. Paddle refunds some chargebacks on their early warning.
const isMoneyBack = (a) =>
  a.status === "approved" &&
  (["chargeback", "chargeback_warning"].includes(a.action) || (a.action === "refund" && a.type === "full"));

export async function readFromPaddle(customerId, { token, api = "https://api.paddle.com" }) {
  const list = async (path) => {
    const found = [];
    let url = `${api}${path}`;
    while (url) {
      const response = await fetch(url, {
        headers: { Authorization: `Bearer ${token}`, "Paddle-Version": "1" },
        signal: AbortSignal.timeout(10_000),
      });
      if (!response.ok) throw new Error(`Paddle answered ${response.status}`);
      const { data, meta } = await response.json();
      found.push(...data);
      url = meta.pagination.has_more ? meta.pagination.next : null;
    }
    return found;
  };

  const subscriptions = (await list(`/subscriptions?customer_id=${customerId}`)).filter(
    isFor(SUBSCRIPTION_PRODUCT),
  );
  const purchases = await list(
    `/transactions?customer_id=${customerId}&subscription_id=null&status=completed&include=adjustments`,
  );
  const current = subscriptions.find((s) => PAID.has(s.status)) ?? subscriptions[0];
  const lifetime = purchases
    .filter(isFor(LIFETIME_PRODUCT))
    .find((t) => !t.adjustments?.some(isMoneyBack));
  return {
    subscription: current
      ? {
          status: current.status,
          plan: current.items[0].price.custom_data?.plan ?? null,
          periodEnd: current.current_billing_period?.ends_at ?? null,
          endsAt: current.scheduled_change?.action === "cancel" ? current.scheduled_change.effective_at : null,
        }
      : null,
    lifetime: lifetime?.id ?? null,
    trialUsed: subscriptions.some((s) => s.items.some((item) => item.trial_dates)),
  };
}
```

For the sandbox, pass `api: "https://sandbox-api.paddle.com"`. Filter by product, as the code does: Paddle has one customer per email in the whole account, so the same person may also have bought another product from you.

## Decisions to make

- **Failed renewals.** Paddle recommends [full access while `past_due`](https://developer.paddle.com/build/subscriptions/provision-access-webhooks), with a message that links to the customer portal.
- **Trials.** A trial [belongs to a price](https://developer.paddle.com/build/trials/create-trial). For accounts that have already had one, use a second price without a trial. A trial that starts at checkout takes a card: [trials without one](https://developer.paddle.com/build/subscriptions/cardless-trials) can only be created through the API.
- **Refunds.** Most live refunds [wait for Paddle's approval](https://developer.paddle.com/build/transactions/create-transaction-adjustments). Remove a lifetime purchase when the refund is `approved`, not when it is requested.
- **From a subscription to lifetime.** When the lifetime payment succeeds, cancel the subscription, or the customer pays twice.

## Manage and cancel

The server creates a [customer portal session](https://developer.paddle.com/api-reference/customer-portals/create-customer-portal-session) for the saved customer, and the extension opens its URL in a tab. The link signs in whoever opens it as that customer, with their invoices. So save the customer ID your server got for the account's verified email, never the one on a purchase: Paddle sells to whatever email the buyer types. The links are temporary, so create a new session for every click. Don't store them or put them in an iframe.
