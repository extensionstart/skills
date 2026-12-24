# Moving off Lemon Squeezy

Lemon Squeezy is closing. [New sign-ups are closed](https://www.lemonsqueezy.com/blog/saying-goodbye-to-lemon-squeezy), and it stops processing payments on March 31, 2027. That date [won't be moved](https://docs.lemonsqueezy.com/migration/faq), and it advises stores to start no later than mid-January 2027.

After March 31, 2027, [license keys, files and links hosted there become inaccessible](https://docs.lemonsqueezy.com/migration/digital-fulfillment). An extension that checks keys only with Lemon Squeezy will then lock out paying customers, unless a new version is already installed.

## Find what the extension uses

Search the code of the extension, the server and the website for:

- `api.lemonsqueezy.com/v1/licenses/` (activate, validate, deactivate)
- checkout and buy links on `lemonsqueezy.com`
- a webhook handler for `subscription_*`, `order_*` and `license_key_*` events
- emails, help pages and paywall texts that send customers to Lemon Squeezy

## Choose where to go

| Destination | License keys | Good to know |
| --- | --- | --- |
| [Stripe Managed Payments](https://docs.lemonsqueezy.com/migration/faq) | Not delivered. You [build that part yourself](https://docs.lemonsqueezy.com/migration/digital-fulfillment) or add another service | Lemon Squeezy's guided route. No PayPal. Check that the business is in a [supported country](https://docs.stripe.com/payments/managed-payments/eligibility) |
| [Polar](https://polar.sh/docs/migrate-lemon-squeezy) | Customers keep their key, its expiry date and their activated devices | Imports products, customers and subscriptions. No PayPal |
| [Paddle](https://www.paddle.com/compare/lemon-squeezy) | Doesn't issue keys. You build that part yourself or add another service | Needs an approved website page: see [paddle.md](paddle.md) |

This is also a good moment to replace keys with accounts. Sign-in works on every computer without typing a key, and the server can protect paid work.

## Do it in this order

1. **Export now:** customers, orders, subscriptions, license keys and activations. Keep the original key values, limits and activation IDs, so existing keys can go on working.
2. **Ship an extension update that knows both systems.** It asks the new system first, and Lemon Squeezy only when the new system doesn't know the key. A key that the new system refuses stays refused.
3. **Wait until people have the update.** Every upload goes through store review, and Chrome [installs an update only when the extension is idle](https://developer.chrome.com/docs/extensions/develop/concepts/extensions-update-lifecycle). The dashboard shows how many users have each version.
4. **Send new sales to the new provider.**
5. **Move the subscriptions.** Before that, make sure the old webhook handler doesn't remove access: when a subscription moves, Lemon Squeezy reports it as [cancelled or expired](https://polar.sh/docs/migrate-lemon-squeezy). Turn off its cancellation emails too.
6. **Write to customers who pay with PayPal.** For Managed Payments they [have to buy the subscription again](https://docs.lemonsqueezy.com/migration/faq). On Polar they enter new payment details.
7. **Remove the old check** when every key and subscription has moved.

## Checking keys during the move

For Polar, the [move guide](https://polar.sh/docs/migrate-lemon-squeezy) gives these answers of `validate` and what they mean:

| Polar answers | The extension |
| --- | --- |
| `200` | The key is valid |
| `404` with `License key is no longer active.` or `License key has expired.` | Not valid. Don't ask Lemon Squeezy |
| `404` with `Not found` | Not moved yet. Ask Lemon Squeezy |
| Anything else, or no answer | Polar has a problem. Keep the last answer |

The `instance_id` that the extension saved from Lemon Squeezy works as Polar's `activation_id`. The rest of the code is in [polar.md](polar.md).

The person does the steps in the dashboards: the export, the move of saved cards, and the switch of subscriptions, which can't be undone. Never ask for their API keys in the chat.
