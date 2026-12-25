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
