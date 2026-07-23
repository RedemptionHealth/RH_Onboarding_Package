# Redemption Health — Project Summary
**Last Updated:** March 7, 2026  
**Purpose:** Running reference of all design decisions, architectural choices, mockups, and tickets produced across all sessions. Upload to project files to restore full context.

---

## Outputs Produced

| File | Type | Description |
|------|------|-------------|
| `company-list-v2.html` | Mockup | Company management list view |
| `company-detail-broker-mgu.html` | Mockup | Company detail — Broker & MGU view |
| `company-detail-ga.html` | Mockup | Company detail — GA view |
| `company-add.html` | Mockup | Add new company form |
| `invite-user.html` | Mockup | Invite a New User form |
| `user-management.html` | Mockup | User Management page (Users + Invitations tabs) |
| `rfp-list-context-bar.html` | Mockup | RFP List — Broker View |
| `rfp-list-underwriter.html` | Mockup | RFP List — Underwriter View |
| `RH-CompanyManagement-Tickets.docx` | JIRA Tickets | Company management tickets |
| `RH-INV-001-Invite-User.docx` | JIRA Ticket | RH-156 — Invite a New User |
| `RH-USR-001-User-Management.docx` | JIRA Ticket | RH-153 — User Management |
| `RH-RFP-List-Tickets.docx` | JIRA Tickets | RH-154 — RFP List (Broker + Underwriter) |
| `RH-Implementation-Guide.docx` | Reference Doc | RH-155 — Platform Implementation Guide |

---

## JIRA Ticket Index

| Ticket | Link | Description |
|--------|------|-------------|
| RH-155 | https://redemption-health.atlassian.net/browse/RH-155 | Platform Implementation Guide |
| RH-156 | https://redemption-health.atlassian.net/browse/RH-156 | Invite a New User (RH-INV-001) |
| RH-153 | https://redemption-health.atlassian.net/browse/RH-153 | User Management (RH-USR-001) |
| RH-154 | https://redemption-health.atlassian.net/browse/RH-154 | RFP List — Underwriter View (RH-UW-001) |

**Recommended build order: RH-156 → RH-153 → RH-154**  
Reason: INV-001 defines the privilege data model. USR-001 reads and edits it. RFP List consumes it at runtime.

---

## Architectural Decisions

### Company Model
- **Three company types:** Broker, GA, MGU/Carrier
- Company type is set at creation and is **immutable**
- Redemption Health itself is the GA company

### Role Model
| Company Type | Available Roles |
|---|---|
| Broker | Broker |
| GA | Broker, Underwriter |
| MGU/Carrier | Carrier |

- Role is also **immutable** after account creation
- GA is the only company type that supports both Broker and Underwriter roles

### GA ↔ Broker Relationship
- Many-to-many
- GA maintains a managed broker list
- GA users can see and act on RFPs across all managed broker companies

---

## Access Level Model

### Broker & Carrier — Single Access Level
| Level | Scope |
|---|---|
| Company | All data within their company |
| Location | Data within their assigned location(s) only |
| Individual | Only data they personally created |

- Carrier role: **Company and Location only** — Individual is not available
- Individual access: Carrier role explicitly excluded

### Underwriter — Dual Independent Access Levels
Underwriters have **two separate** access level settings:

| Setting | Controls | Options |
|---|---|---|
| Draft Access | Which draft RFPs they can see | Company, Location, Individual |
| Submitted Quote Access | Which submitted RFPs they can see | Company, Location only (no Individual) |

- Both settings are configured independently — they do not need to match
- Individual does not apply to submitted quotes

### Location Scope
- When set to Location, user must be assigned one or more specific locations
- Location list drawn from locations registered under their company
- Location assignment lives inside the Edit Privileges flow
- If Location access + no locations assigned → user sees nothing; admin UI should surface a warning

---

## Privilege Model

Privileges are additive capabilities on top of role and access level.

| Privilege | Available To | GA Only? | What It Unlocks |
|---|---|---|---|
| Company Admin | All roles | No | Invite users, reset passwords, deactivate users within their company scope |
| Create RFP | Broker, Underwriter | Yes (GA company only) | Can initiate new RFPs; without it, user can view but not create |
| Claim Quote | Underwriter only | No | All Quotes tab becomes visible; can pull unassigned submitted RFPs and self-assign |
| Assign to Underwriter | Underwriter only | No | Can assign/reassign any submitted RFP to another underwriter; requires Claim Quote |

