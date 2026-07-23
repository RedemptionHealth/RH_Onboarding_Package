# Redemption Health — Quoting Wizard: Current State Reference

**Last Updated:** March 1, 2026  
**Purpose:** Definitive reference for the current Quoting Wizard implementation. Use this as the source of truth for QA test planning, developer onboarding, and design discussions.

---

## Wizard Overview

The Quoting Wizard is a 4-step form within the "Request For Proposal" flow. It is accessed from the RFP List and allows brokers to create a new stop-loss insurance quote.

**4 Steps (shown as tabs across the top):**

| Step | Tab Name | Color When Complete |
|------|----------|-------------------|
| 1 | Demographics | Green |
| 2 | Current Plan Information | Green |
| 3 | Current Medical Plan Design | Green |
| 4 | Proposed Plan Configuration | Dark Blue/Purple |

**Global navigation (every step):**
- Left footer: "Back: [Previous Step]" button
- Right footer: "Save Draft" button + "Next: [Next Step]" button
- Progress bar below the tabs (green fill)

---

## Step 1: Demographics

### Section 1.1 — Client Info
| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Client | Dropdown with search | Yes | Pre-populated client list |
| Add Client | Button | — | Opens new client creation |
| Effective Date | Date picker | Yes | e.g., 03/01/2026 |

### Section 1.2 — Upload Employee Census Data (CSV/XLSX)
- File upload area (supports CSV and XLSX)
- After upload: shows filename, "File ready" status badge, "Remove" button
- File is required before proceeding

### Section 1.3 — Column Mapping Verification Required
- Green acknowledgment banner appears after file upload
- Informational text warning about automated mapping accuracy
- Lists key fields to verify: Employee vs. dependent, DOB format, Coverage tier, Gender
- **Checkbox (required):** "I have reviewed the column mapping and confirm the parsed census data above accurately reflects the uploaded file."
- **"Review Mapping" button** — opens the Census Data Preview & Validation modal

### Census Data Preview & Validation Modal
Opens as a full-screen modal with 4 tabs:

#### Tab 1: Mapping
- Header: "Step 1: Review Column Mapping"
- Summary chips: X High Confidence (green), X Needs Review (yellow), X Unmapped (red)
- Two-column layout per row:
  - Left: RH Standard Field (e.g., firstName, lastName, gender, birthDate, zipcode, dependentType, coverageType)
  - Right: Source File Column dropdown (shows mapped column with X to clear)
  - Status: "Auto" badge indicating AI-mapped
- Confidence indicator icons: Green circle (≥90%), Yellow circle (70-90%), Red circle (<70%)
- Legend at bottom explaining confidence levels
- **"Reset to Auto-Detected"** button — reverts all manual changes
- **"Apply Mapping"** button — confirms mapping
- **"Close"** button at bottom

#### Tab 2: All
- Header: "Step 2: Review All Data"
- Full data grid showing all imported census records
- Columns: First Name*, Last Name*, Birth Date*, Gender*, Coverage Type*, Zip Code*, Dependent Type*
- Each row has: edit icon (pencil), delete icon (trash)
- Inline editing capability
- Sortable columns

#### Tab 3: All Errors
- Header: "Step 3: Fix Validation Errors"
- Same grid as "All" tab but filtered to only show records with validation errors
- Shows "No entries found" when data is clean
- Common errors: invalid dates, missing required fields, non-standard values

#### Tab 4: Find and Replace
- Header: "Bulk Data Corrections"
- 3-step wizard: Configure → Preview → Results
- Fields: Field dropdown (select which column), Find text, Replace with text
- "Clear" button, "Find Matches" button
- Use case: standardizing gender values (Male → M), correcting typos

