# Sign-in

A purchase needs an owner that survives a reinstall and works on a second computer. That is an account with a verified email.

Ask for sign-in in front of a purchase or an account feature, and let people use the free part without it. Chrome's docs say [not to open a sign-in window when the extension is first launched](https://developer.chrome.com/docs/extensions/reference/api/identity). Store reviewers can also see the free part right away.

## Which API

Use `chrome.identity.launchWebAuthFlow`. It opens the sign-in page in a window, and gives the extension the final URL when the page redirects to `https://<extension-id>.chromiumapp.org/`.

| Way | Chrome | Edge | Firefox |
| --- | --- | --- | --- |
| `identity.launchWebAuthFlow` | Yes | [Yes](https://learn.microsoft.com/en-us/microsoft-edge/extensions/developer-guide/api-support) | [Yes](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/identity) |
| `identity.getAuthToken` | Yes, for Google accounts | No | No |

It needs the `identity` permission and no host permission.

## Keep the extension ID stable

The redirect address contains the extension ID. An unpacked extension gets its ID from its folder, so the ID changes on another computer and differs from the store's ID. Fix it early: upload the first ZIP to the store as a draft, copy the public key from the Package tab, and put it in the manifest as [`key`](https://developer.chrome.com/docs/extensions/reference/manifest/key).

## Sign in with Google

Create an OAuth client of type "Web application" in the Google Cloud console. Add `https://<extension-id>.chromiumapp.org/` as an authorized redirect URI, with the slash at the end, one for each extension ID. There is no client secret in the extension.

```js
// extension/google-sign-in.js: runs in the service worker.
const randomToken = () => crypto.randomUUID();

async function sha256Hex(text) {
  const hash = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(text));
  return Array.from(new Uint8Array(hash), (b) => b.toString(16).padStart(2, "0")).join("");
}

/** Opens Google's account chooser. Resolves to an ID token for your auth server. */
export async function getGoogleIdToken(clientId) {
  const state = randomToken();
  const nonce = randomToken();
  const url = new URL("https://accounts.google.com/o/oauth2/v2/auth");
  url.search = new URLSearchParams({
    client_id: clientId,
    response_type: "id_token",
    redirect_uri: chrome.identity.getRedirectURL(),
    scope: "openid email profile",
    prompt: "select_account",
    state,
    nonce: await sha256Hex(nonce),
  }).toString();

  const redirect = await chrome.identity.launchWebAuthFlow({ url: url.href, interactive: true });
  const answer = new URLSearchParams(new URL(redirect).hash.slice(1));
  if (answer.get("state") !== state) throw new Error("Sign-in answer does not match the request");
  const idToken = answer.get("id_token");
  if (!idToken) throw new Error(answer.get("error") ?? "Google sent no ID token");
  return { idToken, nonce };
}
```

`launchWebAuthFlow` rejects when the person closes the window. Treat that as "changed their mind", not as an error.

Then exchange the ID token for a session:

- **Firebase:** `signInWithCredential(auth, GoogleAuthProvider.credential(idToken))`. Import from [`firebase/auth/web-extension`](https://firebase.google.com/docs/auth/web/chrome-extension). Firebase's redirect sign-in doesn't work in an extension, and its popup sign-in needs an offscreen document.
- **Supabase:** `signInWithIdToken({ provider: "google", token: idToken, nonce })`. Add the OAuth client ID to [the Google provider's settings](https://supabase.com/docs/guides/auth/social-sign-in/auth-google). Supabase compares the nonce with its hash in the token.
- **Your own server:** send `idToken` and `nonce` to it. [Validate the token](https://developers.google.com/identity/openid-connect/openid-connect), and check that its `nonce` equals the SHA-256 of the one you got.

This flow returns only an ID token, which is all that sign-in needs. If the extension also calls Google APIs for the user, Google recommends [the authorization code flow](https://developers.google.com/identity/protocols/oauth2/javascript-implicit-flow), with the exchange on your server.

## Email sign-in

A password form works inside the extension. A sign-in link in an email opens in a tab, and the popup closes when the person goes to their inbox. So finish that sign-in on a web page of yours, or send a code that the person types into the extension. Save the "code sent" state, so the popup shows the right screen when it opens again.

Connect a purchase to an account only when its email is verified. Firebase puts `email_verified` in the token. On Supabase, keep "Confirm email" on and connect [your own email service](https://supabase.com/docs/guides/auth/auth-smtp), because the built-in one writes only to your project's team.

## Use the session

- The service worker keeps the session and makes the calls to the server. Other parts of the extension ask it by message.
- Send the token in the `Authorization` header. The server verifies it on every request and takes the account ID from it, never from the request body.
- "Restore purchase" is the same as "Sign in". Put that link on the paywall for people who already paid.
- On sign-out, delete the cached access answer too.

## Firefox

- The redirect address comes from the add-on ID, so [set the ID in the manifest](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/identity) under `browser_specific_settings`.
- For Google, use the loopback form of the address that the same page describes: `http://127.0.0.1/mozoauth2/<subdomain>`.
