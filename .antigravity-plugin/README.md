# Cashflow

Personal finance ledger for AI agents. Connect your bank accounts, then talk to your money.

## Install & Setup

Install from the **Antigravity Marketplace** (**Customizations → Marketplace → Cashflow**) or from GitHub using the CLI:

```bash
agy plugin install https://github.com/cashflow-tech/plugin
```

1. **Authenticate** with your [cashflow.tech](https://cashflow.tech) account via OAuth when prompted (or under **Customizations → Installed → Cashflow** in the App, or `/mcp` in the CLI).
2. **Connect your bank accounts** via Plaid (12,000+ supported financial institutions).
3. **Ask questions in natural language** or run any bundled skill directly (for example, `/recap`, `/leaks`, or `/tidy`).

Cashflow is read and ledger-organization only — it never moves money or initiates transactions.

## What's Included

### MCP Tools

Five tools served over Streamable HTTP (`https://cashflow.tech/api/mcp`) with OAuth 2.1 + PKCE authentication:

| Tool | Purpose |
|------|---------|
| **query** | Spending summaries, time series, transaction detail, recurring bills, subscriptions, forecasts and runway, money moved between accounts, income statements, plan vs. actuals, tax prep, health checks |
| **annotate** | Categorize transactions, set parties, tag, mark transfers, detect recurring |
| **admin** | Manage categories, rules, accounts, parties, tags, plans, adjustments (off-feed expenses), documents, bank sync, feedback |
| **paycheck_plan** | Your next few paychecks: the bills each covers before the next lands, what to set aside for less frequent bills, what's left, and whether checking + savings cover what's due |
| **accounts** | Overview of your connected banks with sync status and account connection actions |

### Skills

Skills trigger automatically from natural language or explicitly via `/<skill>`:

| Skill | Trigger phrases |
|-------|-----------------|
| **`/recap`** | "monthly recap", "how did I do this month", "spending summary", "quarterly review" |
| **`/tidy`** | "tidy up", "categorize uncategorized", "clean up transactions" |
| **`/leaks`** | "where am I leaking money", "audit my subscriptions", "anything fishy", "find hidden charges", "fees" |
| **`/burnrate`** | "burn rate", "recurring bills", "what do I pay for", "monthly obligations" |
| **`/enveloping`** | "envelope budgeting", "paycheck splitting", "separate bills from spending", "what's safe to spend" |
| **`/drift`** | "lifestyle inflation", "lifestyle creep", "am I drifting", "did the raise help", "am I getting ahead" |
| **`/debt`** | "pay off debt", "snowball vs avalanche", "when will I be debt free", "how much is my debt costing me" |
| **`/cards`** | "optimize credit cards", "card rewards", "which card should I use" |
| **`/trips`** | "tag travel", "organize trips", "trip tagging" |
| **`/benefits`** | "am I missing any benefits", "do I qualify for SNAP", "money is tight" |
| **`/setup`** | First-time onboarding and account setup |

## Example Prompts

- "Give me a monthly recap of my spending and income"
- "Audit my subscriptions and recurring bills for leaks"
- "Tidy up my uncategorized transactions"
- "Show me my spending by category for the last 3 months"
- "What's my monthly burn rate?"
- "Snowball vs avalanche — what's the fastest way to pay off my debt?"
- "Help me set up envelope budgeting"
- "Tag my recent travel expenses"

## Links

- [cashflow.tech](https://cashflow.tech)
- [Documentation](https://cashflow.tech/docs)
- [Privacy Policy](https://cashflow.tech/privacy)
- [Server discovery](https://cashflow.tech/.well-known/mcp.json)
