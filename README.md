# Payments for browser extensions

Two skills that help a coding agent add payments to a Chrome, Edge or Firefox extension.

| Skill | What it does |
| --- | --- |
| [`chrome-extension-payments`](skills/chrome-extension-payments/SKILL.md) | Adds Stripe, Polar or Paddle payments, sign-in and a paywall to any extension, or reviews the payment code you already have |
| [`new-paid-extension`](skills/new-paid-extension/SKILL.md) | Starts a new paid extension from [ExtensionStart](https://extensionstart.com), a free, open-source (MIT) starter |

The first skill works with your own code and your own server. WXT, Plasmo, CRXJS and plain Manifest V3 are all fine.

## What it covers

- Subscriptions, lifetime purchases, credits, free trials and usage limits
- A server that decides who has paid, so a changed extension can't unlock paid work
- Webhooks that stay correct when events come twice, late or in the wrong order
- Google sign-in with `chrome.identity`, in Chrome, Edge and Firefox
- License keys without a server, and what you give up with them
- Moving off Lemon Squeezy, which stops processing payments on [March 31, 2027](https://www.lemonsqueezy.com/blog/saying-goodbye-to-lemon-squeezy)
- What the Chrome Web Store, Edge Add-ons and Firefox Add-ons ask of paid extensions

Each provider rule and store rule links to the official page it comes from. The code samples were run against test cases such as a forged signature, a repeated event, an old event that arrives late, and a refund.

## Install

**Claude Code**

```text
/plugin marketplace add extensionstart/skills
/plugin install extensionstart@extensionstart
```

**Codex**

```bash
codex plugin marketplace add extensionstart/skills
codex plugin add extensionstart@extensionstart
```

**GitHub Copilot CLI**

```bash
copilot plugin marketplace add extensionstart/skills
copilot plugin install extensionstart@extensionstart
```

**Copilot in an editor, Cursor, Gemini CLI and other agents**, with the [GitHub CLI](https://cli.github.com/manual/gh_skill_install):

```bash
gh skill install extensionstart/skills
```

Or copy the folders in `skills/` to the place where your agent reads skills.

## Try it

- "Add a monthly subscription to my Chrome extension with Stripe."
- "Review the payment code in this extension."
- "My extension uses Lemon Squeezy license keys. Plan the move."
- "Start a new paid extension that summarizes web pages."

## What it runs and sends

The plugin is text. It has no scripts, hooks or servers, and it sends nothing anywhere.

The `new-paid-extension` skill asks your agent to run one command on your computer, `pnpm create extstart@0.5.0`. It downloads the setup tool from npm and the starter from GitHub, and installs the starter's packages. Your agent should show you the command first.

The skills tell the agent never to ask for a secret key in the chat. You put keys into your server's secret store yourself.

## Corrections

Providers and stores change their rules. If something here is out of date, please [open an issue](https://github.com/extensionstart/skills/issues) with a link to the official page.

## License

[MIT](LICENSE)
