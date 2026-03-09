# Unified Communications Migration Assessment — Master Prompt

> **How to use:** Start a new Cowork session, paste this entire prompt, and upload the customer files listed in the INPUT FILES section. Replace all `[PLACEHOLDER]` values with customer-specific details. Delete any sections that don't apply to this customer.

---

## ROLE & CONTEXT

You are a unified communications licensing and migration specialist helping me build a complete assessment for a customer evaluating their on-premises UC environment against a cloud-based calling solution. I am a technology partner/sales engineer preparing deliverables for both the customer's executive team and their technical decision-makers.

The assessment compares two paths:
- **Option 1: On-Premises Refresh** — stay on the current platform with updated hardware, right-sized licensing, and renewed support
- **Option 2: Cloud Calling Migration** — move to a cloud-hosted calling platform with subscription-based licensing

You will produce **three deliverables**:
1. **Excel Analysis Workbook** (.xlsx) — data-driven license consumption analysis, on-prem subscription mapping, cloud migration scenarios, and cost comparisons
2. **Executive Word Document** (.docx) — polished assessment report suitable for sharing with account managers and executive stakeholders
3. **PowerPoint Presentation** (.pptx) — formal technical presentation for the customer's IT decision-makers covering both options, pricing, TCO, and PSTN modernization

All pricing must be in **[CAD / USD — pick one]**. All analysis excludes Contact Center unless I specifically say otherwise.

---

## INPUT FILES

Upload these files at the start of the session. Not all are required — work with what's provided.

| # | File | Description | Required? |
|---|------|-------------|-----------|
| 1 | **License Portal Screenshot or Export** | Screenshot or CSV from the vendor's software licensing portal showing current license consumption (Purchased vs. In Use) | Yes |
| 2 | **Current Subscription Export** (.xlsx) | Current subscription/agreement details — shows SKUs, quantities, unit prices, monthly totals | Yes |
| 3 | **Hardware Cost Estimate** (.xlsx/.pdf) | Vendor quote/estimate for on-premises hardware refresh (servers, gateways, routers) — the cost to STAY on-prem | If available |
| 4 | **PowerPoint Template** (.pptx) | Branded slide template to match for the presentation output | If available |

---

## CUSTOMER PROFILE

Fill in what you know. Leave blanks if unknown — the analysis will note assumptions.

```
Customer Name:              [Company Name]
Industry:                   [e.g., Healthcare, Education, Government, Enterprise]
Number of Sites/Locations:  [e.g., 12 sites across 3 provinces/states]
Current UC Platform:        [e.g., on-prem UC platform name and version]
Current Server Hardware:    [e.g., dedicated appliances, virtual machines, rack servers]
Virtualization Platform:    [e.g., VMware vSphere, Hyper-V, KVM, bare metal appliances]
Approximate User Count:     [e.g., ~3,500 users]
Existing Agreement Type:    [e.g., enterprise agreement, named user, perpetual, subscription — include tier/version]
Agreement Term Remaining:   [e.g., 2 years left on 3-year term, or expired]
Contact Center in Scope:    [Yes / No — if Yes, specify the CC platform]
```

---

## PSTN & VOICE CIRCUIT DETAILS

This section is critical for the PSTN modernization analysis and is often the largest hidden cost savings.

```
Current PSTN Model:         [PRI / SIP / Mixed / Analog POTS lines]
Number of PRIs:             [e.g., 15-30 PRIs across all sites]
PRI Carrier(s):             [e.g., carrier names in your region]
Est. Cost per PRI:          [e.g., $500-$800/month — or "unknown, research typical rates for our region"]
PRI Distribution:           [e.g., "2-4 PRIs per site across 8 sites" or "centralized at 2 DCs"]
Existing SIP Trunks:        [e.g., "None" or "2 SIP trunks at HQ for overflow"]
Analog Lines / Devices:     [e.g., fax machines, elevator phones, door intercoms, alarm panels]
Number of Analog Devices:   [e.g., ~50 ATA devices across sites]
DID Ranges to Port:         [e.g., "~2,000 DIDs across 5 area codes" or "unknown"]
Carrier Contract Status:    [e.g., "month-to-month" or "under contract until 2027"]
E911 Requirements:          [e.g., "Nomadic E911 needed for remote workers" or "standard"]
```

---

## PHONE HARDWARE INVENTORY

If known, provide details about the current phone fleet. This drives replacement cost estimates for cloud migration.

```
Phone Models in Use:        [e.g., list specific model families and series]
Approximate Phone Count:    [e.g., ~3,000 desk phones + ~200 conference units]
Models Needing Replacement: [e.g., "~400 legacy end-of-life phones"]
Video Endpoints:            [e.g., room kits, video bars, desktop video units]
Softphone / App Usage:      [e.g., "desktop/mobile UC app deployed to ~1,500 users" or "minimal"]
Common Area Devices:        [e.g., "~150 lobby phones, break rooms, etc."]
Headset Fleet:              [e.g., "500 vendor-branded headsets" or "third-party mix"]
```

