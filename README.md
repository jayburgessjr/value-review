# Value Review

A consulting-grade value audit for any product, website, app, offer or idea. It answers the owner's key question (is this worth building or selling, what caps the money, what to do next) the way a top strategy firm would: evidence on every claim, a sized prize with its levers, the one constraint, the case against its own verdict, and a ranked plan.

**You get:** a charted Value Audit report (Markdown, HTML and PDF), an 8 to 12 slide deck, a build-ready plan with a customer interview kit, and a ledger that tracks each test over time. Every review ends with one verdict: Keep, Change, Test or Stop.

Made by [Revuity Systems](https://revuitysystems.com). Reports carry a "Prepared by Revuity Systems" block by default; name your own firm, or say "no preparer", to change it.

## Install

### Claude Code

```
/plugin marketplace add jayburgessjr/value-review
/plugin install value-review@value-review
```

Then run `/value-review` in any project, or ask "is this worth building?".

### Claude (claude.ai, desktop and mobile)

Download [`dist/value-review-skill.zip`](dist/value-review-skill.zip), open **Settings → Capabilities → Skills**, choose **Upload skill**, and select the zip.

### ChatGPT (Skills)

Download [`dist/value-review-skill.zip`](dist/value-review-skill.zip), open **Skills → Create → Upload from your computer**, and select the zip.

### ChatGPT (Custom GPT)

Use the public GPT, or build your own from the [`chatgpt/`](chatgpt/) folder: paste `gpt-instructions.md` into Instructions, upload everything in `chatgpt/knowledge/` as Knowledge, add the conversation starters, and turn on Web browsing and Code interpreter.

## Modes

Full (with a codebase), Quick (a site, offer or idea), Portfolio, Products (which of several deserves the next hour), Find (new value) and Outmaneuver (a bigger rival). Owner, Client and Prospect editions control what may be used and shown; the Prospect edition uses public sources only.

## What it never does

It never edits code, a site, a price or an offer, never contacts anyone, and never invents customers, numbers, quotes or chart data. Unproven reasoning never earns a Stop.

## Credits and license

The value ideas are adapted from Alex Smith's public talks on value theory, on beating richer competitors, and on selling beyond the market. This package does not reproduce his talks, examples or workbooks.

© Revuity Systems. Licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/): free to use; no commercial resale or modified redistribution.

This repository is generated from Revuity's source; edits made here are overwritten on the next release.