### Claim Quote + Assign to Underwriter Bundle
- These two are presented as a **default bundle** — both pre-checked when granting either
- Assign to Underwriter **requires** Claim Quote to also be enabled
- Admin can uncheck Assign independently (underwriter claims for themselves only)
- If Claim Quote is turned off while Assign is on → Assign is **automatically disabled**
- This logic must be built once as a **shared utility** — used in both INV-001 and USR-001

---

## Invite User Form (RH-INV-001 / RH-156)

### Who Can Invite
- **Super Admin:** Full company picker. Sees all company types, all roles
- **Company Admin:** Company pre-filled and locked. Scope limited to own company

### Progressive Field Reveal
Fields appear in sequence — each selection gates the next:
1. Company → 2. Role → 3. Invitation Type (Carrier only, Super Admin only) → 4. Access Level → 5. Privileges → 6. Contact Details → 7. Message

### Carrier Special Cases
| Context | Behavior |
|---|---|
| Super Admin + Shared Inbox | Access Level + Privileges hidden; no platform account created |
| Super Admin + Individual | Access Level shown locked at Company (carrier admin can adjust post-registration) |
| Company Admin | Invitation Type toggle not shown; Access Level open with Company + Location |

### Invitation Preview Modal
- Opens on "Send Invitation" click — invite is **not sent** until "Confirm & Send"
- Shows full email preview: From/To/Subject, greeting, detail block (Company, Role, Access, Privileges), optional message, CTA button
- "Back to Edit" returns to form without sending
- Shared Inbox path: detail block replaced with forwarding-only notice

---

## User Management Page (RH-USR-001 / RH-153)

### Page Structure
- Replaces "Invitation & Requests" in the sidebar nav
- "Send Invitation" button always visible in header regardless of active tab
- **Two tabs:** Users (default) | Invitations

### Users Tab — Table Columns
| Column | Notes |
|---|---|
| Name / Email | |
| Company | Super Admin only — hidden for Company Admin |
| Role | |
| Access Level | Underwriter rows show two lines: Draft Access + Submitted Quote Access |
| Locations | Chips — first two shown, "+N more" on hover |
| Privileges | Chips: Company Admin (amber), Create RFP (green), Claim Quote (light blue), Assign to Underwriter (light purple). Dash if none |
| Status | |
| Actions | Edit Privileges, Reset Password, Deactivate User |

### Edit Privileges Slide-Over
- 520px wide, opens from right, pre-populated with current settings
- **Three sections:**
  1. **Access Level** — single dropdown for Broker/Carrier; two independent dropdowns for Underwriter (Draft + Submitted). Location selection expands multi-select list
  2. **Privileges** — toggle cards. Company Admin (all roles), Create RFP (GA only), Claim Quote + Assign bundle (Underwriter only)
  3. **Change History** — chronological audit trail with actor and timestamp
- **Two-step save:** Review & Save → confirmation modal listing all changes → Confirm & Save → success toast
- "Back to Edit" at confirmation modal returns to panel without saving

### Row Actions
| Action | Behavior |
|---|---|
| Reset Password | Confirmation modal → sends reset email to user's address |
| Deactivate User | Confirmation modal warning immediate effect → user remains visible, filterable by status |

### Invitations Tab
- Stats bar: Total Sent, Pending, Accepted, Expired/Revoked
- Row actions contextual by status: Pending → Resend + Revoke; Expired → Resend only; Accepted/Revoked → no actions
- Resend: confirmation modal, expiry resets to 7 days from now
- Revoke: confirmation modal, link invalidated immediately, cannot be undone

### Super Admin vs Company Admin
| Behaviour | Super Admin | Company Admin |
|---|---|---|
| Company filter | Visible on both tabs | Hidden |
| Company column | Visible | Hidden |
| Data scope | All companies platform-wide | Own company only |

---

## RFP List — Broker View

### Tabs
| Tab | Who Sees It | What It Shows |
|---|---|---|
| All Drafts / My Drafts | All brokers | Drafts scoped by access level. Labeled "My Drafts" for Individual access |
| My Quotes | Company & Location only | Submitted RFPs created by logged-in broker. Hidden at Individual level |
| All Quotes | All access levels | All submitted RFPs within broker's access scope |

### GA Context Selector
- GA users see a "Create RFP as" context selector in the header
- Allows creating an RFP on behalf of a managed broker company or as Redemption Health (GA)

### Filters
- Status, Effective Date, Group Size, Company (GA pinned at top, broker companies below), Location
- AND logic. Applied filters render as removable tags below filter bar
- Quick filter cards: Under Review, Declined, Awaiting Carrier Quotes, Rates Available, Ready for Decision, Unread Messages, Action Required, Overdue
- Counts are reactive — update on tab switch, company filter change, location filter change

---

## RFP List — Underwriter View (RH-UW-001 / RH-154)