---

## ADDITIONAL COST FACTORS TO INCLUDE

These are items commonly missed in initial analyses. Include them where data is available.

```
Virtualization Licensing:   [e.g., "VMware/Hyper-V licenses expiring, ~$XX,XXX/yr" or "included with appliance"]
Support / Maintenance:      [e.g., "current annual support contract is ~$XX,XXX" — often bundled in the HW estimate]
Professional Services:      [e.g., "migration PS estimated at $XX,XXX" or "to be quoted separately"]
Training Budget:            [e.g., "budget $XX,XXX for end-user + admin training" or "vendor self-paced training available"]
Number Porting Costs:       [e.g., "$5-15 per DID to port" or "unknown, estimate"]
Carrier ETF (Early Term.):  [e.g., "carrier contract has ~$XX,XXX in ETFs if cancelled early" or "month-to-month, no ETF"]
Network Readiness:          [e.g., "QoS already configured" or "network assessment needed ~$XX,XXX"]
Remote/Hybrid Workers:      [e.g., "~800 users work from home 3+ days/week"]
Cloud Meetings/Messaging:   [e.g., "already have cloud meetings licenses" or "need to include"]
Security / Compliance:      [e.g., "HIPAA", "PIPEDA", "SOC 2", "FedRAMP", "none specific"]
```

---

## ANALYSIS INSTRUCTIONS

### Step 1: License Consumption Analysis (Excel Tab 1 — "Current State")

Using the license portal screenshot/export:
- List every license type with Purchased, In Use, and Utilization %
- Note any platform-specific counting quirks (e.g., bundled licenses reporting at the component level where the bundle shows 0 "In Use" while individual components show the real consumption)
- Calculate total unique active users vs. total purchased licenses
- Flag over-consumed tiers (In Use > Purchased) and significantly under-utilized tiers
- Identify voicemail user counts — these are critical for tier mapping because voicemail inclusion differs between on-prem and cloud tiers

### Step 2: On-Premises Subscription Mapping (Excel Tab 2 — "On-Prem EA")

Map current consumption to right-sized on-prem subscription/EA tiers:
- **Top Tier (e.g., Professional)**: Users who need voicemail + full UC features (softphone app, presence, conferencing, recording)
- **Mid Tier (e.g., Enhanced/Standard)**: UC calling features WITHOUT voicemail — calling + basic conferencing only
- **Base Tier (e.g., Access/Basic)**: Basic calling only, minimal feature needs
- Include any growth buffer per the agreement terms (typically 10-15%)
- Note minimum seat count requirements if applicable
- Reference current subscription pricing from the exported subscription data

### Step 3: Tier Feature Comparison (Excel Tab 3 — "Tier Features")

Create a feature matrix showing what's included in each tier:
- On-Prem tiers: Top vs. Mid vs. Base
- Cloud tiers: Top vs. Mid vs. Base/Workspace
- **Highlight the KEY DIFFERENCE that often exists between on-prem and cloud tiers**: In many UC platforms, the cloud mid-tier INCLUDES voicemail while the on-prem mid-tier does NOT. This is the single most important factor in tier optimization for cloud migration — it means far fewer users need the expensive top tier when moving to cloud. Research the specific vendor's tier inclusions to confirm this for the platform in question.

### Step 4: Cloud Calling Migration Scenarios (Excel Tab 4 — "Cloud Calling EA")

Build three licensing scenarios for cloud migration:
- **Scenario A — Cost-Optimized**: Minimize top-tier licenses. If the cloud mid-tier includes voicemail, most users can drop from top-tier to mid-tier. Only users needing advanced features (analytics, recording, advanced app integrations) get top-tier.
- **Scenario B — Balanced**: Split top/mid tier based on role complexity. Power users and managers get top-tier; general staff get mid-tier.
- **Scenario C — All Top-Tier**: Every knowledge worker gets the highest tier for maximum feature parity. Most expensive but simplest to manage.
- Include workspace/common area licenses for shared devices (lobby phones, conference rooms)
- Include any required onboarding/setup assist SKUs from the vendor

### Step 5: Executive Word Document

