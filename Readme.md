# When Friction Collides With Support Breakdowns: A Qualitative Fintech Case Study

[![Methodology](https://img.shields.io/badge/Methodology-Hybrid%20Thematic%20Analysis-1d4ed8)](#2-methodology--coding-rulebook)
[![Dataset](https://img.shields.io/badge/Dataset-117%20One--Star%20Reviews%20(2025--2026)-0f172a)](#1-executive-summary-scr-narrative)
[![Framework](https://img.shields.io/badge/Narrative-Situation--Complication--Resolution-e11d48)](#1-executive-summary-scr-narrative)

An outside-in qualitative research and product strategy case study examining **117 one-star reviews** (`56` from 2025; `61` from 2026) of a B2B/SMB digital banking platform. Rather than treating negative reviews as isolated feature complaints, this project maps the **escalation mechanics** that turn routine technical or compliance friction into acute business disruption and permanent churn.

---

## Research Question

> *"What happens when technical, onboarding, or compliance friction collides with slow, automated, or disconnected customer support during high-stakes business moments?"*

---

## 1. Executive Summary (SCR Narrative)

### Situation
Small and medium-sized businesses (SMBs) rely on digital banking platforms for speed and uninterrupted daily cash flow—running payroll, paying suppliers, collecting client invoices, and managing recurring debits. Because this study analyzes **117 one-star reviews**, findings intentionally isolate **severe failure modes** rather than population-wide customer satisfaction.

### Complication
Isolated product bugs or compliance checks frustrate users, but **trust collapses when operational friction collides with support breakdowns**:
* **78 of 117 reviews (67%)** span multiple compounding failure themes across the user journey.
* **31 of 117 reviews (26%)** exhibit a direct **Friction × Support Collision**, where an account freeze, verification stall, app bug, or exit dispute meets bot loops, canned replies, cold-start handoffs, or broken callback promises.
* **High-stakes intensity** (missed payroll, blocked supplier transfers, trapped balances, and suspected fraud/hacking scares) amplifies every hour of support silence.

### Resolution
Prioritized using outside-in public proxies (**User Pain Severity × Complaint Frequency**), product and operations teams should focus on three high-leverage shifts:
1. **Transparent Hold ETAs & Clear Requirements:** Replace opaque account holds and circular verification loops with explicit reasons, upfront document rules, and realistic turnaround windows.
2. **Owned Escalation Handoffs:** Pass full conversation context across teams, allow active lockouts and security scares to bypass automated bot loops, and enforce callback/escalation SLAs.
3. **Zero-Friction Offboarding:** Halt recurring subscription fees immediately upon cancellation requests and ensure clean, auditable closure refunds.

---

## 2. Behavioral Archetypes (Grounded in Review Patterns)

Synthesized strictly from observed user behaviors and stakes described across the 117 reviews:

| Archetype | Operational Context | Primary Failure Trigger |
| :--- | :--- | :--- |
| **The Cash-Flow-Exposed Operator** | Actively uses the account for payroll, supplier invoices, recurring debits, and client transfers. | Sudden unannounced freezes, blocked transfers, or payment holds that threaten immediate business continuity. |
| **The Compliance- & Setup-Stalled Builder** | Attempting to open an account, receive an IBAN/RIB, log in reliably, or clear KYC/fiscal checks. | Multi-week IBAN delays, repeated document re-upload loops, circular requirements, and login/pairing crashes. |
| **The Escalation-Fatigued Account Holder** | Chasing resolution across channels during urgent lockouts, exit billing disputes, or fraud/hacking scares. | Automated bot loops, canned responses, cold-start agent handoffs, hang-ups, and unkept callback promises. |

---

## 3. Core Themes & Coding Rulebook

### Hybrid Analytical Workflow
1. **Sensitizing & Co-Occurrence Screening:** Screened the 117 reviews with regex keyword patterns to surface candidate failure domains, quantify multi-theme overlap (`78/117`), and flag co-occurring friction + support candidates (`31` reviews).
2. **Inductive & Relational Coding:** Qualitatively coded *what* broke, *how* support responded (handoffs, scripts, broken promises), and *what* operational or trust consequences followed.
3. **Manual Validation & Pruning:** Spot-checked collision candidates and handoff chains by hand, and excluded routine banking mechanics (such as standard 6-month financing eligibility criteria and ordinary commissions) so every theme captures an acute breakdown mode.

### Thematic Architecture & Boundaries

| Theme | Central Organizing Concept (Include When…) | Boundary / Exclusion Rule |
| :--- | :--- | :--- |
| **1. Sudden Access Loss & Operational Paralysis** | Abrupt freeze, suspension, closure, or transfer/card/debit block halts money movement or traps funds without prior notice or clear timeline. | Route to **Theme 2** if tied primarily to a KYC/document loop, or **Theme 4** if an onboarding/login bug. |
| **2. Verification Loops & Bureaucratic Friction** | Identity/KYC checks, repeated document uploads, fiscal/compliance asks, or circular ("catch-22") rules stall progress. | Route to **Theme 1** if an unannounced freeze with no verification loop, or **Theme 4** if a pure app/UI bug. |
| **3. Dead-End Support & Broken Accountability** | Support stalls recovery via bots/canned replies, hang-ups, cold-start agents ignoring history, siloed teams, or broken callback/supervisor promises. | Exclude if support is merely mentioned in passing without a responsiveness or continuity breakdown. |
| **4. Onboarding, Login & App Friction** | Delays in account creation or IBAN/RIB issuance, app crashes, login/biometric/device-pairing failures, or clunky flows block entry or routine use. | Route to **Theme 2** if stalled on compliance documents, or **Theme 1** if frozen after active use. |
| **5. Billing Disputes, Blocked Exits & Trust Erosion** | Disputed/double charges, fees on unused/closed accounts, obstructed cancellations/unrefunded balances, or acute fraud/hacking/security fears erode trust. | Exclude routine banking rules (e.g., standard 6-month financing rules or ordinary commissions). |

* **Collision Tag (`Friction + Support Deadlock`):** Applied when a review combines an operational, compliance, onboarding/app, or billing/exit friction event with a support breakdown that stalls recovery (`31` co-occurring candidates).
* **High-Stakes Severity (Cross-Cutting Lens):** Mentions of unpaid payroll, supplier delays, lost revenue, trapped balances, or legal/regulatory escalations are coded as a cross-cutting severity lens rather than isolated into a separate outcome bucket.

---

## 4. Outside-In Strategic Recommendations

Prioritized by **User Pain Severity × Complaint Frequency** visible in public reviews rather than assumed internal engineering capacity:

### Tier 1: Immediate Quick Wins / High-Severity Blockers
* **Eliminate Dead-End Loops & Handoff Cold-Starts on Active Holds and Security Scares:** Route active lockouts and suspected fraud/hacking reports (`[54]`, `[60]`, `[92]`, `[109]`, `[116]`) to clear human ownership, pass full thread history across handoffs, and enforce callback/escalation windows.
* **Surface Clear Reasons, Prerequisites & Timelines During Holds and KYC:** Replace vague hold notices and circular document dependencies with concrete next steps, explicit document checklists, and realistic turnaround windows.
* **Halt Post-Cancellation Charges & Unblock Account Exits:** Automatically stop subscription billing upon cancellation requests and make closure balance refunds transparent and auditable.

### Tier 2: Longer-Term Experience Improvements
* **Streamline Onboarding, IBAN/RIB Issuance & Authentication Reliability:** Remove setup bottlenecks causing multi-week IBAN/RIB waits and harden core login, biometric, and device-pairing flows.
* **Protect High-Stakes Workflows Against Long-Tail Delays:** Build priority triage and proactive status notifications for active business accounts facing transfer blocks or extended compliance reviews.

---

## 5. Proposed Directional KPIs & Internal Validation Plan

Because review text captures lived severity rather than system timestamps, metrics below distinguish between **public review proxies** and **what I would track in internal product/ops telemetry**:

| Focus Area | Primary Public / Review Proxy | Assumed Internal North Star | Proposed Internal Telemetry Metrics |
| :--- | :--- | :--- | :--- |
| **Access & Operational Continuity** | Reduction in 1-star reviews citing sudden freezes or blocked transfers | Active account retention & payment completion rate | Unexpected hold rate; **median & worst-case (slowest 10%) account unlock times**; ETA adherence |
| **Verification & Setup Friction** | Reduction in 1-star reviews citing KYC re-upload loops or slow IBAN waits | Onboarding completion rate & time-to-first-transaction | **Document re-upload / stall rate**; **median & worst-case (slowest 10%) onboarding-to-IBAN wait times** |
| **Support Continuity & Collisions** | Reduction in 1-star reviews combining friction with bot loops or broken callbacks | Ticket resolution efficiency & support-driven churn | **Multi-contact / re-escalation rate** on active blocks; handoff context continuity; callback fulfillment rate |
| **Billing, Exits & Trust** | Reduction in 1-star reviews citing post-exit charges or fraud/hacking mishandling | Net retention & security incident containment | **Post-cancellation billing error rate**; clean exit completion rate; human response SLA on fraud/lockout reports |

> **Assumptions & What I'd Validate Internally:** Because this is an outside-in study of **117 one-star reviews**, recommendations are prioritized using visible complaint volume, severity, and theme overlap rather than full-population rates or engineering sprint estimates. With internal access, I would validate these priorities against **support ticket & callback logs**, **KYC/onboarding funnel drop-offs**, **authentication/crash telemetry**, and **full resolution-time distributions** to accurately size engineering effort.

---

## 6. Repository Structure

```text
├── README.md                        # Case study overview, SCR narrative, rulebook & KPIs
├── presentation/
│   └── fintech_scr_presentation.html # 13-slide executive SCR presentation deck
└── appendix/
    └── coding_rulebook.md           # Detailed theme rules, regex screening keywords & edge cases
```

---

## How to View the Slide Deck
1. Clone or download this repository.
2. Open `presentation/fintech_scr_presentation.html` in any modern web browser (`1280×720` widescreen layout).