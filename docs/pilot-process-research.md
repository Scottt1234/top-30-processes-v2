# Pilot Process Selection — Digital Validation Research

**Date:** 2026-07-02
**Method:** Multi-agent deep-research harness — fan-out web searches (5 angles), 23 sources
fetched, 46 claims extracted, 25 verified by 3-vote adversarial verification (2-of-3 to kill a
claim), synthesised to 7 confirmed findings. 105 agents, 0 errors.
**Purpose:** Validate — against *external* evidence, not internal assumptions — which business
processes are the best-founded candidates for a Process Intelligence / process-mining **pilot**
(Apromore / Celonis class of tool) for a Salesforce-centric customer base.

> **Why this exists.** The 30 processes currently in the repo were estimated in an earlier working
> session with no external grounding. Their complexity / mining-type / time-to-insight tags are
> *hypotheses*, not evidence. This report replaces guesses with cited external evidence and honest
> confidence levels. **It gets us to "grounded hypothesis," not "proven" — the real validation is
> still the prospect pilots.**

---

## Headline: the evidence contradicts our earlier intuition

Our internal scoring floated the **Salesforce-native service/sales** processes to the top as the
"easiest" pilots. **External evidence says the opposite about depth of proof.** The two most
heavily documented, independently validated mineable processes are the *classics* —
**Procure-to-Pay** and **Loan Origination** — and both also topped the customer-engagement sheet
(P2P at 8 customers across 4 verticals; Loan Origination proven at 6 banks).

Three independent signals now agree with each other, and all three disagree with the invented
metadata:

| Signal | Points to |
|---|---|
| Customer engagement sheet (real deals) | P2P, Loan Origination, Insurance Claims, O2C |
| Process-mining literature & vendor case studies (this research) | P2P, Loan Origination |
| Our earlier invented metadata | Service Cloud items (**not** externally supported) |

**The genuine trade-off** (now evidence-based, not guessed):
- **Strongest external proof + richest benchmarks** → P2P, Loan Origination — *but P2P's core data
  lives in ERP (SAP/Ariba), not Salesforce.*
- **Best Salesforce data-residency** → Lead-to-Opportunity, Customer Service — native history
  objects, no ERP needed, but thinner independent mining proof.

**Loan Origination is the sweet spot:** strong *academic* proof, banking-proven at 6 customers,
Salesforce-sourceable via case/history objects, no task mining.

---

## Confirmed findings (each verified 3-0 unless noted)