### Section 1.4 — Demographics Analysis & Insights
- **Stats cards row:** Total Members, Employees, Spouses, Children, Avg Age, Avg Dependents
- **Age Distribution Analysis:** Bar chart showing member counts by age band (Under 18, 18-25, 25-30, 30-35, 35-40, 40-45, 45-50, 50-55, 55-60, 60-65, Over 65)
- **Smart Insights for Group Information:** AI-generated summary including:
  - Client Demographics (average age interpretation)
  - Key Risk Factors (industry risk assessment)
  - Smart Defaults (suggested focus areas)
  - Next Step guidance
- **Data Validation & Quality Check:**
  - Status message (green if no issues, red if issues found)
  - "Review Mapping" button (same modal)
  - **Validation Impact** sub-section: Good News / Option / Impact summary

**Footer:** Back: RFP List | Save Draft | Next: Current Plan Information

---

## Step 2: Current Plan Information

### Section 2.1 — Group Information
| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Eligible Employees | Number | — | Auto-populated from census |
| Enrolled Employees | Number | — | Auto-populated from census |
| Policy Duration | Dropdown | — | e.g., "7 Months", default 12 months |
| NAICS Code | Text + Lookup button | Yes | Industry classification |
| Average Employee Age | Number | Yes | Auto-calculated from census |
| Gender Mix (% Male) | Number with % | — | Auto-calculated from census |

### Section 2.2 — Funding & Administration

**Current Funding Type** (dropdown, required) — this is the key conditional field that drives the rest of the page:

#### When Funding Type = Fully Insured:
| Field | Type | Required |
|-------|------|----------|
| Current Funding Type | Dropdown | Yes |
| Current Insurance Carrier | Text | Yes |

That's it — minimal fields.

#### When Funding Type = Self Funded, Level Funded, Captive, PEO, or MEWA:
| Field | Type | Required |
|-------|------|----------|
| Current Funding Type | Dropdown | Yes |
| Third Party Administrator | Dropdown | Yes |
| Medical Network | Dropdown | Yes |
| Pharmacy Benefit Administrator | Dropdown | Yes |
| Organ Transplant Policy | Dropdown | Yes |

Plus **Current Stop-Loss Coverage** section (marked OPTIONAL):
- "I have renewal terms" checkbox
- Contextual info banner based on funding type (e.g., "This section appears because the current funding type is Level Funded")

**Stop-Loss Provider sub-section:**
| Field | Type | Required |
|-------|------|----------|
| Stop-Loss Carrier | Dropdown | Required if available |
| "Aggregate Carrier is different" | Checkbox | — |

**Per Person Protection sub-section (Specific stop-loss details):**
| Field | Type | Required |
|-------|------|----------|
| Individual Claim Limit (Specific Deductible) | Currency ($) | — |
| Known Lasers | Toggle (OPTIONAL) | — |

**Total Plan Protection sub-section (Aggregate stop-loss details):**
| Field | Type | Required |
|-------|------|----------|
| Total Claims Protection Level (%) — Corridor | Percentage | — |
| Protection Begins At ($) — Aggregate Attachment | Currency ($) | — |
| Maximum Carrier Reimbursement ($) — Aggregate Loss Limit | Currency ($) | — |
| Aggregating Specific applies (if known) | Checkbox | — |

**Contract Structure sub-section:**
| Field | Type | Required |
|-------|------|----------|
| Contract Type (Incurred / Paid) | Dropdown | — |
| Coverage Included | Dropdown | — |
| Policy Start | Date | — |
| Policy End | Date | — |

### Section 2.3 — Supporting Documentation & Notes

Document upload checklist:
| Document Type | Badge | Upload Button |
|--------------|-------|---------------|
| Summary of Benefits and Coverage (SBC) | ⭐ AUTO-POPULATES PLANS | Upload SBC |
| Current Rate Sheet | RECOMMENDED | Upload Current Rates |
| Claims History / Loss Runs | RECOMMENDED | Upload Claims |
| Renewal Notice / Proposed Rates | OPTIONAL | Upload Renewal Rates |
| Large Claimant Report | OPTIONAL | Upload Large Claims |
| Additional Supporting Documents | OPTIONAL | Upload Additional Documents |

