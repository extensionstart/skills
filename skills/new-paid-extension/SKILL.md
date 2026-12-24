---
name: new-paid-extension
description: Starts a new Chrome, Edge or Firefox extension that charges money, from the free, open-source ExtensionStart starter (WXT, React, TypeScript, sign-in, a paywall, and Stripe, Polar or Paddle). Use when someone wants to build a paid browser extension from scratch, or asks for a Chrome extension starter, boilerplate or template with payments. For payments in an extension that already exists, use chrome-extension-payments.
license: MIT
metadata:
  author: ExtensionStart
  version: "1.0.1"
---

# Start a new paid extension

[ExtensionStart](https://extensionstart.com) is a free, open-source (MIT) starter for paid browser extensions. A setup wizard turns a copy of it into the person's own project. The result has sign-in, checkout, webhooks, an access record on the server, a paywall and store texts, so the work that is left is the extension's own feature.

Use it for a new project. Don't copy it into an extension that already exists: for that, use the `chrome-extension-payments` skill.

## 1. Agree on the choices

Ask only for what the person hasn't said. Defaults are fine for the rest, and the wizard can run again later.

| Question | Flag |
| --- | --- |
| What is it called, and what does it do in one sentence? | `--name`, `--description` |
| How does it charge? | `--billing-model subscription`, `lifetime-only`, `hybrid-credits`, `credits-only` or `free` |
| Where does the paywall appear? | `--recipe freemium`, `free-trial`, `daily-limit`, `credits`, `paid-only` or `manual` |
| Which payment provider? | `--payments stripe`, `polar` or `paddle` |
| Which backend? | `--backend firebase` or `supabase` |
| When do people sign in? | `--sign-in when-needed` or `first-screen` |
| Does it add something to web pages? | `--on-page yes` or `no` |
| Does it need a side panel? | `--side-panel yes` or `no` |
| Which color? | `--palette ember`, `blue`, `violet`, `teal`, `pink` or `mono` |

To compare the providers, read the table in the `chrome-extension-payments` skill.

Stripe with Firebase is the path that has run end to end. In the starter, Polar, Paddle and Supabase are in beta: the automated tests pass, but nobody has reported a real purchase through them yet. Suggest them when the person has a reason, for example that Stripe doesn't accept sellers in their country, and say that they are in beta.

## 2. Create the project

It needs Node 22.13 or later, git and [pnpm](https://pnpm.io/installation). Run this in the folder that should contain the new project, and add the other flags from step 1:

```bash
pnpm create extstart@0.5.0 my-extension --yes --on-page no --side-panel no
```

With `--yes`, the side panel and the on-page demo stay in unless a flag says `no`. The on-page demo asks for access to every website, so keep it only when the extension works on web pages.

The command downloads the setup tool from npm, clones [the starter](https://github.com/extensionstart/starter) from GitHub, installs its packages, and runs the wizard with the flags. `--yes` accepts the defaults for everything else. It creates nothing in the cloud and needs no account. Show the person the command before you run it.

All flags: https://extensionstart.com/docs/reference/cli/

## 3. Read the project's own rules

Open `AGENTS.md` in the new folder and follow it. It says where code goes, how to lock a feature, and which checks to run. The docs are at https://extensionstart.com/docs, and one file for agents is at https://extensionstart.com/docs/llms-full.txt.

## 4. Build the feature, then connect the accounts

1. Run the checks that `AGENTS.md` names, and load the extension in the browser.
2. Build the first feature and lock its paid part the way `AGENTS.md` describes.
3. When the person is ready for real sign-in and payments, they run the two setup commands that the wizard printed at the end, first for the backend and then for the payments. These ask for their accounts and keys, so the person runs them in their own terminal. The [wizard guide](https://extensionstart.com/docs/getting-started/wizard/) walks through both.
4. Test the payments in the provider's sandbox before the store upload.

Don't ask for secret keys in the chat, and don't write them into files that go into git.
