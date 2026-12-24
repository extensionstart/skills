# Testing payments

Do all of this in the provider's sandbox. Sandbox keys, webhook secrets and customers are separate from the live ones.

## Receive webhooks on your computer

| Provider | Command or tool |
| --- | --- |
| Stripe | `stripe listen --all-snapshot --forward-to localhost:3000/webhook` ([CLI](https://docs.stripe.com/cli)). An older CLI without that flag takes `--events` and a list |
| Polar | `polar webhook listen http://localhost:3000/webhook` ([guide](https://polar.sh/docs/integrate/cli/webhooks)) |
| Paddle | The [webhook simulator](https://developer.paddle.com/webhooks/simulator/test-webhooks), with a public address for your computer |

While forwarding, use the webhook secret that the command prints, not the one from the dashboard.

## Test cards

| Case | Stripe | Paddle |
| --- | --- | --- |
| Works | `4242 4242 4242 4242` | `4242 4242 4242 4242` |
| Declined | `4000 0000 0000 9995` | `4000 0000 0000 0002` |
| Bank asks for confirmation | `4000 0027 6000 3184` | `4000 0038 0000 0446` |
| Works once, then the renewal fails | Use a [simulation](https://docs.stripe.com/billing/testing) | `4000 0027 6000 3184` |

Any future date and any security code work. Sources: [Stripe](https://docs.stripe.com/testing), [Paddle](https://developer.paddle.com/sdks/sandbox). Polar's sandbox takes [`4242 4242 4242 4242`](https://polar.sh/docs/integrate/sandbox).

## What to try

| Do this | Expect |
| --- | --- |
| Buy each plan | Pro unlocks within seconds, without a restart |
| Close the success page before it loads | Pro still unlocks |
| Click "Upgrade" twice quickly | One customer, one subscription |
| Send the same webhook again | Nothing changes |
| Send an old webhook after a newer one | The record keeps the current state |
| Change one character in the webhook body | `400` or `403`, and nothing is saved |
| Cancel at the end of the period | The screen says when Pro ends, and Pro stays until that day |
| Let a renewal fail | What you decided for `past_due`, with a message to update the card |
| Refund a lifetime purchase in full | Pro ends |
| Buy lifetime, then let the old subscription end | Pro stays |
| Take a trial, let it end, start checkout again | No second trial |
| Remove the extension, install it, sign in | Pro is back |
| Sign in on a second browser | Pro is there too |
| Go offline and open the popup | The last known plan, no paywall for a paying customer |
| Stop the service worker while the payment is open | Pro still unlocks |
| Write `paid: true` into the extension's storage | The screen changes, the server still refuses paid work |
| Write `paid: true` into the database with the key that ships in the extension | The database refuses |

To send an event again: `stripe events resend <event-id>`, "Redeliver" in [Polar's delivery log](https://polar.sh/docs/integrate/webhooks/delivery), or a simulation in Paddle. To move a Stripe subscription through time, use [simulations](https://docs.stripe.com/billing/testing). Chrome shows how to [stop the service worker in a test](https://developer.chrome.com/docs/extensions/how-to/test/test-serviceworker-termination-with-puppeteer).

Write automated tests for the server part: signature, duplicate event, old event, refund, and lifetime next to an ended subscription. These are the cases that break without anyone noticing.

## Before going live

- Build the store ZIP, unpack it, and search it for the secret key, the webhook secret, `localhost` and the sandbox address. None of them may be there.
- Create the products, the webhook endpoint and the keys again in the live account. Sandbox IDs don't work there.
- Check that the live webhook endpoint answers a request without a signature with an error.
- Then follow the provider's own rule for the last test:
  - **Stripe** [doesn't allow live tests with real card details](https://docs.stripe.com/testing). Check the live setup without paying, and watch the first real purchase from event to unlocked feature.
  - **Paddle** suggests [a live checkout with a 100% discount](https://developer.paddle.com/build/go-live-checklist).
- After the launch, look at failed webhook deliveries in the provider's dashboard every week. A webhook that fails means a customer who paid and has no Pro.