- **Important Notes** — free text area with example prompts
- **Uploaded Documents** section with category tabs:
  - All Documents | SBC Documents | Current Rates | Claims | Renewal Rates | Large Claims | Additional
  - Each document shows: filename, upload date, document type badge (ORIGINAL CENSUS DOCUMENT, NORMALIZED CENSUS DOCUMENT, etc.)
  - Actions per document: Download, View, Delete
  - **"Download All as ZIP"** button

**Footer:** Back: Demographics | Save Draft | Next: Current Medical Plan Design

---

## Step 3: Current Medical Plan Design

This is the most complex step. The page layout changes significantly based on the Funding Type selected in Step 2.

### Plan Header (all variations)
- **Funding type tabs** across top: Captive Funded | Fully Insured | Level Funded | MEWA | PEO | Self Funded (active tab highlighted)
- Plan Name (text, required)
- Plan Type (dropdown — PPO, HMO, etc., required)
- Copy plan icon (duplicate this plan)
- Collapse/expand chevron
- **"Renewal information available"** checkbox

### Variation A: Self Funded

#### Rate Structure Selector (3 options, REQUIRED):

**Option 1: All Composite**
- Single rate per covered unit for all components
- Enrollment section shows: Total Subscribers + Total Covered Lives (two simple number fields)
- All rate sections below show single "Composite – Blended PEPM" row

