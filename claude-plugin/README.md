# Vlada Health for Claude

US healthcare data inside Claude: hospital and payer prices, Medicare Advantage plans, benefits, enrollment and Star Ratings, Part D, Medicaid, Marketplace, providers and drugs. Every answer names its source file and data date, and the server refuses rather than guesses. Read-only.

## Install

In Claude Code:

```
/plugin install vlada --marketplace btenner84/vlada-mcp
```

## What is in this plugin

- **The Vlada connector**: `https://mcp.vladahealth.com/mcp`. You sign in once (email code or Google) the first time Claude calls it; a free account is made at sign-in. No key is stored on your machine.
- **Four skills**:

| Skill | What it does |
|---|---|
| `vlada-data-guide` | Which Vlada tool answers which question, and the rules that keep numbers honest |
| `stars-what-if` | Star Ratings what-ifs: what a measure change would do to a contract's rating |
| `hospital-price-check` | Hospital prices for a billing code or a service line, against Medicare |
| `medicare-advantage-market-read` | A county, state or company read from the typed tools |

## Links

- Tool reference: https://www.vladahealth.com/tools
- Privacy: https://www.vladahealth.com/privacy
- Support: ben@vladahealth.com

MIT licensed.
