# DigitalsWare plugins for Claude Code

One plugin: [`digitalsware`](plugins/digitalsware/README.md), for selling digital files on [DigitalsWare](https://digitalsware.com) and for finding and buying them.

## Install

In Claude Code:

```
/plugin install digitalsware --marketplace Tlinus/digitalsware-plugin
```

Or from a terminal:

```
claude plugin marketplace add Tlinus/digitalsware-plugin
claude plugin install digitalsware@digitalsware-plugins
```

## Connect your shop

Searching and buying need no account. To sell, sign in once from a terminal:

```
claude mcp login plugin:digitalsware:seller
```

Your browser opens, you sign in to DigitalsWare and allow the connection. In a terminal session of Claude Code, you can also use `/mcp` and choose `plugin:digitalsware:seller`.

If the sign-in ends with "Existing OAuth client information is required", another open Claude Code session has probably interrupted it. Run the command again.

To use another account, sign out on [digitalsware.com](https://digitalsware.com), then:

```
claude mcp logout plugin:digitalsware:seller
claude mcp login plugin:digitalsware:seller
```

To disconnect, run only the logout command, or use the Seller studio, page "API and AI agents".

## Sell your own Claude skills

If you write skills or prompt packs, you can sell them as ZIP files on DigitalsWare. [Sell Claude skills and prompts](https://digitalsware.com/en/sell/claude-skills-and-prompts) explains who can use a skill, how to prepare the ZIP and how to set a price.

## Work on it

```
git clone https://github.com/Tlinus/digitalsware-plugin
cd digitalsware-plugin
claude --plugin-dir ./plugins/digitalsware
claude plugin validate --strict --profile directory ./plugins/digitalsware
```

Raise `version` in `plugins/digitalsware/.claude-plugin/plugin.json` with each release, so that people who installed it get the update.

## Licence

Copyright 2026 DigitalsWare. Licensed under the [Apache License 2.0](LICENSE). The licence gives no right to the DigitalsWare name or logo.
