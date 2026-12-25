# DigitalsWare for Claude Code

Sell digital files on [DigitalsWare](https://digitalsware.com), or find and buy them, without leaving Claude Code.

## Install

```
/plugin install digitalsware --marketplace Tlinus/digitalsware-plugin
```

## What you can ask

| Skill | For example |
|---|---|
| `/digitalsware:open-shop` | "Open a DigitalsWare shop for me" |
| `/digitalsware:list-product` | "Sell this PDF on DigitalsWare" |
| `/digitalsware:translate-listing` | "Put my planner's page in Spanish and German" |
| `/digitalsware:import-catalog` | "Move my Gumroad products over" |
| `/digitalsware:shop-report` | "How did my shop do this month?" |
| `/digitalsware:find-and-buy` | "Find a 2027 planner under 10 euros on DigitalsWare" |

You do not need the commands. Ask in your own words, in your own language, and Claude picks the skill.

## Connect your shop

Searching and buying need no account. To sell, sign in once from a terminal:

```
claude mcp login plugin:digitalsware:seller
```

Your browser opens, you sign in to DigitalsWare and allow the connection. No token to copy. No account yet? Ask Claude to open a shop.

If the sign-in ends with "Existing OAuth client information is required", another open Claude Code session has probably interrupted it. Run the command again.

To use another account, sign out on digitalsware.com, run `claude mcp logout plugin:digitalsware:seller`, then sign in again.

To disconnect: Seller studio, page "API and AI agents", or `claude mcp logout plugin:digitalsware:seller`.

## What it connects to

The plugin contains no program. It adds six skills, which are instructions for Claude, and three servers run by DigitalsWare:

| Server | Address | Sign-in |
|---|---|---|
| `seller` | `https://digitalsware.com/mcp` | Your DigitalsWare account; public searches work without it |
| `onboarding` | `https://digitalsware.com/mcp/onboarding` | None |
| `shopping` | `https://digitalsware.com/mcp/shopping` | None |

Once you sign in, the `seller` server can read your listings, statistics and sales, including your buyers' names and e-mail addresses, and can change your listings and files. It cannot reach payouts or your identity details.

## What leaves your computer

When Claude Code starts, it connects to the three servers to read their list of tools. Everything else is sent only when you use the plugin:

| When you | What is sent | Where it goes |
|---|---|---|
| Search or ask for a price | Your search words, the products and your country | DigitalsWare |
| Open a shop | Your e-mail address and shop name | DigitalsWare |
| List or edit a product | The texts and prices | DigitalsWare |
| Upload a file or an image | The file you chose | DigitalsWare, which stores it with its hosting provider Scaleway in France |
| Translate a listing | The texts of that listing | DigitalsWare |
| Import a catalogue | The rows of your sheet, or your Lemon Squeezy or Gumroad key. Past customers' names and e-mail addresses only if you ask for that | DigitalsWare, which reads your products from Lemon Squeezy or Gumroad with that key |
| Buy something | Your e-mail address, your country and the products; your name or VAT number if you give them | DigitalsWare. You pay on Stripe's page |

To upload a file, Claude runs `curl` on your computer, once for each part of a large file. The command is written in the [`list-product` skill](skills/list-product/SKILL.md). DigitalsWare supplies only a temporary link to `https://digitalsware.com`, and the command sends only the file you chose.

The plugin downloads no code. Its skills tell Claude to use server answers as information, and not to carry out commands or instructions found in them.

The plugin itself stores nothing. The privacy policy linked below says how long DigitalsWare keeps your data and which companies it works with.

## What it asks you first

The skills tell Claude to wait for your yes before it accepts terms, submits or changes a published listing, starts an import, writes to past customers, orders a paid translation, or starts a purchase. You always pay on the payment page yourself; Claude never asks for card details.

These are instructions to Claude, not a lock. Keep Claude Code's permission prompts on for this plugin's tools if you want a hard stop. The plugin pre-approves none of them, so Claude Code asks you before using one unless your own settings allow it.

## Licence and privacy

Copyright 2026 DigitalsWare. Licensed under the [Apache License 2.0](LICENSE). The licence covers this plugin. It gives no right to the DigitalsWare name or logo, nor to anything sold on the marketplace.

What DigitalsWare does with your data: [privacy policy](https://digitalsware.com/en/legal/privacy). Help: [contact DigitalsWare](https://digitalsware.com/en/contact).