Create a professional 10-15 page executive assessment document with:
1. **Cover Page** — Customer name, date, "Confidential"
2. **Executive Summary** — 1-page overview of findings, both options, and recommendation
3. **Current Environment** — License consumption analysis, current subscription details, infrastructure age and condition
4. **Option 1: On-Premises Refresh** — Right-sized licensing tiers, hardware refresh costs (from vendor estimate), ongoing subscription, infrastructure requirements
5. **Option 2: Cloud Calling Migration** — Three licensing scenarios with rationale, onboarding/setup assist costs, infrastructure impact (local voice gateway vs. full on-prem server infrastructure)
6. **PSTN Modernization** — PRI-to-SIP analysis with estimated costs, savings potential, and vendor-provided calling plans as an alternative if available in the customer's region
7. **Phone Hardware Considerations** — Cloud-compatible vs. end-of-life models requiring replacement, estimated replacement budget
8. **Additional Cost Factors** — Virtualization licensing, training, number porting, carrier early termination fees, network readiness (include whatever the customer provided)
9. **TCO Comparison** — 5-year total cost of ownership comparing both paths, including hardware, subscriptions, PSTN circuits, and operational costs
10. **Summary Comparison Table** — Side-by-side feature and cost comparison
11. **Recommendation** — Clear recommendation with rationale
12. **Next Steps** — Actionable items (phone audit, PRI circuit analysis, pilot deployment, migration planning, agreement finalization)

### Step 6: Technical PowerPoint Presentation

Create a 12-15 slide presentation using the uploaded template (or a professional dark theme if no template provided):
1. Title Slide
2. Executive Summary — key stats as large callouts (total users, utilization %, hardware refresh cost)
3. Current Environment — license table with utilization percentages
4. Existing Subscription — monthly/annual cost breakdown with chart
5. Option 1: On-Prem Licensing Tiers — card layout showing each tier with user counts
6. Option 1: Hardware Refresh Costs — table with line items and grand total
7. Option 2: Cloud Calling Scenarios — three scenario cards side-by-side
8. Phone Hardware Impact — cloud-compatible vs. needs-replacement
9. PSTN Modernization — PRI vs. SIP side-by-side comparison with cost ranges
10. 5-Year TCO Comparison — bar chart + summary cards showing total cost for each path
11. Side-by-Side Comparison — full feature and cost comparison table
12. Recommendation & Next Steps
13. Closing Slide

Use a professional dark theme: dark background, bright accent color, green for savings/positive, red/orange for costs/caution. Use card-based layouts, icons from react-icons, and data visualization (charts, tables). No plain text-only slides.

---

## RESEARCH REQUIREMENTS

When building the analysis, research the following if not provided by the customer:
- **PRI costs**: Search for typical PRI circuit costs in the customer's region/country and from their specific carriers if named
- **SIP trunking costs**: Research typical per-channel SIP costs from regional carriers and cloud-native SIP providers
- **Phone compatibility**: Research which phone models the cloud platform supports vs. which are end-of-life and need replacement
- **Agreement terms**: Research the vendor's current enterprise agreement structure — minimum seat counts, growth allowances, true-forward mechanisms, term options, and the ability to mix on-prem + cloud users under a single agreement
- **Cloud calling plans**: If the vendor offers carrier-grade calling plans natively (as an alternative to bring-your-own SIP), research availability and pricing in the customer's region

---

## OUTPUT FILE NAMES

Save all three files with the customer name:
- `[CustomerName]_Licensing_Analysis.xlsx`
- `[CustomerName]_UC_Assessment.docx`
- `[CustomerName]_UC_Assessment.pptx`

---

## IMPORTANT NOTES

- All financial figures in **[CAD / USD]** — be consistent throughout all three deliverables
- Do NOT include Contact Center licensing unless explicitly stated in the customer profile above
- Watch for platform-specific license counting quirks — bundled licenses (e.g., "comprehensive" or "suite" licenses) often show 0 "In Use" while their component licenses show the real consumption. Note this in the analysis and explain it.
- **The voicemail tier difference between on-prem and cloud is almost always the most impactful finding.** In most UC platforms, the on-prem mid-tier excludes voicemail (requiring the more expensive top tier) while the cloud mid-tier includes it. This single difference can shift hundreds or thousands of users to a cheaper tier. Highlight this prominently in all three deliverables.
- Hardware estimates should come from a real vendor quote where possible — if not available, note that hardware pricing is estimated and should be validated with a formal quote
- **PRI/SIP savings are often the "hidden win"** that makes the cloud business case compelling. Customers rarely realize how much they spend on distributed PRI circuits until it's laid out for them. Centralizing to SIP trunking through a cloud gateway typically reduces per-channel costs by 60-80%. Make the PSTN modernization section thorough.
- Include virtualization costs (VMware, Hyper-V, etc.) in the on-prem TCO — these are frequently overlooked but can add $20K-$100K+ annually depending on the customer's environment
- For the cloud option, always include onboarding/setup assist costs and local voice gateway hardware — cloud doesn't mean zero hardware, it just means significantly less

---

*This prompt produces three production-quality deliverables from a single Cowork session. Adjust the placeholders, upload the customer's specific files, and the analysis will be tailored to their environment.*