**Option 2: All By Coverage Tier**
- Different rate for each tier for all components
- Enrollment section shows 5 tier cards: Employee Only, Employee + Spouse, Employee + 1 Child, Employee + Children, Family
- Each tier card has enrollment count input
- Total bar with tier breakdown chips (e.g., EE:100, ES:50)
- Rate sections expand to show rows per enrolled tier (tiers with 0 enrollment don't show)

**Option 3: Mixed**
- Some components composite, others by tier
- Enrollment section shows 5 tier cards (same as By Coverage Tier)
- Each rate section independently asks: Composite vs By Coverage Tier

#### Rate Sections (Self Funded):

| Section | Required | Tiered/Composite Toggle | Notes |
|---------|----------|------------------------|-------|
| Specific Stop Loss (SSL) Rate | REQUIRED | Yes | Individual stop-loss premium, $ per tier or composite |
| Aggregate Stop Loss (ASL) Rate | REQUIRED | Yes | Aggregate stop-loss premium |
| Monthly Aggregate Factors | REQUIRED | Yes | Expected monthly claims; "I don't have this information from the carrier" checkbox (underwriter calculates during review) |
| Admin & Fixed Costs | OPTIONAL | Yes | TPA admin fees, network access; shows Admin Fee + Fixed Costs per tier |
| Claims Funding | OPTIONAL | Yes | Expected claims allocation per tier; Claims Fund $ per tier |

#### Core Plan Design Section (Self Funded only, REQUIRED):

**OON Toggle:** "Have Out-of-Network (OON) values?" — adds OUT-OF-NETWORK column (all OON fields are Optional)

**Deductible (REQUIRED):**
| Field | INN | OON |
|-------|-----|-----|
| Individual | $ Required | $ Optional |
| Family | $ Required | $ Optional |

**Coinsurance (REQUIRED):**
| Field | INN | OON |
|-------|-----|-----|
| Member Pays % | Required | Optional |
| Auto-display: "Plan pays: X%" | — | — |

**Out-of-Pocket Maximum (REQUIRED):**
| Field | INN | OON |
|-------|-----|-----|
| Individual | $ Required | $ Optional |
| Family | $ Required | $ Optional |

**Common Copays (REQUIRED):**
Each field has a **$ / % toggle** to switch between flat dollar copay and coinsurance percentage.
| Field | Default Mode |
|-------|-------------|
| Primary Care | Copay ($) |
| Specialty Care | Copay ($) |
| Emergency Room | Copay ($) |

**Additional Copays & Benefits (OPTIONAL, collapsible):**
Same $ / % toggle per field.
| Field | Default Mode |
|-------|-------------|
| Urgent Care | Copay ($) |
| Mental Health | Copay ($) |
| Substance Abuse | Copay ($) |
| Inpatient | Copay ($) |
| Outpatient | Copay ($) |
| Preventive Care | Coinsurance (%) |

**Plan Design Summary Bar (sticky footer within plan):**
Shows live-calculated values: Deductible (Ind/Fam), Coinsurance (Member/Plan), OOP Max (Ind/Fam), Copays (PCP/Spec/ER)

---

### Variation B: Level Funded / MEWA / PEO / Captive Funded

#### Rate Information Available (2 options):

**Option 1: Bundled Monthly Rate**
- Single rate per tier from carrier
- Enrollment by Coverage Tier (5 tier cards)
- **Monthly Rate** section — REQUIRED — one "Monthly Rate $" field per enrolled tier
- Summary bar: Current Avg Premium + total Annual calculated cost

**Option 2: Component Breakdown**
- SSL, ASL, Admin, Claims separately
- Enrollment by Coverage Tier (5 tier cards)
- Same component sections as Self Funded:
  - SSL Rate (Tiered/Composite) — REQUIRED
  - ASL Rate (Tiered/Composite) — REQUIRED
  - Admin & Fixed Costs (Tiered/Composite) — OPTIONAL
  - Claims Funding (Tiered/Composite) — OPTIONAL
- **No** Monthly Aggregate Factors section
- **No** Core Plan Design section

#### Core Plan Design — same as Self Funded (see above)

---

### Variation C: Fully Insured

Simplest variation:
- **No** Rate Structure selector
- **No** Rate Information Available choice
- Enrollment by Coverage Tier (5 tier cards)
- **Premium Rates** — REQUIRED — one "Monthly Rate $" per enrolled tier
- Summary bar: Current Avg Premium + total Annual
- Core Plan Design section (same as Self Funded — see above)

---

### Page-Level Elements (all variations):

- **"+ Add Another Plan Option"** button below the plan card — supports multiple medical plans per quote
- **Important Rate Disclaimer** warning banner (yellow/orange):
  - "Please ensure all benefit information is accurate for all plans. The rates provided are calculated based on the benefit details you enter. If any benefit information is incomplete or inaccurate (including copay amounts, deductibles, coinsurance, or out-of-pocket maximums), the final rates may need to be adjusted during the underwriting review process."

**Footer:** Back: Current Plan Information | Save Draft | Next: Proposed Plan Configuration

---

## Step 4: Proposed Plan Configuration

This is the final step where the broker defines what they're requesting for the new stop-loss quote. It differs from Steps 1-3 (which capture current/existing information) — Step 4 captures the **proposed** configuration.

**Important:** Currently only **Self Funded** and **Level Funded** are supported as proposed funding types.

### Section 4.1 — Funding & Administration

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Requested Funding Type | Dropdown | Yes | Currently: Self Funded, Level Funded only |
| Program Requested | Dropdown | No | Options: "No Program", "LiveOak", other program names. "Selection affects available TPA, Network, and PBM options" |

#### When a Program is Selected (e.g., LiveOak):

**Medical Plan Picker appears:**
- "▼ Hide All Medical Plans" / "▶ Show All Medical Plans" toggle button
- Info banner: "Select up to 3 medical plans from the Redemption Health program to include in your proposal."
- **Select Medical Plans** grid — checkbox selection, counter "X of 3 selected"
  - Each plan card shows: Plan Name, Deductible ($), Coinsurance (%), Type (PPO, HMO, etc.)
  - Example plans: LiveOak Copay 1500 Plan ($1,500 / 80/70% / PPO), LiveOak Copay 3000 Plan, LiveOak Copay 5000 Plan, LiveOak HSA 1700 (non-embedded), LiveOak HSA 2500, LiveOak HSA 6500
- **Selected Medical Plans** — chosen plans displayed as removable chips with X buttons

**Note:** Plans are pre-loaded into the system per Program. The available plans are managed by super users / program users through system configuration.

#### Administration Fields (all required dropdowns):

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Third Party Administrator (TPA) | Dropdown | Yes | Options filtered by Program selection |
| Medical Network | Dropdown | Yes | Options filtered by Program selection |
| Pharmacy Benefit Manager (PBM) | Dropdown | Yes | Options filtered by Program selection |
| Organ Transplant Policy | Dropdown | Yes | e.g., "Included" |

### Section 4.2 — Admin Fees (OPTIONAL)

Yellow banner section, collapsible. **Admin fees are pre-populated based on the combination of Program + TPA + Network selection.** The fee structure for each program is captured as system configuration that super users or program users can modify.

**4 Fee Categories** (each collapsible with count badge and "Add Other" button):

| Category | Example Fees | Notes |
|----------|-------------|-------|
| Admin Fees | Advisor ($35 PEPM), Health Rosetta COHP Platform ($8 PEPM), TPA Fee ($35 PEPM) | + Add Other Admin Fees |
| Medical Mgmt Fees | Inpatient Med/Surg/Behavioral Health - Medwatch ($1.91 PEPM), Medical Management Fees ($3.25 PEPM), Utilization Review/Precertification - Medwatch ($1.34 PEPM) | + Add Other Medical Mgmt Fees |
| Network/Repricing/Capitated Provider Fees | Primary Network/Repricer Fees ($14 PEPM) | + Add Other Network/Repricing/Capitated Provider Fees |
| Other Solutions Fees | Customer Service Calls - Medwatch ($7.35 PEPM) | + Add Other Other Solutions Fees |

Each fee card: Fee Name (text label) + $ amount input + "PEPM" unit label.

**ADMIN FEES TOTAL** — live-calculated sum displayed at bottom right (e.g., $105.85)

### Section 4.3 — Requested Configurations

This is the core of Step 4 — the broker builds one or more stop-loss configuration options to request quotes for.

**"+ Add Configuration"** button opens the **Stop Loss Configuration Builder** modal.

#### Stop Loss Configuration Builder Modal:

Info banner: "Configure multiple SSL and ASL combinations to compare rates."

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Specific Stop Loss Level | Dropdown | Yes | e.g., $125,000 |
| Aggregate Stop Loss Corridor | Dropdown | Yes | e.g., 120% |
| Contract Type (SSL & ASL) | Dropdown | Yes | e.g., 12/15, 12/18 |
| SSL Coverages | Dropdown | Yes | e.g., "Medical and Pharmacy" |
| Aggregating Specific | Dropdown | — | Fixed at $0 (No Aggregation) for Level Funded |

**Optional Riders** — checkboxes, applies to both SSL and ASL:
| Rider | Default |
|-------|---------|
| Experience Refund Rider Factor | Checked |
| Renewal Rate Cap Rider Factor (50%) | Checked |
| Specific Terminal Liability Factor | Checked |
| No New Laser Rider Factor | Checked |
| Monthly Accommodation | Checked |

**"▶ Advanced: Separate SSL & ASL Contract Types"** — expandable section for different SSL vs ASL contract types

Modal buttons: **Cancel** (red outline) | **+ Add Configuration** (blue)

#### Requested Configurations Table:

| Column | Description | Example |
|--------|-------------|---------|
| # | Row number | 1, 2 |
| SSL Deductible | Specific deductible amount | $125,000.00 |
| SSL Contract | Contract type (clickable link) | 12/15 |
| ASL Corridor | Aggregate corridor percentage | 120% |
| ASL Contract | Contract type (clickable link) | 12/15 |
| Coverage | What's covered | Medical and Pharmacy |
| Riders | Selected riders as colored chips | Experience Refund Rider Factor, Renewal Rate Cap Rider Factor (50%), Specific Terminal Liability Factor, No New Laser Rider Factor, Monthly Accommodation |
| Actions | Edit (pencil icon), Delete (trash icon) | — |

Multiple configurations can be added to compare different SSL/ASL combinations (e.g., same deductible with 12/15 vs 12/18 contract).

Counter badge: "X configuration(s)" shown next to section header.

**Footer:** Back: Current Medical Plan Design | Save Draft | **Submit** (green button — this is the final action that submits the RFP for underwriting review)

---

## Testing Complexity Matrix

### Step 3 Permutation Summary

The combination of Funding Type × Rate Structure × Tiered/Composite per section creates significant testing complexity:

| Funding Type | Top-Level Choice | Sub-Options per Rate Section | Plan Design |
|-------------|-----------------|------------------------------|-------------|
| Self Funded | All Composite / All By Tier / Mixed | Each section: Tiered vs Composite (for Mixed) | Full Core Plan Design |
| Level Funded | Bundled Monthly / Component Breakdown | If Component: each section Tiered vs Composite | Full Core Plan Design |
| MEWA | Bundled Monthly / Component Breakdown | If Component: each section Tiered vs Composite | Full Core Plan Design |
| PEO | Bundled Monthly / Component Breakdown | If Component: each section Tiered vs Composite | Full Core Plan Design |
| Captive Funded | Bundled Monthly / Component Breakdown | If Component: each section Tiered vs Composite | Full Core Plan Design |
| Fully Insured | None (direct to Premium Rates) | None | Full Core Plan Design |

### Step 4 Key Testing Areas

| Area | Why It's Complex |
|------|-----------------|
| Program selection → TPA/Network/PBM filtering | Changing Program should update available dropdown options |
| Program selection → Admin Fee pre-population | Fees auto-load based on Program + TPA + Network combo; changing any should refresh |
| Medical Plan picker (max 3) | Enforce limit, selection/deselection, chip display and removal |
| Admin Fee CRUD | Add custom fees per category, edit pre-populated amounts, verify total calculation |
| Stop Loss Configuration Builder | All dropdown combinations, rider selection, Advanced SSL/ASL separation |
| Multiple configurations | Add/edit/delete rows, ensure table updates correctly |
| Submit action | Final validation across all 4 steps before submission |
| Self Funded vs Level Funded differences | Aggregating Specific fixed at $0 for Level Funded; other potential differences |

### Key Conditional Behaviors to Test (All Steps)
1. Funding Type in Step 2 drives which variation renders in Step 3
2. Rate Structure / Rate Information choice drives which enrollment and rate sections appear
3. Tier enrollment > 0 determines which tier rows appear in rate sections
4. Tiered/Composite toggle on each section independently changes that section's layout
5. OON toggle adds/removes an entire column of fields
6. $ / % toggle on copay fields changes input type
7. "I don't have this information" checkbox on Monthly Aggregate Factors hides input
8. "Aggregate Carrier is different" checkbox in Step 2 may affect downstream
9. Multiple plans via "+ Add Another Plan Option" — each plan in Step 3 is independent
10. "Renewal information available" checkbox — may show CURRENT + RENEWAL columns
11. Program selection in Step 4 cascades to TPA/Network/PBM options and Admin Fee pre-population
12. Medical plan selection limit (max 3) in Step 4
13. Stop Loss Configuration Builder field dependencies (e.g., Aggregating Specific locked for Level Funded)
14. Submit button validation — should validate completeness across all 4 steps

---

## Platform Navigation Context

**Left sidebar:**
- Request For Proposal (main)
- Clients
- Implementation

**Top-right:**
- Notification bell (with badge count)
- User avatar + name (e.g., "Broker Testing")
- Logout at bottom of sidebar

**User roles:** Broker, Underwriter, Carrier (each sees different views of the RFP)
