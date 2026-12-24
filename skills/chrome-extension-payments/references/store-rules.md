# Store rules for paid extensions

Checked in December 2026. Open the linked page before you rely on a rule, because stores change them.

## Chrome Web Store: selling

From [Accepting payment from users](https://developer.chrome.com/docs/webstore/program-policies/accepting-payment):

- Describe what you sell honestly, and post your terms of sale where people see them, with the refund policy.
- If basic functionality needs payment, say so in the store description.
- Make clear that you are the seller, not Google.
- Collect, store and send card data securely. With the provider's hosted checkout, card data never reaches your code.

In practice:

- Name the paid features and the free ones in the description. "Free, with a Pro plan for unlimited exports" is clear. "Free" alone is not, when the main feature needs Pro.
- Show the price, the billing period and the trial terms on the paywall, before the checkout opens.
- Link the terms, the refund policy and the privacy policy from your site and from the paywall.
- Declare yourself as a [trader or non-trader](https://developer.chrome.com/docs/webstore/program-policies/trader-disclosure). The store verifies a trader's name and contact details and shows them to users.

## Chrome Web Store: code

- No scripts from outside the package, no `eval` of downloaded text, and no downloaded commands ([Manifest V3 requirements](https://developer.chrome.com/docs/webstore/program-policies/mv3-requirements)). That rules out Stripe.js and Paddle.js in extension pages. Asking your server for the account's data or for remote settings is allowed.
- No obfuscated code. Minified code is fine ([code readability](https://developer.chrome.com/docs/webstore/program-policies/code-readability)).
- Ask only for permissions that the current features need ([use of permissions](https://developer.chrome.com/docs/webstore/program-policies/permissions)). Payments need `storage` and `identity`. Opening a tab needs [no permission](https://developer.chrome.com/docs/extensions/reference/api/tabs), and your own server needs no host permission when it answers with CORS headers.
- When you add payments to an extension that people already use, avoid new permissions that show a warning. An update with one [turns the extension off until the user accepts it](https://developer.chrome.com/docs/extensions/develop/concepts/permission-warnings). In the [permissions list](https://developer.chrome.com/docs/extensions/reference/permissions-list), `storage` and `identity` have no warning, and `identity.email` has one.

## Chrome Web Store: listing

From the [listing requirements](https://developer.chrome.com/docs/webstore/program-policies/listing-requirements):

- A missing description, icon or screenshot leads to rejection.
- The listing must match what the extension does. Update the screenshots when a feature moves behind the paywall.
- Repeating a keyword unnaturally more than five times counts as spam, and so do lists of sites or brands.
- No unnamed testimonials.

## Chrome Web Store: privacy tab

An extension with accounts collects data, so these answers change when you add payments:

- **Personally identifiable information:** yes, the email address counts.
- **Authentication information:** yes, if the extension handles sign-in tokens or passwords.
- **Financial and payment information:** the categories are listed in the [user data FAQ](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq). When the card details are entered on the provider's page, the extension doesn't handle them. Say in the privacy policy that the provider processes the payment, and what your server stores about it.
- **A privacy policy** is [required when you handle user data](https://developer.chrome.com/docs/webstore/program-policies/privacy). It must match these answers. Name the payment provider and the sign-in provider in it.
- **Limited Use:** state on your website that you follow the [Limited Use](https://developer.chrome.com/docs/webstore/program-policies/limited-use) requirements.

**From January 2027, after a transition,** the store [asks more](https://developer.chrome.com/blog/cws-updates-dec-2026):

- Every new item and every update needs a valid privacy policy link, even when the extension collects nothing.
- The privacy section gets a checkbox "I do not collect any user data" and a category "Other user data". You must choose the checkbox or at least one category.
- The transition takes four weeks after the change goes live. Google says it will email the exact dates in January to developers whose updates would be blocked.

## Chrome Web Store: review

Give the reviewer a way in. The [test instructions](https://developer.chrome.com/docs/webstore/cws-dashboard-test-instructions) in the dashboard are the place for the sign-in details of an account that already has Pro. Say which feature is paid and how to reach it. Make that account only for reviews, and give it access on the server without a payment.

## Microsoft Edge Add-ons

From the [developer policies](https://learn.microsoft.com/en-us/legal/microsoft-edge/extensions/developer-policies):

- Describe honestly what you sell, and post the terms of sale.
- The listing must say which kinds of purchases the extension offers and their price range.
- Say clearly what a trial includes and when it ends, and make sure people know when they are starting a purchase.
- If the extension needs a login, put a test account in the notes for certification.

## Firefox Add-ons

From the [add-on policies](https://extensionworkshop.com/documentation/publish/add-on-policies/):

- The listing must say when a feature needs payment.
- Submit the source code when the package is minified or bundled. Obfuscated code and remote code aren't allowed.

Also:

- New extensions must state in the manifest [which data they send](https://extensionworkshop.com/documentation/develop/firefox-builtin-data-consent/). An account email is personal data.
- Mozilla [suggests keeping some features free](https://extensionworkshop.com/documentation/publish/make-money-from-browser-extensions/).