### Default Behavior
- Default tab on page load: **My Quotes**
- Drafts intentionally separated — underwriters don't routinely create/manage drafts

### Tabs
| Tab | Who Sees It | What It Shows |
|---|---|---|
| All Drafts / My Drafts | All underwriters | Draft RFPs scoped by Draft Access Level |
| My Quotes | All underwriters | Submitted RFPs assigned to the logged-in underwriter. Default tab |
| All Quotes | Underwriters with Claim Quote or Assign to Underwriter privilege **only** | All submitted RFPs within Submitted Access Level scope, including unassigned |

- All Quotes tab is **hidden** for underwriters without Claim Quote or Assign to Underwriter
- If privilege is removed while user is on All Quotes → system falls back to My Quotes

### Create on Behalf Button
- Shown only when Create RFP privilege is enabled
- Active and clickable on Drafts tab only — disabled (greyed) on My Quotes and All Quotes with tooltip explaining why
- Modal: GA pinned at top of company list, broker companies below. Broker Contact optional

### Claim This Quote Flow
- Unassigned RFPs in All Quotes show "Claim This Quote" button (Claim Quote privilege only)
- Clicking assigns RFP to logged-in underwriter and moves it to My Quotes

### Assign / Reassign Flow
- "Assign" button: on unassigned All Quotes rows (Assign to Underwriter privilege)
- "Reassign" button: on My Quotes rows (Assign to Underwriter privilege)
- Both open the assignment modal:

| Field | Behavior |
|---|---|
| Reassign To | Dropdown of available underwriters. Required |
| Priority Level | Auto-suggested, editable |
| Due Date | Auto-calculated (3 business days from submission), labelled "Auto-calculated" until changed |
| Reason | Optional free-text for audit |

- After assigning to another underwriter → removed from current user's My Quotes, remains in All Quotes

### Demo Controls (in mockup)
Collapsible panel. Three privilege toggles (Create RFP, Claim Quote, Assign to UW), Draft Access selector, Submitted Access selector, and scenario shortcuts.

**Key scenarios:**
- Default — My Quotes only, no privileges
- Claim Quote only → opens All Quotes, shows Claim This Quote on unassigned rows
- Claim + Assign bundle → opens All Quotes, shows both Claim and Assign buttons; Reassign on My Quotes rows
- Individual drafts / Company submitted
- Location drafts / Location submitted
- Drafts tab + Create RFP on
- Open Create on Behalf modal
- Apply Company filter

---

## Implementation Guide Structure (RH-155)

10 sections in build order. Each depends on the one before it.

1. **Roles & Company Types** — type/role immutability, GA's special position
2. **Access Levels** — single vs dual, Location scope requirements
3. **Privileges** — all four, bundle behavior, dependency rules
4. **Company & User Relationships** — GA/Broker many-to-many, email uniqueness (one email = one company)
5. **Invitation Flow** — progressive fields, carrier paths, 7-day expiry lifecycle
6. **User Management** — Edit Privileges slide-over, audit trail, two-step save
7. **RFP Access — Broker View** — access level enforcement, GA context selector, tab label logic
8. **RFP Access — Underwriter View** — My Quotes/All Quotes visibility, Claim/Assign flows, assignment modal
9. **Carrier View** ⚠️ — directional, pending review, subject to revision
10. **Cross-Cutting Rules** — Super Admin bypasses all scoping, audit trail requirements, immediate effect on access changes

---

## Known Bugs Fixed

| File | Bug | Fix |
|---|---|---|
| `rfp-list-underwriter.html` | Claim Quote and Claim+Assign scenarios not working | `demo()` function referenced removed `hasPrivilege` variable. Rewrote all scenario cases with `resetPrivs()` helper |
| `rfp-list-underwriter.html` | "Claim This Quote" button not showing on All Quotes unassigned rows | Buttons missing `style="display:none"` initial state; `updatePrivileges()` logic not targeting correct class names |
| `rfp-list-underwriter.html` | Reassign and Assign buttons rendering as unstyled browser defaults | CSS defined for old `.btn-assign-uw` class only. New classes `.btn-reassign-uw` and `.btn-assign-uw-unassigned` had no styles |
| `user-management.html` | `addEventListener` on slideover firing before element existed in DOM | Wrapped in `DOMContentLoaded` |

---

## Pending / Not Yet Designed

- Carrier View detailed spec (Section 9 of implementation guide is directional only)
- Quoting Wizard flow UI design
- Backend/API design (implementation guide is behavioural, not schema)
- Reactivating a deactivated user (out of scope for current release)
- Bulk user actions (out of scope for current release)