### 1. Procure-to-Pay / Accounts Payable — most-documented mineable process — **HIGH**
Accenture's own Procurement Plus ran Celonis on global P2P (SAP Ariba + S/4HANA, 50 countries),
found 14,000 requisition variants, delivered 50% faster request-to-order, 30% faster invoice
approval, ~$35M annualised working-capital benefit. Deutsche Telekom Services Europe (~9M
invoices/yr) saved ~EUR 3M blocking duplicate payments (part of ~EUR 66M total), 96% cash-discount
and >90% paid-on-time. Vodafone improved touchless invoice rate 553%. P2P (with O2C) is one of the
two founding process-mining use cases.
**Caveat:** core P2P data lives in **ERP (SAP), not Salesforce**. Outcome figures are single-vendor
(Celonis/Accenture) self-reported marketing — valid as "documented use case exists," not as audited
medians.
Sources: [Accenture](https://www.accenture.com/us-en/case-studies/about/turning-process-friction-into-flow) ·
[Celonis P2P](https://www.celonis.com/blog/the-power-of-process-mining-in-purchase-to-pay) ·
[Celonis examples](https://www.celonis.com/blog/what-are-5-working-examples-of-process-mining) ·
[Deutsche Telekom](https://www.celonis.com/solutions/stories/deutsche-telekom-procure-to-pay-process-mining)

### 2. P2P / AP KPI benchmarks exist and are usable — **HIGH**
Touchless Invoice Rate ~85% for top performers (vs ~27% straight-through typical); Cash Discount
Realization ~80% (Zycus/Hackett). APQC/Ardent Partners independently confirm a ~4–5x top-vs-bottom
spread on cost per invoice (top ~$2.07–$2.45 vs bottom $10+).
**Caveat:** headline percentages trace to a single Zycus/Hackett study, not audited medians.
Sources: [Celonis](https://www.celonis.com/blog/the-power-of-process-mining-in-purchase-to-pay) ·
[Auxis/APQC](https://www.auxis.com/accounts-payable-key-performance-metrics-are-you-a-top-performer/)

### 3. Loan Origination — canonical *academic* benchmark, best-proven outside P2P — **HIGH**
BPI Challenge 2017 = real Dutch-bank loan-application log (31,509 applications / ~1.2M events) with
a well-defined discoverable control flow. BPI Challenge 2012 = real personal-loan/overdraft approval
log (262,200 events / 13,087 cases), "arguably the most analyzed dataset in process mining,"
peer-reviewed (Bose & van der Aalst; PLOS ONE PMC6312323). Academic (not just vendor) evidence —
directly relevant to the banking vertical where the customer reports it proven at 6 banks.
Sources: [BPI 2017](https://data.4tu.nl/articles/dataset/BPI_Challenge_2017/12696884) ·
[BPI 2012](https://data.4tu.nl/articles/dataset/BPI_Challenge_2012/12689204) ·
[PLOS ONE](https://pmc.ncbi.nlm.nih.gov/articles/PMC6312323/) ·
[TF-PM](https://www.tf-pm.org/competitions-awards/bpi-challenge)

### 4. Loan-origination & approval workflows need no task mining — **HIGH**
BPI 2017 is generated by a **case-management system** (entities: Application, Offer, Workflow, Case
worker) — back-end system provenance, not desktop capture. This is directly analogous to Salesforce
`CaseHistory` / `OpportunityHistory`. Approval workflows generalise: BPI Challenge 2020 travel-permit
approval logs confirm approval-style processes emit structured logs at scale. **Process mining alone
(no task mining) is sufficient for these families.**
Sources: [BPI 2017](https://data.4tu.nl/articles/dataset/BPI_Challenge_2017/12696884) ·
[BPI 2020](https://icpmconference.org/2020/bpi-challenge/)

### 5. Salesforce-native mining is vendor-supported — **HIGH**
UiPath Process Mining ships an **official Salesforce connector** and a **pre-built Lead-to-Order app
template** whose core entities are Lead (+LeadHistory), Opportunity (+`OpportunityFieldHistory` —
explicitly "the main Case Identifier for the Process Mining model"), and Order (+OrderHistory). This
validates Salesforce Lead-to-Opportunity/Order conversion as a documented use case sourceable
entirely from Salesforce history objects — the strongest single piece of evidence *favouring*
Salesforce-native pilots.
Sources: [UiPath SF connector](https://docs.uipath.com/process-mining/automation-cloud/latest/user-guide/salesforce) ·
[Lead-to-Order template](https://marketplace.uipath.com/listings/salesforce-lead-to-order) ·
[Input fields](https://docs.uipath.com/process-mining/docs/salesforce-lead-to-order-input-fields)

### 6. Customer Service Case Management — strong KPIs, thin mining proof — **MEDIUM**
Published KPI benchmarks: First Call Resolution ~70% (good 70–79%, world-class 80%+); CSAT top-box
~78% (good 75–84%). Salesforce-native via `CaseHistory`.
**Caveat:** SQM sells FCR benchmarking (self-interested); figures are cross-industry aggregates
(retail FCR ~78%, tech support ~65%). **No independent Service-Cloud mining case study was surfaced**
— mineability rests on KPI strength + the general case-management-log argument, not a direct
service-mining case study.
Sources: [SQM Group](https://www.sqmgroup.com/resources/library/blog/industry-standards-top-call-center-kpis)

### 7. Synthesis / recommended starting set — **MEDIUM (derived)**
Ranked by weighted criteria (external mining evidence · no task-mining need · Salesforce data
residency · <4wk complexity · broad appeal):
1. **Loan Origination / application-approval** — strongest academic proof, Salesforce-sourceable, no
   task mining, banking-proven at 6 banks.
2. **Sales Lead-to-Opportunity / Lead-to-Order** — vendor-supported (UiPath on `OpportunityFieldHistory`),
   fully Salesforce-native.
3. **Customer Service Case Management** — Salesforce-native (`CaseHistory`), strong KPI benchmarks.
4. **Insurance Claims / Underwriting** — approval-workflow analog, real engagements.
5. **Procure-to-Pay** — highest external evidence & richest benchmarks, most common real engagement
   (8 customers) — position as flagship **comparator**, flag data likely **outside** Salesforce.
6. **Order-to-Cash** — similar profile to P2P.

**Explicit contradiction flag:** the assumption that Salesforce service/sales processes are
better-validated pilots than P2P/O2C is **false** on external evidence. P2P/O2C/Loan Origination
have vastly more published, cited proof; Salesforce-native processes win on **data residency and
appeal**, not on depth of external mining validation.

---

## Do NOT cite — claims killed in verification (0-3 / 1-2)

These sound plausible and appear online but failed adversarial verification. **Do not use them:**
- ❌ "Automated AP costs ~$3.50/invoice vs ~$30 manual (~88% reduction)."
- ❌ "A country cut requisition approval from 60h to 15h (75%) after process mining."
- ❌ "On-time invoice approval rose 23% within four months of a Celonis app."

---

## Evidence asymmetry (standing caveat)

Confidence is **asymmetric** and this shapes how hard we lean on each:
- **P2P & Loan Origination:** BOTH primary vendor case studies AND peer-reviewed academic benchmarks
  → high confidence.
- **Salesforce-native service/sales mining:** rests on vendor product documentation (UiPath
  connector/template) + KPI benchmarks — real but **thinner**; no independent Salesforce-service
  mining case study surfaced.
- Most P2P outcome figures are single-vendor self-reported marketing — treat as existence proof, not
  audited medians.
- This research validated process **families** well; it did **not** find per-process proof for every
  one of the ~42 candidates. The long tail remains hypothesis.

---

## Agreed direction (for when we resume)

- **Approach:** save this report, pause the build (this document).
- **List emphasis when we build:** **Balanced** — lead with Loan Origination + Lead-to-Opportunity +
  Customer Service (evidence *and* Salesforce-native), include P2P/O2C flagged as ERP-data
  comparators.
- **Still needed from stakeholder:** the top-line **metrics** list (the prospect-facing selector),
  which will be derived from / cross-checked against the chosen processes' KPIs above.

*Full machine-readable research output (all findings, votes, sources) retained in the session
transcript.*
