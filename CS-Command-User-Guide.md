# CS Command — Complete User Guide
### Version: March 2026 | Live at: app-yashal-3849s-projects.vercel.app

---

## Meet Sarah Chen — Your Guide Through CS Command

**Sarah Chen** is a Customer Success Manager at Saleshandy. She manages a portfolio of 22 accounts — 6 Tier 1 (T1, enterprise), 10 Tier 2 (mid-market), and 6 Tier 3 (SMB). Her largest account is **Vestwell Holdings Inc.**, a T1 Financial Services company on the Outreach Scale Plus Yearly plan ($1,668 MRR, $20,019 ARR), managed for Anthony Petrucelli, the account owner.

Sarah opens CS Command every morning at 9:00 AM. This guide walks through exactly what she does, why she does it, and how every feature works — end to end.

---

## Table of Contents

1. [The Sidebar — Sarah's Navigation Map](#1-the-sidebar--sarahs-navigation-map)
2. [Home Dashboard](#2-home-dashboard)
3. [Accounts — Sarah's Book of Business](#3-accounts--sarahs-book-of-business)
4. [Account 360 — Vestwell Holdings Deep Dive](#4-account-360--vestwell-holdings-deep-dive)
5. [Alerts & Actions (CTAs)](#5-alerts--actions-ctas)
6. [Success Plan + Milestones & Tasks](#6-success-plan--milestones--tasks)
7. [Playbooks](#7-playbooks)
8. [Portfolio Group](#8-portfolio-group)
   - [Health Dashboard](#81-health-dashboard)
   - [Journeys — Account Lifecycle](#82-journeys--account-lifecycle)
   - [Adoption](#83-adoption)
   - [Risk Intel](#84-risk-intel)
   - [QBRs](#85-qbrs)
   - [Surveys](#86-surveys)
   - [Voice of Customer](#87-voice-of-customer)
   - [Pulse Feed](#88-pulse-feed)
9. [Deals Group](#9-deals-group)
   - [Renewals](#91-renewals)
   - [Expansion (CSQL)](#92-expansion-csql)
10. [Analytics Group](#10-analytics-group)
    - [Reports](#101-reports)
    - [My Scorecard](#102-my-scorecard)
    - [Team View](#103-team-view)
    - [Revenue Metrics](#104-revenue-metrics)
    - [NPS & CSAT](#105-nps--csat)
11. [Automation Group](#11-automation-group)
    - [Playbooks (Templates)](#111-playbook-templates)
    - [Scorecards](#112-scorecards)
    - [Rules](#113-rules)
    - [Templates (Email & Activity)](#114-templates)
12. [Operations Group](#12-operations-group)
    - [Segments](#121-segments)
    - [Handovers](#122-handovers)
    - [CS Ops](#123-cs-ops)
13. [Contacts](#13-contacts)
14. [CTA Board — Global View](#14-cta-board--global-view)
15. [Notifications](#15-notifications)
16. [Settings](#16-settings)
17. [AI Features — How Sarah Gets Leverage](#17-ai-features--how-sarah-gets-leverage)
18. [Integrations](#18-integrations)
19. [API & Developer Access](#19-api--developer-access)
20. [Team & Access Control](#20-team--access-control)
21. [Sarah's Day 1 Checklist](#21-sarahs-day-1-checklist)

---

## 1. The Sidebar — Sarah's Navigation Map

**Type:** Navigation / Global Shell
**Use Case:** Organise the tool so Sarah's most-used workflows are always one click away, without a flat list of 20 items overwhelming her every morning.

The sidebar groups features into logical clusters that mirror how a CSM actually thinks:

```
Home                     ← Morning dashboard
Accounts                 ← Her full portfolio
Contacts                 ← All people she works with
CTA Board                ← All open action items across all accounts

Deals ▾                  ← Revenue-related workflows
  Renewals
  Expansion (CSQL)

Portfolio ▾              ← Customer success health & lifecycle
  Health
  Journeys
  Adoption
  Risk Intel
  QBRs
  Success Plans
  Surveys
  Voice of Customer
  Pulse

Analytics ▾              ← Measurement & reporting
  Reports
  My Scorecard
  Team View
  Revenue Metrics
  NPS & CSAT

Automation ▾             ← Repeatable CS processes
  Playbooks
  Scorecards
  Rules
  Templates

Operations ▾             ← Behind-the-scenes CS work
  Segments
  Handovers
  CS Ops

Notifications
Settings
```

**Why this structure matters:** A flat sidebar with 20 items is cognitive overhead. Sarah doesn't want to scan a wall of links — she wants to open Deals when she's doing renewal prep, and Portfolio when she's doing her morning health review. The groups collapse and expand, and the active group auto-expands when she navigates to a page inside it.

**What "collapsible" means:** Sarah can click the **Deals** group header to collapse it when she's working on health reviews and doesn't need renewal data in her peripheral vision. The active page's group is always open.

---

## 2. Home Dashboard

**Type:** Operational Dashboard
**Use Case:** Morning briefing — see what's on fire before opening a single account.

**URL:** `/`

Sarah's first stop every morning. The Home dashboard shows:

- **Open P0/P1 CTAs across all accounts** — anything red that needs action today
- **Renewal countdown** — accounts renewing in the next 30 days
- **Health alerts** — accounts that dropped below 40 score overnight
- **Recent activity feed** — what happened across her portfolio in the last 24 hours
- **My stats** — activities logged this week, CTAs closed, accounts checked

**Sarah's morning routine using Home:**
> "I open CS Command and look at the P0 CTA block. If Vestwell has a P0 — like this morning, it says 'Renewal in 4 days — no CTA exists' — that becomes my first action. I click it and I'm directly in Vestwell's account within 2 clicks."

**What Sarah would NOT want here:** A welcome screen or a tutorial. This is a working tool, not a dashboard for executives. Everything on Home leads directly to action.

---

## 3. Accounts — Sarah's Book of Business

**Type:** Master List / Portfolio View
**Use Case:** Full view of all accounts — filter, sort, search, and identify who needs attention.

**URL:** `/accounts`

### What Sarah Sees

The accounts table shows every account in the system with key metrics in columns:

| Column | What It Shows | Why It Matters |
|--------|---------------|----------------|
| Name | Account name + tier badge (T1/T2/T3) | T1s get priority attention |
| Plan | Subscription plan (truncates with tooltip on hover) | Tells Sarah what tier of service they're on |
| MRR / ARR | Monthly and annual revenue | Revenue context for prioritising |
| Health | Color-coded score + trend arrow | At-a-glance risk signal |
| Stage | Lifecycle stage (Onboarding, Retention, etc.) | Where in the journey are they? |
| Renewal | Days until renewal | Anything < 30 days is red |
| CSM | Who owns the account | Sarah filters to her name only |
| Open CTAs | Count of open action items | Non-zero = needs attention |

### Filters Sarah Uses Every Morning

1. **CSM filter → "Sarah Chen"** — shows only her 22 accounts
2. **Tier filter → T1** — reviews her 6 enterprise accounts first (most at-risk / highest value)
3. **Sort by Health Score ascending** — worst health accounts at top
4. **Sort by Renewal ascending** — soonest renewals first

### Vestwell Holdings Inc. in the List

Sarah spots Vestwell in her filtered list:
- **Health:** 70 / Healthy
- **Renewal:** 4 days (shown in RED because < 30 days)
- **Open CTAs:** 0 (this is the problem — no renewal CTA yet)
- **Plan:** Outreach Scale Plus (500k prospects | 500k emails/mo) Yearly

The renewal being 4 days away with 0 open CTAs is an immediate red flag. Sarah clicks Vestwell to open the Account 360.

### CSV Export

Sarah can click **"Export"** at the top right of the accounts table to download all currently-filtered accounts as a CSV. Useful for building reports in Google Sheets or sharing with her manager.

---

## 4. Account 360 — Vestwell Holdings Deep Dive

**Type:** Single-Account Workspace
**Use Case:** Everything about one customer in one place — no tab-switching between tools.

**URL:** `/accounts/[id]`

The Account 360 is the heart of CS Command. Sarah spends ~60% of her time here. Every customer has one.

### The Header — Always Visible

Regardless of which tab Sarah is on, the header stays pinned at the top:

```
[V] Vestwell Holdings Inc.   T1   Outreach Scale Plus Yearly
· annual
@ https://vestwell.com  📍 United States  CSM: Anthony Petrucelli  Stage: Retention  View Timeline →

$1,668 MRR   $20,019 ARR   4d Renewal (RED)   70 Healthy →   [Edit Account]
```

- **4d Renewal in red** — Sarah sees it immediately. 4 days left.
- **70 Healthy** — health badge with trend arrow (stable in Vestwell's case)
- **CSM field** — here it shows Anthony Petrucelli as the account owner (not Sarah, she's the CS point of contact)

### Risk Alert Banner — Automatic, No Action Required

Below the header, a red/orange/amber banner appears automatically based on live signals:

```
⚠ 3 Risk Alerts Detected   [1 CRITICAL]  [1 HIGH]  [1 MEDIUM]  ˄

┌──────────────────────────────────────────────────────────────────┐
│ 🔴 Renewal in 4 days   [CRITICAL]                                │
│ Renewal date: March 28, 2026. No renewal CTA exists.            │
│ ⚡ Create a renewal CTA and begin negotiation                     │
│ [+ Create Renewal CTA]   [📋 Create Renewal Task]               │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│ 🟠 No activity logged in 14+ days   [HIGH]                       │
│ This account has had no recorded touchpoints in the past 2 weeks │
│ ⚡ Log an activity or schedule a check-in call                    │
│ [+ Create Check-in CTA]   [📋 Create Check-in Task]             │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│ 🟡 Low seat utilization (0%)   [MEDIUM]                          │
│ Only 0 of 326 seats are being used.                              │
│ ⚡ Schedule an adoption/training call to drive seat activation    │
│ [+ Create Adoption CTA]   [📋 Create Adoption Task]             │
└──────────────────────────────────────────────────────────────────┘
```

**What the action buttons do:**

- **"Create Renewal CTA"** — one click. No modal, no form. Instantly creates a P0 CTA titled `[RENEWAL] Renewal in 4 days` with type=renewal, priority=P0, notes pre-filled with the alert description. Button shows a spinner, then "Created ✓" in green.
- **"Create Renewal Task"** — one click. Creates a milestone in the account's task list: "Prepare renewal proposal and begin negotiation" with a due date 3 days from now.

Sarah clicks **"Create Renewal CTA"** — done. That's her first action of the morning completed in 2 seconds.

**Why these alerts are automatic:**

The risk engine (`/api/v1/accounts/[id]/risk-alerts`) runs on every page load and checks:

| Signal | Threshold | Severity |
|--------|-----------|----------|
| No activity | 14+ days | HIGH |
| Health score | ≤ 20 | CRITICAL |
| Health score | ≤ 40 | HIGH |
| Health trending down | score < 65 | MEDIUM |
| Renewal | ≤ 14 days, no CTA | CRITICAL |
| Renewal | ≤ 30 days, no CTA | HIGH |
| Renewal | ≤ 60 days, no CTA | MEDIUM |
| Seat utilization | < 50% | MEDIUM |
| Open P0/P1 CTAs | ≥ 2 | HIGH |
| Overdue tasks | ≥ 1 | MEDIUM |

### The Tab Bar

Below the risk banner is the tab bar. Clicking a tab does NOT navigate to a new URL — it's a client-side switch with no page reload.

| Tab | Label | What's Here |
|-----|-------|-------------|
| Overview | Overview | Health snapshot, open CTAs, activity feed, AI summary, renewal forecast |
| Alerts & Actions | CTAs | All calls-to-action with priority, status, notes, CRUD |
| Success Plan | Success Plan | AI-generated plan + goals + milestones & tasks |
| Playbook | Playbook | Active playbooks for this account |
| Intercom | Intercom | Intercom conversation history + log new ones |
| Calls & Meetings | Calls & Meetings | Call transcripts, meeting notes, file uploads |
| QBRs | QBRs | QBR session notes and history |
| Emails | Emails | Email thread logs |
| Contacts | Contacts 2 | People at Vestwell — David Frank, Anthony Petrucelli |
| Deals | Deals | Renewals + expansion deals for this account |
| Handovers | Handovers | CSM transition documents |
| NPS / CSAT | NPS / CSAT | NPS scores and CSAT feedback |

**The badge on "Success Plan"** shows the count of pending milestones/tasks. If Vestwell has 3 overdue tasks, Sarah sees "Success Plan (3)" in the tab — she knows to go there.

### Overview Tab — Sarah's Pulse Check

The overview is Sarah's 30-second account briefing:

**Left column:**
- Open CTAs (with P0/P1 highlighted in red)
- Activity feed — last 5 interactions (call, email, Intercom, etc.)
- "Upcoming Tasks" — pending milestones (click "Manage →" to go to Success Plan tab)

**Right column:**
- Renewal forecast score (weighted: health 40%, activity 30%, seat utilization 20%, renewal proximity 10%)
- Health breakdown (score per dimension)
- Account details (plan, seats, billing cycle, industry, use case)
- AI-generated account summary (click "Generate" to call Claude)

**For Vestwell specifically, Sarah sees:**
- Open CTAs: 1 (the renewal CTA she just created)
- Activity feed: empty (no activities yet — hence the HIGH alert)
- Renewal forecast: 45/100 (poor — because of upcoming renewal + zero activity + 0% seat util)
- Seats: 0 / 326 (0% utilization — major risk)

---

## 5. Alerts & Actions (CTAs)

**Type:** Reactive Action Management
**Use Case:** Track every time-sensitive action Sarah needs to take for a specific account. Signal-triggered, short-lived, prioritized.

**Why "Alerts & Actions" not just "Tasks":** CTAs are reactive — something happened (or failed to happen) and Sarah must act. They're not planned steps like "prepare QBR deck." They're signals with urgency attached.

### Priority System

| Priority | Color | Meaning | Response Time |
|----------|-------|---------|---------------|
| P0 | 🔴 Red | Critical. Same-day. Churn risk or imminent deadline. | Today |
| P1 | 🟠 Orange | High. This week. Customer is waiting or risk is rising. | 3 days |
| P2 | ⚪ Gray | Normal. This sprint. Scheduled follow-up. | 2 weeks |
| P3 | 💤 Light | Low. Whenever. Nice-to-have actions. | Whenever |

### CTA Types

- **Renewal** — renewal conversation, negotiation, contract prep
- **Risk** — churn risk intervention, executive escalation
- **Expansion** — CSQL qualification, upsell conversation
- **EBR** — executive business review scheduling and prep
- **Onboarding** — new customer setup tasks
- **Engagement** — check-in call, no recent activity
- **Adoption** — training call, feature adoption push
- **Health** — health score intervention
- **Custom** — anything else

### Sarah's CTA for Vestwell (after clicking the alert button)

```
Title:     [RENEWAL] Renewal in 4 days
Type:      renewal
Priority:  P0
Status:    Open
Due Date:  March 25, 2026
CSM:       Anthony Petrucelli
Notes:     Renewal date: March 28, 2026. No renewal CTA exists. Create a renewal CTA
           and begin negotiation.
```

Sarah now opens this CTA and adds her own notes: "Called David Frank — left voicemail. Will email Anthony Petrucelli today with renewal proposal." She changes status to "In Progress."

### Global CTA Board

From the sidebar → **CTA Board**, Sarah sees ALL open CTAs across ALL accounts in one table. This is her "what do I work on today?" view, sorted by priority.

She filters by CSM = "Sarah Chen" and Priority = P0/P1. Every red or orange row needs attention this week.

---

## 6. Success Plan + Milestones & Tasks

**Type:** Proactive Success Management
**Use Case:** Plan the next 90 days with the customer. Track execution milestones. Link tasks to specific goals.

**Why in the same tab:** Success plans without execution tracking are just documents. Tasks without goals are just checklists. Together, they form a complete view of "where are we trying to go" + "what are we doing to get there."

### Success Plan

The success plan is a structured 90-day document with:

- **Goals** — 2–5 high-level outcomes (e.g., "Increase seat utilization from 0% to 70%")
- **KPIs** — measurable targets per goal (baseline → current → target, with a progress bar)
- **Checkpoints** — specific milestones within each goal
- **Notes** — free-text plan notes

**For Vestwell, the AI generates a suggested plan based on account signals:**

> **Goal 1: Drive seat activation and adoption**
> *0% seat utilization is the most critical risk. 326 seats are paid for but none are active.*
> KPI: Seat utilization ≥ 70% by June 2026
> Checkpoints: ✓ Schedule training call, ✓ Identify power users, ○ Run first training session, ○ Measure activation 30 days post-training

> **Goal 2: Secure Q1 2026 renewal**
> *Renewal is 4 days away with no active negotiation.*
> KPI: Renewal signed by March 28, 2026
> Checkpoints: ✓ Send renewal proposal, ○ Get sign-off from Anthony Petrucelli, ○ Process payment

Sarah clicks **"Use This Plan"** — it pre-fills the Success Plan editor with the AI's suggested goals. She edits the renewal goal since the renewal is imminent.

**When a plan already exists:** The AI suggested plan appears at the bottom as a compact "enhancement" card — "Based on new signals, we suggest adding this goal." Sarah can append individual goals with one click.

### Milestones & Tasks

Below the success plan, the "Milestones & Tasks" section shows:

- **Pending tasks** (default view): sorted by due date, overdue in red
- **Completed tasks**: collapsed section below

**What Sarah can do:**
- Add a task: name, type, due date, owner, notes
- Click the checkbox to complete it
- Delete tasks that are no longer relevant

**For Vestwell, tasks created from the risk alerts:**
- "Prepare renewal proposal and begin negotiation" — due March 24, 2026 (OVERDUE in red)
- "Schedule adoption training call to drive seat activation" — due March 27, 2026

**The difference between Tasks and CTAs:**

| | CTAs (Alerts & Actions) | Tasks (Milestones & Tasks) |
|--|------------------------|---------------------------|
| **Created by** | Risk engine (auto) or CSM (manual) | CSM manually or AI suggestion |
| **Tied to** | A specific signal or event | A goal in the success plan |
| **Lifecycle** | Open → In Progress → Closed | Pending → Complete |
| **Urgency** | P0–P3 priority | Due date based |
| **Example** | "Renewal in 4 days — P0" | "Prepare onboarding materials — due April 5" |

---

## 7. Playbooks

**Type:** Structured Workflow Execution
**Use Case:** Run a repeatable, phase-based CS process for an account. Not a checklist — a guided journey with context, assets, and outcome tracking.

**URL:** `/playbooks`

Playbooks are CS Command's operational backbone, built on Wayne McCulloch's Seven Pillars framework.

### The Two Layers

**Template** — the master definition. Built once, reused across all accounts.
**Instance** — a live copy of a template assigned to a specific account. Has its own step-state, due dates, and progress.

Sarah has an Onboarding template and a Retention template. She creates instances per account.

### Pre-built Templates

| Template | Category | When to Use | # Steps | Duration |
|----------|----------|------------|---------|----------|
| Enterprise Onboarding (T1) | Onboarding | New T1 customer, first 45 days | 12 | 45 days |
| SMB Onboarding (T2/T3) | Onboarding | New T2/T3 customer | 8 | 30 days |
| Churn Recovery | Retention | Health < 30 or explicit churn signal | 7 | 30 days |
| Renewal Management (T1) | Renewal | T1 renewal within 90 days | 9 | 90 days |
| Expansion / CSQL Qualification | Expansion | Identified expansion signal | 6 | Ongoing |
| Champion Departure Response | Risk | Key contact leaves | 5 | 21 days |
| Quarterly Business Review | QBR | Pre-QBR preparation | 7 | 14 days |
| Customer Advocacy & Reference | Advocacy | NPS ≥ 9, strong ROI story | 5 | Ongoing |

### Sarah Assigns the Renewal Playbook to Vestwell

**Situation:** Vestwell renews in 4 days. Sarah needs the Renewal Management playbook running.

1. Click **Playbooks** in the sidebar → **Assign Playbook**
2. Step 1: Search "Renewal" → select "Renewal Management (T1)"
3. Step 2: Search "Vestwell" → select "Vestwell Holdings Inc."
4. Click **Assign**

CS Command creates a playbook instance and calculates due dates: today's date + days-from-start for each step.

### Inside the Playbook Workspace

Sarah is now in `/playbooks/[instance-id]`:

**Left panel — Step checklist:**
```
✓  1. Review renewal contract and pricing history          [Completed Mar 20]
✓  2. Identify champion and economic buyer                 [Completed Mar 21]
○  3. Prepare renewal proposal with value summary          [Due: Mar 24 — OVERDUE 🔴]
○  4. Share proposal with champion (David Frank)           [Due: Mar 25]
○  5. Schedule call with economic buyer (Anthony P.)       [Due: Mar 26]
○  6. Handle objections and negotiate                      [Due: Mar 27]
○  7. Close renewal and process payment                    [Due: Mar 28]
```

**Right panel — Account sidebar:**
- Quick account stats (MRR, health, renewal date)
- Recent activities from this account
- A notes area for playbook-level notes

**What Sarah does:**
- Checks off step 3 ("Proposal sent via email") and adds a note: "Sent renewal proposal to David Frank at $10,254. Awaiting confirmation."
- The progress bar updates: 3/9 steps (33%)
- The due date for step 4 turns amber (≤ 7 days)

### Step Types

Each step in a playbook has a type that tells Sarah what kind of action it is:

| Type | Icon | Example |
|------|------|---------|
| Call | 📞 | "Schedule kick-off call with champion" |
| Email | ✉️ | "Send onboarding checklist email" |
| Review | 👁️ | "Review health dashboard and activity data" |
| Task | ✓ | "Update account stage to Retention" |
| Document | 📄 | "Prepare renewal proposal" |
| Meeting | 🗓️ | "Run QBR with exec sponsor" |
| Training | 🎓 | "Deliver product training session" |
| Survey | 📊 | "Send NPS survey" |
| Analysis | 📈 | "Pull usage metrics and seat utilization report" |

---

## 8. Portfolio Group

The Portfolio group in the sidebar covers everything related to understanding the health and lifecycle of Sarah's accounts. These are not reactive (that's CTAs) — they're the proactive, strategic view of her portfolio.

---

### 8.1 Health Dashboard

**Type:** Aggregated Portfolio Health View
**Use Case:** At a glance, how healthy is the entire portfolio? Who is at risk? Where is the CSM doing well?

**URL:** `/health`

**What Sarah sees:**

**Health distribution bar** — a visual breakdown of all accounts across score bands:
```
0–20:  ▓▓ 2 accounts (Critical)
21–40: ▓▓▓ 3 accounts (At Risk)
41–60: ▓▓▓▓▓ 5 accounts (Needs Attention)
61–80: ▓▓▓▓▓▓▓▓▓▓ 10 accounts (Healthy)
81+:   ▓▓ 2 accounts (Excellent)
```

**At-risk accounts list** — every account with health < 40 or churn risk = High/Critical, with direct links.

**Health trends** — which accounts improved and which declined since last week.

**By CSM breakdown** — average health score per CSM. Sarah's manager uses this to identify who needs coaching.

**For Sarah personally:** She sorts by "declined" to see which accounts are getting worse. If Vestwell was trending down (health going from 75 → 70 → 65), she'd see it here before it became a crisis.

**How health score works:**
- 0–100 integer stored per account
- Updated manually via the Edit modal or automatically via integrations
- `healthTrend` field: `up` (improved), `down` (declined), `stable`
- Every change saves a snapshot to `health_snapshots` table — this is how trends are computed

---

### 8.2 Journeys — Account Lifecycle

**Type:** Lifecycle Stage Management
**Use Case:** Track where every account is in the customer journey. Identify accounts stuck in a stage too long.

**URL:** `/journeys`

**Lifecycle stages:**
```
Lead → Onboarding → Handoff → Adoption → Retention → Expansion → Advocacy → Churned
```

**Two views:**

**Kanban view** — columns per stage, account cards showing health score, CSM, MRR. Sarah drags Vestwell from "Onboarding" to "Retention" when the onboarding phase is complete.

**List view** — sortable table, same data, better for large portfolios.

**What "stuck" means:** CS Command calculates the expected days per stage. If Vestwell has been in "Onboarding" for 60 days (expected: 45), it shows a 🔴 "Stuck" badge. Sarah gets an alert to investigate.

**Stage thresholds:**
| Stage | Expected Duration |
|-------|-------------------|
| Onboarding | 45 days |
| Handoff | 14 days |
| Adoption | 90 days |
| Retention | 180 days |
| Expansion | 60 days |

**Early-stage risk alert:** A red banner on the Journeys page shows any Onboarding or Handoff accounts with health < 50. These are new customers already struggling — highest churn risk.

**For Vestwell:** Stage is "Retention" (correct — they've been a customer for 12 months). Health is 70 (acceptable for Retention). Not stuck.

---

### 8.3 Adoption

**Type:** Feature and Seat Utilization Tracking
**Use Case:** Are customers actually using what they're paying for? Seat utilization drives expansion and renewal.

**URL:** `/adoption`

**What Sarah sees:**

- **Seat utilization across portfolio** — bar chart of seats used vs. seats purchased per account
- **Underutilized accounts** — list sorted by utilization %, lowest first
- **Feature adoption signals** — accounts that have not used key features in 30+ days

**Vestwell in Adoption view:** 0 of 326 seats active (0%). This is the most critical adoption signal in Sarah's entire portfolio. An account paying for 326 seats but using zero is a churn risk and a massive expansion blocker.

**Sarah's action from Adoption page:** She clicks Vestwell → creates an Adoption CTA: "Schedule training session with David Frank — 326 seats unused, need to drive activation."

---

### 8.4 Risk Intel

**Type:** Churn Risk Intelligence
**Use Case:** A consolidated view of every risk signal across the portfolio — not just health score, but all signals combined.

**URL:** `/risk`

**Risk signals tracked:**
- Health score (< 40 = red)
- Churn risk field (Low / Medium / High / Critical)
- Days without any activity (> 14 days = alert)
- Renewal within 30 days with no active CTA
- Seat utilization < 30%
- NPS score < 6 (detractor)
- Open P0 CTAs

**Risk Intel view shows:**

```
🔴 Critical Risk (2 accounts)
   ├── Vestwell Holdings Inc. — Renewal in 4 days, 0% seat util
   └── TechCorp Ltd — Health: 18, Churn Risk: Critical

🟠 High Risk (3 accounts)
   ├── DataFlow Inc — No activity in 21 days
   ├── StartupXYZ — Health trending down 3 weeks
   └── MediaCo — P0 CTA overdue 5 days

🟡 Medium Risk (5 accounts)
   └── ...
```

Each row has direct links to the account and one-click "Create CTA" or "Create Task" buttons — same as the risk alert banner on the account page.

---

### 8.5 QBRs

**Type:** Executive Business Review Management
**Use Case:** Prepare, run, and archive quarterly business reviews with customers.

**URL:** `/qbrs`

QBRs (Quarterly Business Reviews) are structured meetings where Sarah reviews outcomes with the customer's executive sponsor. For T1 accounts like Vestwell, these happen every quarter.

**What's stored per QBR:**
- Account, date, attendees (internal + customer)
- Agenda items
- Key outcomes reviewed (usage, health, value delivered)
- Action items from the session
- Next QBR date
- Notes (full structured document)

**Sarah's QBR workflow for Vestwell:**

1. Opens **QBRs** → clicks **New QBR**
2. Selects account: Vestwell Holdings Inc.
3. Date: April 15, 2026 (upcoming)
4. Attendees: Sarah Chen (CSM), Anthony Petrucelli (Account Owner), David Frank (Primary Contact)
5. Agenda: seat activation status, renewal review, Q2 goals
6. After the QBR: adds outcomes and action items

**In Account 360 → QBRs tab:** All QBRs for Vestwell are listed here. Sarah can see the history going back to when the account was onboarded.

---

### 8.6 Surveys

**Type:** Structured Customer Feedback Collection
**Use Case:** Collect targeted feedback at key moments in the customer lifecycle (post-onboarding, post-QBR, mid-year check-in).

**URL:** `/surveys`

Surveys are distinct from NPS (which is always the same 0–10 question). Surveys are multi-question, purpose-built forms tied to specific moments.

**Survey types Sarah creates:**

- **Post-Onboarding Survey** (sent at 30 days) — "How smooth was your onboarding? What's still unclear?"
- **Quarterly Check-in** (before each QBR) — "What value are you getting? What do you wish we did differently?"
- **Feature Feedback** — "How satisfied are you with [specific feature]?"

**What Sarah sees in the Surveys dashboard:**
- All surveys (active, draft, closed)
- Response counts and average scores
- Individual responses per account

**For Vestwell:** Sarah sends a Post-Activation Survey after the training call — "How was your first week using Outreach sequences? Did the team training cover what you needed?"

---

### 8.7 Voice of Customer

**Type:** Customer Sentiment & Feedback Aggregation
**Use Case:** Collect, tag, and act on qualitative feedback from all sources (calls, Intercom, emails, surveys, QBRs).

**URL:** `/voc`

Voice of Customer (VoC) is where the *qualitative* signals live. While NPS gives you a number, VoC gives you the *why* behind it.

**VoC entries come from:**
- Manual logging (CSM adds a quote or insight from a call)
- Intercom sync (key phrases auto-tagged from conversations)
- Activity AI scoring (insights surfaced from activity bodies)
- Survey open-text responses

**VoC entry fields:**
- Account, date, source (call / email / Intercom / survey)
- Sentiment (Positive / Neutral / Negative)
- Category (Feature Request / Bug / Praise / Concern / Competitive)
- Verbatim quote
- CSM notes

**Sarah logs this from a Vestwell call:**
> **Verbatim:** "We're struggling to get the team to actually log in. The sequences are set up but adoption is near-zero because the reps aren't motivated."
> **Category:** Adoption Concern
> **Sentiment:** Negative
> **Sarah's note:** Seat utilization at 0% confirmed. Need training + management buy-in. Will propose a champion call with team lead.

**Why this matters:** When Sarah's manager reviews the portfolio, they can filter VoC by category = "Adoption Concern" and see that 5 accounts have raised the same issue. That's a product signal, not just an account signal.

---

### 8.8 Pulse Feed

**Type:** Unified Activity Timeline
**Use Case:** A single chronological feed of everything that happened across the portfolio — activities, NPS responses, CTAs created/closed, health changes, notifications.

**URL:** `/pulse`

The Pulse feed is CS Command's newsroom. Every significant event across every account appears here in reverse chronological order.

**Feed item types:**

| Type | What Triggers It | What Sarah Sees |
|------|-----------------|-----------------|
| Activity | CSM logs a call, email, Intercom note | Account name, activity type, title, body preview |
| NPS Response | NPS score recorded | Account name, score (color-coded), comment |
| CTA | CTA created or closed | Account name, CTA title, priority badge, action taken |
| Health Snapshot | Health score changes | Account name, old score → new score, trend |
| Notification | Rule fires or system alert | Alert title and account |

**Filters Sarah uses:**
- **Time window:** Last 7 / 14 / 30 days
- **Type:** Only NPS, only Activities, etc.
- **Account:** Filter to a single account's history

**Right panel — Analytics:**
- Activity breakdown bar (how many of each type this period)
- Most active accounts (by touchpoint count)
- NPS summary (average score, promoters vs detractors)

**Sarah's use case:** Every Friday afternoon, she opens Pulse filtered to "Last 7 days" to review the week — what happened, what she logged, what needs follow-up. It's her weekly retrospective tool.

---

## 9. Deals Group

The Deals group covers the two primary revenue motions CS owns: protecting revenue (renewals) and growing revenue (expansion).

---

### 9.1 Renewals

**Type:** Renewal Revenue Protection
**Use Case:** Track all upcoming and past renewals. Make sure no renewal slips through unmanaged.

**URL:** `/deals/renewals`

**Status flow:**
```
Pending → In Discussion → Renewed ✓
                       → At-Risk ⚠
                       → Churned ✗
```

**Table columns:**
| Column | Details |
|--------|---------|
| Account | Name + tier |
| MRR | Current monthly revenue |
| ARR | Annual revenue |
| Renewal Date | Days remaining (red if < 30) |
| Renewal Amount | What should close |
| Status | Current stage |
| CSM | Owner |
| Notes | Quick note field inline |

**Sarah's Vestwell renewal entry:**
```
Account:       Vestwell Holdings Inc. (T1)
MRR:           $1,668
ARR:           $20,019
Renewal Date:  March 28, 2026 (4 days — 🔴 CRITICAL)
Renewal Amt:   $10,254
Status:        In Discussion (Sarah updated this after the CTA was created)
CSM:           Anthony Petrucelli
Notes:         Proposal sent March 24. Awaiting sign-off.
```

**What "Log Renewal" does:** When the renewal closes (or churns), Sarah clicks "Log Renewal" → records: outcome (Renewed/Churned), final amount, date. This feeds into the Revenue Metrics analytics.

---

### 9.2 Expansion (CSQL)

**Type:** Expansion Revenue Generation
**Use Case:** Turn customer success signals into revenue. Identify, qualify, and close expansion opportunities.

**URL:** `/deals/expansion`

CSQLs (Customer Success Qualified Leads) are expansion opportunities that CS creates — distinct from Sales leads.

**When Sarah creates a CSQL:**
Vestwell has 326 seats but 0% utilization. Once Sarah drives adoption to 70%+, the natural next conversation is expanding to more seats or a higher plan tier. She creates a CSQL now to track this future opportunity.

```
Account:         Vestwell Holdings Inc.
Type:            Seat Expansion
ARR Potential:   $8,000 (estimated 150 additional seats)
Close Date:      June 30, 2026
Win Probability: 40% (low — adoption needs to succeed first)
Stage:           Identified
Notes:           0% seat util today. If training succeeds and adoption reaches 70%+,
                 expansion conversation Q2 2026.
```

**Kanban view — stages:**
```
Identified → Qualified → Presented → Negotiation → Closed Won ✓ / Closed Lost ✗
```

Dragging a card between columns immediately saves the stage change.

**AI Expansion Analysis:** Sarah clicks "Analyze" on the Vestwell CSQL. Claude reviews the account data and returns:

> *Win Probability Assessment: 35–45%*
> *Key blocker: Seat utilization is 0%. Until adoption is proven, Vestwell has no incentive to expand.*
> *Win strategy: Focus on the first 90 days of activation. Once 70%+ utilization is achieved and ROI is documented, expansion is a natural renewal conversation. Champion is David Frank — ensure he becomes an internal advocate.*

---

## 10. Analytics Group

Analytics shows Sarah how she's doing, how her team is doing, and how the business is trending.

---

### 10.1 Reports

**Type:** Custom Analytics / Reporting
**Use Case:** Build ad-hoc views of account data, activity metrics, and portfolio performance.

**URL:** `/reports`

Reports is a flexible query tool that lets Sarah (or her manager) build custom views:
- "Show me all T1 accounts with health < 60 and renewal within 90 days"
- "Show me all accounts where I haven't logged activity in 14+ days"
- "Show me all Expansion CSQLs worth > $5k with probability > 60%"

Each report can be saved and shared with the team.

---

### 10.2 My Scorecard

**Type:** Individual CSM Performance Tracking
**Use Case:** Sarah tracks her own performance metrics — am I doing enough touchpoints? Am I closing CTAs?

**URL:** `/analytics/me`

**What Sarah sees:**

| Metric | This Month | Target |
|--------|------------|--------|
| Activities logged | 34 | 40 |
| Calls | 12 | 15 |
| Emails | 18 | 20 |
| Intercom notes | 4 | 5 |
| CTAs closed | 8 | 10 |
| Accounts checked in (< 14d) | 18/22 | 22/22 |
| Average health score | 67 | 70 |

The 4 accounts not checked in the last 14 days are shown with quick links — Sarah clicks through and logs a quick note for each.

---

### 10.3 Team View

**Type:** Manager / Team Performance View
**Use Case:** Sarah's manager Priya uses this to see how the whole CS team is performing.

**URL:** `/analytics/team`

A leaderboard ranking all CSMs by:
- Activity count (calls + emails + notes)
- Health score average (across their portfolio)
- CTA close rate (closed CTAs / total CTAs)
- Expansion pipeline value
- NPS average for their accounts

Filterable by time period: Last 30 days / Last 90 days / All time.

**Why Sarah cares:** She uses this to benchmark herself. If she's 3rd on activity count but 1st on health score, she knows her touchpoints are high quality.

---

### 10.4 Revenue Metrics

**Type:** Business Revenue Intelligence
**Use Case:** Track ARR, MRR, expansion, renewals, and churn across the full portfolio.

**URL:** `/analytics/revenue`

**Metrics shown:**

| Section | What's There |
|---------|-------------|
| MRR/ARR by Tier | Revenue breakdown by T1/T2/T3 |
| MRR/ARR by CSM | Revenue each CSM is responsible for |
| Expansion Pipeline | Total CSQL value by stage |
| Renewal Forecast | Sum of renewal amounts due in 30/60/90 days |
| Churn Analysis | Churned ARR, cancellation categories, reasons |

**Vestwell in Revenue Metrics:** $20,019 ARR in the "≤ 30 days" renewal bucket — a significant figure. Sarah's manager can see this and ensure Vestwell is being actively managed.

---

### 10.5 NPS & CSAT

**Type:** Customer Satisfaction Tracking
**Use Case:** Track NPS scores over time, identify promoters vs detractors, surface themes.

**URL:** `/nps`

**Score categories:**
- 9–10 = Promoter (ask for reference, case study)
- 7–8 = Passive (nurture, find blockers)
- 0–6 = Detractor (intervene immediately)

**Vestwell's NPS:** Not yet recorded (new-ish account, no NPS sent yet). Sarah adds a task: "Send NPS survey after training call — April 10."

**NPS trends chart:** Shows average NPS over time per CSM and across the portfolio.

---

## 11. Automation Group

Automation is where CS Command's repeatable, systematic processes live. The difference between Automation and Portfolio: Portfolio is about visibility, Automation is about execution machinery.

---

### 11.1 Playbook Templates

**Type:** Template Management
**Use Case:** Create, edit, and manage the master playbook definitions that get assigned to accounts.

**URL:** `/playbooks` → Templates section

The template editor is a two-panel workspace:

**Left panel — Metadata:**
- Name, description, category (Onboarding/Retention/etc.)
- Target tier (T1/T2/T3/All)
- Trigger type (manual/stage_change/health_drop/renewal_window)
- Duration (days)
- Outcome metric (what success looks like)

**Right panel — Steps:**
Each step is an expandable card:
- Step name
- Type (Call/Email/Task/Review/Meeting/Training/Survey/Analysis/Document)
- Owner role (CSM/AM/Manager/Technical/Onboarding/Support/Sales/Product)
- Days from start (when this step should happen)
- Description (what to actually do)
- Assets/tools (e.g., "Use QBR deck template", "ChartMogul report")

**Sarah creates a custom template:** "Enterprise Adoption Recovery" — specifically for T1 accounts with utilization < 30%. It has 6 steps over 30 days: audit → training call → power user identification → email campaign → usage check → success review.

**Changes to templates only apply to future instances** — existing running playbooks are not affected.

---

### 11.2 Scorecards

**Type:** Account Health Formula Builder
**Use Case:** Define exactly what "health" means for different account segments and how it's calculated.

**URL:** `/scorecards`

A scorecard is a weighted formula that combines signals into a single health score:

**Example — T1 Scorecard:**
| Signal | Weight | Calculation |
|--------|--------|-------------|
| Seat utilization | 30% | 0% util = 0, 100% util = 30 |
| Activity frequency | 25% | No activity 14+ days = 0, active weekly = 25 |
| NPS score | 20% | NPS 0–6 = 0, NPS 9–10 = 20 |
| Renewal proximity | 15% | < 30 days, no CTA = 0, 90+ days = 15 |
| Open P0 CTAs | 10% | Any P0 = 0, zero P0 = 10 |

**Why scorecards matter:** Without a scorecard, health is a number Sarah manually updates. With a scorecard, it becomes a formula — objective, consistent, and auto-calculable.

---

### 11.3 Rules

**Type:** Automation Engine
**Use Case:** Define "if X happens, do Y" triggers that automate CTA creation, notifications, and health updates.

**URL:** `/rules`

**Example rules Sarah's manager has configured:**

```
IF  account.renewalDate < today + 60 days
AND account.openCtas.type.includes('renewal') == 0
THEN create CTA (type=renewal, priority=P1, title="Renewal approaching — no CTA")

IF  account.lastActivity > today - 14 days
AND account.tier == 'T1'
THEN create CTA (type=engagement, priority=P1, title="No activity — T1 account")
THEN send notification (to=account.csmName)

IF  account.healthScore drops by > 10 points
THEN create notification (severity=high, title="Health score dropped significantly")
```

Rules run on a schedule (every 6 hours) and on-demand (click "Run Now" in the Rules page).

**Without rules:** The risk alert banner catches these, but only when Sarah opens the account. With rules: the CTAs and notifications are created automatically, proactively, even when Sarah hasn't opened the account that day.

---

### 11.4 Templates (Email & Activity)

**Type:** Reusable Content Templates
**Use Case:** Pre-written email templates and activity note templates that CSMs use to maintain consistency and save time.

**URL:** `/templates`

**Template types:**

| Type | Use Case | Example |
|------|----------|---------|
| Email | Pre-written emails for common scenarios | "Renewal follow-up email", "Post-onboarding welcome", "Check-in email after no activity" |
| Call script | Talking points for specific calls | "Renewal negotiation script", "Adoption training intro" |
| QBR agenda | Standard QBR structure | "T1 QBR agenda template" |
| Activity note | Pre-structured note format for logging | "Post-call note template with action items section" |

Sarah uses the "Renewal Follow-up Email" template when she emails Anthony Petrucelli. She clicks "Use Template" → it pre-fills the email body in the Emails tab of Vestwell's Account 360.

---

## 12. Operations Group

Operations covers the behind-the-scenes work that keeps the CS function running — data hygiene, transitions, and process management.

---

### 12.1 Segments

**Type:** Dynamic Account Grouping
**Use Case:** Create named groups of accounts based on shared attributes, and apply filters/bulk actions to those groups.

**URL:** `/segments`

**Example segments Sarah uses:**

| Segment Name | Filter | Accounts |
|-------------|--------|----------|
| At-Risk T1s | Tier=T1, Health<60 | 2 accounts |
| Renewal Next 90 Days | renewalDate < today+90 | 5 accounts |
| Low Utilization | seatsUsed/seatsTotal < 30% | 7 accounts |
| No Activity 14+ Days | lastActivity > 14 days | 4 accounts |
| Sarah's Portfolio | csmName = Sarah Chen | 22 accounts |

**Why segments over filters:** Filters are transient — you set them, you leave, they're gone. Segments are saved, named, and can be bulk-action targets. Sarah can say "run the Adoption Recovery playbook for all accounts in the Low Utilization segment."

---

### 12.2 Handovers

**Type:** CSM Transition Documentation
**Use Case:** When an account changes hands (Sales → CS, or CSM → CSM), create a structured document that captures everything the receiving CSM needs to know.

**URL:** `/handovers`

**Two handover types:**

**Sales → CS (New Customer Handover):**
When a customer closes with Sales and moves to CS, the AE completes a handover that covers:
- Why they bought (use case, pain point, success criteria)
- Key contacts and relationships
- Commitments made during the sale
- Watch-outs and risks

**CS → CS (Internal Handover):**
When a CSM leaves or accounts are redistributed:
- Current account status and health
- Open CTAs and tasks
- Playbook status
- Relationship notes (who to call first, who is difficult)
- Upcoming milestones (renewal dates, QBRs, key conversations)

**AI-generated handovers:** Click "Generate with AI" → Claude reads all account data (health, activities, CTAs, contacts, notes, playbooks) and writes a structured handover document. Sarah edits and finalises it.

**For Vestwell:** Sarah generates a handover when her team lead asks her to document Vestwell in case of coverage changes. Claude produces:

> *Account: Vestwell Holdings Inc.*
> *Health: 70 (Stable) — at risk due to 0% seat utilization and imminent renewal*
> *Key relationships: David Frank (Primary Contact, champion), Anthony Petrucelli (Decision Maker)*
> *Open items: Renewal in 4 days — proposal sent, awaiting sign-off. Training call not yet scheduled.*
> *Risks: Zero seat adoption. If renewal is secured, adoption must be priority 1 in Q2.*
> *Next actions: Confirm renewal by March 28. Schedule training call week of April 7.*

---

### 12.3 CS Ops

**Type:** CS Operations & Process Management
**Use Case:** Admin-level views for team leads and CS Ops managers — account assignment, capacity planning, process audit.

**URL:** `/cs-ops`

CS Ops is primarily used by Sarah's manager Priya, not by Sarah directly.

**What Priya does in CS Ops:**
- **Account assignment**: Move accounts between CSMs when the team changes
- **Capacity view**: How many accounts per CSM? Who is overloaded?
- **Process audit**: Which accounts have no active playbook? No success plan? No recent activity?
- **Data hygiene**: Accounts with missing fields (no health score, no renewal date, no CSM assigned)

---

## 13. Contacts

**Type:** Stakeholder Management
**Use Case:** Track every person Sarah interacts with at each customer.

**URL:** `/contacts` (global) or Account 360 → Contacts tab

**Contact fields:**
- Name, email, phone
- Job title, department, seniority (C-Suite / VP / Director / Manager / IC)
- Is Champion? Is Decision Maker?
- Last contacted date
- Notes, LinkedIn URL
- Source (manual / Intercom / imported)

**For Vestwell:**
```
David Frank
  Email: david.frank@vestwell.com
  Title: Primary Contact
  Seniority: Manager
  Is Champion: ✓
  Is Decision Maker: ✗
  Notes: Primary contact per ChartMogul data.

Anthony Petrucelli
  Email: anthony.petrucelli@vestwell.com
  Title: Account Owner
  Seniority: Executive
  Is Champion: ✗
  Is Decision Maker: ✓
  Notes: Account owner / decision maker.
```

**Why champion vs decision maker matters:** Sarah needs both. David Frank will use the product and advocate for it internally (champion). Anthony Petrucelli signs the renewal (decision maker). Sarah needs to make sure both are happy — for different reasons.

**Global contacts page:** Sarah searches "vestwell" and gets both David and Anthony, with links to their account. Searching "david" shows David Frank across all her accounts.

---

## 14. CTA Board — Global View

**Type:** Cross-Portfolio Action Management
**Use Case:** Everything Sarah needs to do, across all accounts, in one prioritised list.

**URL:** `/ctas`

The CTA Board is where Sarah does her weekly planning. Every open CTA across all her accounts appears here.

**Sarah's Monday morning CTA Board routine:**

1. Filter: CSM = Sarah Chen, Status = Open/In Progress
2. Sort by Priority (P0 first)
3. Work through every P0 — assign due dates, add notes, update status
4. Move to P1s — same process
5. At end of review: she's clear on the week's priorities

**What she sees for this Monday:**
```
P0 🔴  [RENEWAL] Renewal in 4 days — Vestwell Holdings Inc.     Due: Mar 25
P1 🟠  No activity — TechCorp Ltd                               Due: Mar 26
P1 🟠  [RENEWAL] 45 days to renewal — DataFlow Inc              Due: Apr 5
P2 ⚪  Feature request follow-up — StartupXYZ                   Due: Apr 10
P2 ⚪  QBR prep — MediaCo                                       Due: Apr 15
```

---

## 15. Notifications

**Type:** Alert Center
**Use Case:** Receive signals from Rules, health drops, @mentions, and due dates — all in one feed.

**URL:** `/notifications`

**Notification types:**

| Type | Triggered By |
|------|-------------|
| Health Drop | Health score drops significantly |
| CTA Due | CTA is due today or overdue |
| Mention | Teammate @mentions Sarah in Team Notes |
| Renewal Alert | Renewal within 30 days |
| Rule Fire | An automation rule creates an action |
| Milestone Due | A task/milestone is due today |

Sarah checks notifications at the start and end of each day. Unread notifications show a badge on the Notifications sidebar item.

---

## 16. Settings

**Type:** Configuration & Administration
**Use Case:** Connect integrations, configure AI, manage team, create API keys.

**URL:** `/settings`

### AI Settings Tab

Sarah's manager Priya configures the Anthropic API key here. This unlocks all AI features:
- Account Summary (Claude writes a 3-paragraph intelligence brief)
- Success Plan AI suggestions (Claude generates goals from account signals)
- Activity Quality Scoring (Claude scores each activity on 5 dimensions)
- Customer Profile (detailed intelligence and expansion signals)
- Expansion Analysis (win strategy for CSQLs)
- Handover AI (structured handover document generation)

**Prompt Config:** Every AI action's prompt is editable. Priya customises the Account Summary prompt to always include Saleshandy-specific context:

```
System prompt: You are a senior CSM at Saleshandy. This account uses the Outreach
product line. When writing summaries, always assess: (1) adoption health, (2) renewal
risk, (3) expansion potential. Be direct and actionable.
```

### Integrations Tab

| Integration | What It Does |
|------------|-------------|
| **ChartMogul** | Pulls all active customers, syncs MRR/ARR/plan/subscription data |
| **Intercom** | Imports conversation history by time window, matches to accounts by email |
| **Stripe** | Revenue and payment data |
| **Basecamp** | Link tasks to Basecamp projects, push notes as messages |

**Intercom sync for Vestwell:** Priya clicks "Intercom Sync" → Last 90 days. CS Command fetches all Intercom conversations where Vestwell's email appears, creates activities from them. Sarah sees the conversation history instantly without copying anything manually.

### Team & Access Tab

| Role | What They Can Do |
|------|-----------------|
| Founder | Everything. Cannot be changed. |
| Admin | Full access to all features and accounts |
| Manager | All account access, no Settings |
| CSM | Their assigned accounts only |
| Viewer | Read-only everywhere |

### API Keys Tab

Sarah's team integrates CS Command with their internal tools. Priya creates an API key for their data warehouse → uses it to pull account health data nightly into BigQuery.

---

## 17. AI Features — How Sarah Gets Leverage

CS Command has AI embedded at the point of action — not as a separate AI tab, but inline where Sarah is already working.

### Account Summary (Overview Tab)

**What:** Claude writes a 3-paragraph account intelligence brief
**When Sarah uses it:** Opening an account she hasn't touched in a while, or preparing for a call
**What it covers:** Account health status, recent engagement patterns, key risks and opportunities, recommended next actions

**For Vestwell:**
> *Vestwell Holdings Inc. is a T1 Financial Services account on the Outreach Scale Plus Yearly plan at $1,668 MRR. The account is currently in a critical state: renewal is due in 4 days with no signed agreement, and seat utilization stands at 0% across 326 paid seats — an extreme adoption risk.*
> *The account has had no recorded touchpoints in the past two weeks, and no renewal CTA existed until today. The primary contact is David Frank (champion, manager-level) and Anthony Petrucelli (decision maker, executive). The account was subscribed in March 2025 and has a stable health score of 70.*
> *Immediate priorities: (1) Secure renewal by March 28 — follow up on proposal sent to David Frank. (2) Schedule adoption training call — 326 unused seats represent both a churn risk and a future expansion opportunity. (3) Create Q2 success plan with seat activation as the primary goal.*

### AI Suggested Success Plan

**What:** Claude generates a 90-day success plan based on account signals
**When Sarah uses it:** When opening the Success Plan tab for the first time, or when signals change significantly
**Inputs used:** Renewal days, seat utilization %, health score, AI profile keywords (churn risk, adoption, activity gaps)

### Activity Quality Scoring

**What:** Claude scores each logged activity on 5 dimensions (0–100)
**When Sarah uses it:** After logging a call or Intercom note
**5 dimensions scored:**
1. Next Step Set — did Sarah commit to a specific follow-up?
2. Goal Referenced — was the customer's success goal mentioned?
3. Risk Identified — was any friction or concern surfaced?
4. Playbook Followed — did the call align with the active playbook phase?
5. Sentiment Read — did Sarah acknowledge the customer's emotion?

**Sarah's Vestwell call activity score:**
- Next Step Set: 85/100 ✓ (committed to send proposal by EOD)
- Goal Referenced: 60/100 ✓ (mentioned renewal but not long-term goals)
- Risk Identified: 90/100 ✓ (noted seat utilization concern explicitly)
- Playbook Followed: 70/100 (followed renewal steps but skipped value summary)
- Sentiment Read: 55/100 (didn't acknowledge customer's frustration about adoption)
- **Overall: 72/100**

Coaching insight from Claude: *"Strong on next steps and risk identification. Consider opening the next call by acknowledging that the adoption challenge is a shared problem — 'I know your team is still finding its rhythm with the tool' — before moving to renewal. This validates their reality and makes the renewal conversation less transactional."*

### Expansion Analysis (CSQL Page)

**What:** Claude analyzes a specific expansion opportunity and provides a win strategy
**When Sarah uses it:** When qualifying or presenting a CSQL to an economic buyer

### Handover AI

**What:** Claude reads all account data and writes a structured handover document
**When Sarah uses it:** Before going on leave, or when accounts are being redistributed

---

## 18. Integrations

### ChartMogul → CS Command

**What it does:** Pulls all active customers from ChartMogul, creates or updates account records in CS Command
**What syncs:** Name, MRR, ARR, plan name, billing cycle, ChartMogul customer ID, subscription external ID
**When to run:** After a new customer closes, or monthly to keep revenue data fresh

**Vestwell was added to CS Command this way:** The seed script modelled a ChartMogul-style sync — all fields mapped from the ChartMogul customer record into the CS Command accounts table.

### Intercom → CS Command

**What it does:** Fetches all Intercom conversations for a time window, matches them to accounts by primary contact email, creates activities
**What syncs:** Conversation title, full message thread (as activity body), contact name, timestamp
**Deduplication:** Won't reimport conversations already saved
**Real-time option:** Webhook at `/api/v1/webhooks/intercom` — set this in Intercom to get live conversation updates

### Inbound Webhooks

| Source | Endpoint | What It Receives |
|--------|----------|-----------------|
| Intercom | `/api/v1/webhooks/intercom` | Conversation created, message received, conversation closed |
| ChartMogul | `/api/v1/webhooks/chartmogul` | MRR changes, subscription updates, cancellations |

Configure these in each external tool to push data automatically — Sarah never has to manually sync again.

---

## 19. API & Developer Access

**Docs:** `/docs` (OpenAPI 3.0 interactive docs)

All endpoints follow a consistent JSON envelope:
```json
{ "success": true, "data": { ... } }
{ "success": false, "error": "message", "status": 400 }
```

### Key Endpoints

| Method | Endpoint | What It Does |
|--------|----------|-------------|
| GET | `/api/v1/accounts` | List accounts (filters: tier, csm, stage, health, search, segment) |
| PATCH | `/api/v1/accounts/[id]` | Update account (stage, health, CSM, etc.) |
| GET | `/api/v1/accounts/[id]/risk-alerts` | Get live risk alerts for an account |
| GET/POST | `/api/v1/ctas` | List / create CTAs |
| GET/POST | `/api/v1/milestones` | List / create tasks |
| GET/POST | `/api/v1/success-plans` | List / create success plans |
| GET/POST | `/api/v1/contacts` | List / create contacts |
| GET/POST | `/api/v1/csqls` | List / create expansion opportunities |
| POST | `/api/v1/integrations/intercom` | Trigger Intercom sync |
| POST | `/api/v1/integrations/chartmogul/sync` | Trigger ChartMogul sync |
| GET | `/api/v1/search?q=` | Global search (accounts, CTAs, contacts, CSQLs) |
| POST | `/api/v1/export` | Export accounts as CSV |
| GET/POST | `/api/v1/team` | List / invite team members |

### Authentication

```http
x-api-key: YOUR_KEY
```

Create keys at `Settings → API Keys`. Keys are shown only once — copy and store securely.

---

## 20. Team & Access Control

### Role Hierarchy

| Role | Who Has It | What They Can Do |
|------|-----------|-----------------|
| **Founder** | Yashal (Saleshandy founder) | Everything. Cannot be changed or removed. |
| **Admin** | Priya (CS Lead) | Full access to all features and all accounts |
| **Manager** | Team leads | All account access, view all CSM activity, no Settings |
| **CSM** | Sarah Chen and peers | Full edit on their assigned accounts |
| **Viewer** | Stakeholders, AEs | Read-only. Can view but not change anything. |

### Per-Feature Permissions

Even within a role, each member's access can be customised per feature. Priya (Admin) can set a new CSM to "View" on Analytics until they're fully onboarded, then promote to "Edit."

### Invite Flow

1. Settings → Team & Access → **Invite Members**
2. Add rows: name + email + role (multiple at once)
3. Click **Invite** — generates a unique link per person
4. Copy the link from the member row → send it to them
5. When they open the link → access is granted immediately

---

## 21. Sarah's Day 1 Checklist

A step-by-step guide for a new CSM's first day in CS Command.

### Morning (9:00 AM)

- [ ] **Open Home dashboard** — check P0/P1 CTAs. Anything critical gets worked first.
- [ ] **Open Accounts → filter by your name** — this is your portfolio. Bookmark it.
- [ ] **Sort by Health, ascending** — who is most at risk? Open the top 3 accounts.
- [ ] **For each at-risk account:** Review the Risk Alert Banner. Click "Create CTA" or "Create Task" on any alert that needs action.

### Mid-Morning (10:00 AM)

- [ ] **Open CTA Board → filter by your name** — your full action list. Prioritize by P0 → P1.
- [ ] **For each P0 CTA:** Add notes. Update status to "In Progress." Set a follow-up action.
- [ ] **Check Renewals → filter by CSM** — anything renewing in next 30 days? Open those accounts and verify renewal CTAs exist.

### Afternoon (2:00 PM)

- [ ] **Log all morning interactions** — calls, Intercom notes, emails go into the relevant account tabs.
- [ ] **For each activity:** Click "Analyze with AI" to get a quality score and coaching insight.
- [ ] **Check Pulse (last 7 days)** — did anything happen in your portfolio that you missed?

### Friday (Weekly Retrospective)

- [ ] **Open Pulse → Last 7 days** — full picture of the week.
- [ ] **Open My Scorecard** — am I on track for activity targets?
- [ ] **Check Journeys** — any accounts stuck in a stage too long?
- [ ] **Update Success Plans** — any goals that need to be updated based on the week's conversations?

### Month End

- [ ] **Run Intercom Sync** (Settings → Integrations) to pull all conversation history
- [ ] **Review Health Dashboard** — are scores trending in the right direction?
- [ ] **Check upcoming Renewals (next 60 days)** — are all renewal conversations started?
- [ ] **Review team NPS & CSAT** — any detractors needing immediate intervention?

---

## Quick Reference

### Key URLs

| Page | URL |
|------|-----|
| Home | `/` |
| Accounts | `/accounts` |
| CTA Board | `/ctas` |
| Health | `/health` |
| Journeys | `/journeys` |
| Renewals | `/deals/renewals` |
| Expansion | `/deals/expansion` |
| Pulse | `/pulse` |
| Success Plans | `/success-plans` |
| Analytics (Scorecard) | `/analytics/me` |
| Settings | `/settings` |
| API Docs | `/docs` |

### Alert Severity Reference

| Color | Severity | Response Time |
|-------|----------|--------------|
| 🔴 Red | Critical | Same day |
| 🟠 Orange | High | Within 3 days |
| 🟡 Amber | Medium | Within 1 week |
| 🔵 Blue | Low | When possible |

### CTA Priority Reference

| Priority | Color | Response |
|----------|-------|---------|
| P0 | 🔴 | Today |
| P1 | 🟠 | This week |
| P2 | ⚪ | This sprint |
| P3 | 💤 | Backlog |

---

*CS Command User Guide — March 2026*
*Platform: [app-yashal-3849s-projects.vercel.app](https://app-yashal-3849s-projects.vercel.app)*
*Codebase: [github.com/yashal-v-sh/cs-command](https://github.com/yashal-v-sh/cs-command)*
