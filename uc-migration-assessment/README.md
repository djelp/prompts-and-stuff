# UC Migration Assessment

Analyze an on-premises unified communications environment and build a complete comparison between staying on-prem (hardware refresh + re-licensing) vs. migrating to a cloud calling platform.

## What It Produces

This prompt generates **three deliverables** in a single session:

| # | File | Audience | Purpose |
|---|------|----------|---------|
| 1 | **Excel Workbook** (.xlsx) | You / internal team | Data validation — license consumption, tier mapping, cloud scenarios, cost tables |
| 2 | **Word Document** (.docx) | Executive / account manager | Polished 10-15 page assessment with TCO, recommendations, and next steps |
| 3 | **PowerPoint Deck** (.pptx) | Technical decision-maker | Formal presentation with charts, comparison tables, and PSTN modernization analysis |

## Required Inputs

At minimum, you need:

- **License portal screenshot or export** — showing current license consumption (purchased vs. in use)
- **Current subscription/agreement export** — SKUs, quantities, unit pricing, monthly totals

## Optional Inputs (improve accuracy)

- Hardware cost estimate from the vendor (the cost to stay on-prem)
- Branded PowerPoint template
- PSTN circuit details (number of PRIs, carriers, costs)
- Phone hardware inventory

## How to Use

1. **Copy the prompt** — open [`prompt.md`](./prompt.md) and copy the raw contents
2. **Start a new session** — paste the prompt into Claude Cowork (or your preferred AI tool)
3. **Upload your files** — attach the license data and subscription export
4. **Fill in the placeholders** — replace `[PLACEHOLDER]` values in the Customer Profile and PSTN sections with your customer's details
5. **Let it run** — the session will produce all three files sequentially

> **Tip:** The prompt is designed so you can delete entire sections that don't apply. No PSTN data? Delete that section. No phone inventory? Skip it. The analysis will note assumptions for anything missing.

## Key Insights the Analysis Surfaces

- **License over-provisioning** — most customers are paying for 2-3x more licenses than they're actually using
- **Voicemail tier optimization** — cloud mid-tier often includes voicemail while on-prem mid-tier doesn't, shifting hundreds of users to a cheaper tier
- **PRI-to-SIP savings** — distributed PRI circuits are typically the largest hidden cost; centralizing to SIP can save 60-80% on voice circuits
- **5-year TCO** — the full picture including hardware, subscriptions, PSTN, virtualization, and support

## Copy Raw Prompt

**[Click here to view prompt.md](./prompt.md)** then click the copy icon (or "Raw" button) to grab the full text.
