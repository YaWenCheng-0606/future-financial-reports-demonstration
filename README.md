# Honeycomb — Future Financial Reporting

An interactive research demonstration by **Ya-Wen Cheng**, Accounting & Information Systems.

**[Open the website](https://yawencheng-0606.github.io/honeycomb/)** · **[Presentation guide](PRESENTATION.md)** · [Source repository](https://github.com/YaWenCheng-0606/future-financial-reports-demonstration)

## The vision

Honeycomb imagines a shared financial information ecosystem that connects financial statements, transaction records, company relationships and external observations. People begin with a question and follow the answer to its sources, assumptions and relevant evidence. The long-term vision is for companies and other organizations to participate across a common platform, with access tailored to each user's organization, purpose and authorization.

The same information can support different questions: an investor may explore a property's value, an auditor may trace a transaction, a tax analyst may examine a book–tax difference, and management may compare results with public peer information. Source identity, authorization, data integrity and independent assurance are distinct questions.

**This is a research prototype.** All companies, transactions, financial figures, credentials and case records are fictional or synthetic. The platform does not currently hold global companies' financial information or connect to live financial databases. The woodland design reflects the creator's preference for Winnie the Pooh imagery.

## What Honeycomb brings together

- **Question-first exploration:** start with a financial question and see an illustrative answer, supporting records and calculations.
- **Financial and external information:** connect company figures to earlier periods, peers and simulated property observations.
- **Different user perspectives:** demonstrate what an investor, tax analyst, auditor, manager or regulator might be allowed to view.
- **Evidence and source context:** show source, simulated authority, calculation assumptions, review scope and a local evidence history.
- **Continuous auditing vision:** explore how transaction, counterparty, relationship and subsequent-event evidence might inform ongoing audit work.

Actual data connectors, continuous monitoring, authenticated access and formal assurance are proposed capabilities, not services currently provided by this prototype.

## Research purpose

The proposed platform could lower the cost of finding, matching and verifying financial information. Its research questions concern investment, audit and management efficiency, source accountability, and conditions associated with adverse selection. These are **hypotheses to evaluate**, not demonstrated causal effects or quantified benefits.

A suitable study would give participants the same underlying evidence and compare conventional cross-source research with an integrated workflow. Measures could include completion time, entity or period mismatches, unsupported conclusions, reproducibility and understanding of source assurance.


## Explore by user

Start with **Guided demo** for the seven-chapter presentation, or select a perspective on the homepage.

| User | Question or task illustrated | Information in the current demonstration |
| --- | --- | --- |
| **Investor** | Could a property have value not reflected in its carrying amount? | Public financial information and synthetic external property observations |
| **IRS analyst** | Why do book income and current tax differ? | Public information and a synthetic return reconciliation for assigned demo case MKG-25-TAX |
| **Internal auditor** | How do transactions, counterparties and estimates support continuous review? | Synthetic five-tab workspace for B Company, with authorized buyer records, cases and a simulated subsequent payment |
| **External auditor** | What evidence supports a number, and what needs further review? | Synthetic asset register, assurance-scope illustration and cross-company audit case |
| **Company management** | How might internal information support a decision or correction? | Synthetic internal asset register, planning assumptions and a version correction |
| **Financial regulator** | How can disclosure consistency, sources and assurance scope be explored? | Public demonstration information and an assurance-scope illustration |

Role selection **simulates access and is not a login**. All shipped information is synthetic and inspectable in the browser. Production access would need authenticated, server-enforced permissions specific to the user, organization, purpose and engagement.

### 1. Investor — Explore a potential asset value gap

Ask: **“Does Miklos & Co. have undervalued assets?”**

Hundred Acre Tower has an illustrative carrying amount of **$100 million**. External observations indicate **$130–150 million**, with a **$140 million** midpoint. At **$5 million** in selling costs, the midpoint scenario is:

```text
Pretax disposal gain = 140 − 5 − 100 = $35 million
Cash proceeds before tax and debt repayment = 140 − 5 = $135 million
```

The sale-price and selling-cost sliders recalculate the scenario. Under the simplified ordinary US GAAP asset-sale assumption, a recognized disposal gain would normally enter **earnings, not OCI**. A market estimate is not an already recognized gain. A gap between market value and carrying amount does not establish a financial-statement error or undervaluation of the company's shares. The model holds carrying amount constant after the reporting date and excludes intervening depreciation, taxes, financing and unusual transaction terms.

### 2. IRS analyst — Examine a book–tax difference

Ask: **“Why does Miklos & Co. earn more but pay less tax?”**

The public comparison distinguishes pretax income, current tax expense, deferred tax expense, total tax expense and cash payments. The assigned IRS perspective can inspect the synthetic bridge:

```text
Book pretax income                         $100m
Additional tax depreciation                 −60m
Illustrative taxable income                  40m
Current tax at the illustrative 20% rate       8m
Deferred tax expense                         12m
Total book tax expense                       20m
```

**20% is a toy-model assumption, not the US statutory corporate tax rate.** Cash paid equals current expense only by assumption in this example. The timing difference explains the lower current tax in the toy model; a lower cash payment than peers does not establish underreporting.

### 3. External auditor — Follow a financial number

Choose **External auditor**, then select **Continuous audit case** in the research desk. You can also [open the standalone case](https://yawencheng-0606.github.io/honeycomb/audit.html).

Honeycomb's long-term vision is a shared financial information ecosystem connecting companies, authorized users and evidence across organizational boundaries. An auditor can trace:

**Financial statement item → underlying transaction → counterparty records → corporate relationships → subsequent payments and estimates → auditor judgment**

#### Fictional case: computer purchase on credit

All organizations, records, events and figures below are synthetic. Buyer A reports **$500,000 gross computer equipment** at December 31, 2025, including a **$100,000** computer purchase from Seller B on 60-day credit. Excluding tax and freight:

| Buyer A | Seller B |
| --- | --- |
| Dr computer equipment $100,000; Cr accounts payable $100,000 | Dr accounts receivable $100,000; Cr sales revenue $100,000 |

Seller B's associated inventory and cost-of-sales entries are omitted from this illustration. The figures agree, but Buyer A's simulated receiving record is dated January 3, 2026, while Seller B records delivery on December 31, 2025. The auditor inspects contractual terms and delivery evidence before reaching a cutoff conclusion. Matching is not independent confirmation, proof of delivery, or proof against collusion.

A fictional registry shows Buyer A was established six months earlier and shares a director with Seller B; ownership and control remain unconfirmed. These are **review indicators**, not proof of fraud or a shell company.

A later simulated **$60,000 payment on February 15, 2026** leaves $40,000 outstanding. The auditor evaluates its relevance to the year-end receivable and loss estimate, separating information available at the reporting date from later events. Payment speed alone does not determine credit losses.

For Buyer A's $100,000 computers, assuming zero residual value, straight-line depreciation and a full year of use, **8 years produces $12,500 per year**, while **5 years produces $20,000**: a **$7,500 annual difference**. A fictional seller warranty dataset shows 30 of 100 comparable units had a repair within three years. This dataset covers warranty claims, not all failures or full economic lives. Repair is not retirement, and the difference is not a measured discretionary accrual or evidence of earnings manipulation. The auditor evaluates actual usage, maintenance, obsolescence and replacement policy.

#### Continuous review

The demonstration lets a user move through the evidence, reveal a later payment, and enter an in-memory note. The intended future workflow is to detect relevant updates, identify affected claims, assign review and document the outcome. Real data integration, entity matching, authenticated access, independent evidence, confirmation procedures and durable audit workpapers remain proposed. A completed system check would not itself constitute an audit opinion or independent assurance.

The proposed study compares audit review with and without connected counterparty and relationship information, using equivalent underlying evidence. Outcomes include appropriate identification of cases requiring investigation, false alerts, review time and support for conclusions. Risks include incomplete participation, non-independent sources, poor entity matching, hindsight and overreliance on system flags.

### Internal auditor — Trace a transaction through continuous review

Choose **Internal auditor** on the homepage to open the five-tab Internal Audit Workspace. The fictional seller B's $1,000,000 gross accounts receivable includes a $100,000 invoice to buyer A. Drill from the balance sheet to the invoice; compare simulated authorized buyer and seller records; inspect the shared-director relationship; review payment and useful-life assumptions; and document a case. The $2,000 item-level loss estimate is part of the fictional $40,000 total allowance. All figures are synthetic. Updates and notes are browser-session simulations, not live monitoring or durable workpapers. Third-party access is simulated and is not security enforcement.

### 4. Company management — Review decisions and corrections

Choose **Company management** to explore the synthetic internal asset register and planning assumptions alongside public information. The version-correction illustration shows how a changed company record can be presented with its history. A future authorized implementation could help management assess decisions and compare public peer results; the current example uses simulated data.

### 5. Financial regulator — Inspect disclosure and assurance scope

Choose **Financial regulator** to explore public demonstration information and an illustration of assurance scope. A future deployment would require appropriate legal authority, authenticated access and defined engagement or case boundaries; selecting this role in the demo does not grant access to any real regulatory system.

## Sources, agent authority and evidence

**Source network** separates the company agent from the external property-provider agent. Each provider has its own simulated organizational identity, scoped agent mandate and exact data-response checks. Revoking a demo mandate or altering a demo payload changes source admission and pauses dependent calculations. Restore the source to continue.

The proposed identity chain is an organizational credential, an explicit binding of agent identity and signing key to a scoped mandate, and verification of the exact returned payload. A production implementation must specify and validate these mechanisms. **This prototype does not issue or cryptographically verify vLEI credentials.** Its `DEMO-ORG-*` identifiers are not registered LEIs. Source identity, authorization, data integrity and assurance of an economic claim are distinct questions.

**Evidence trail** computes a real local SHA-256 hash chain using Web Crypto. **Verify chain** checks consistency; **Alter a copy & verify** demonstrates detection of a modified copy while retaining the original local history. Evidence packs can be downloaded as JSON with simulation labels and permitted scenario detail.

This is **not a deployed blockchain**, distributed consensus system, independent timestamp service or production access-control mechanism. A local history rewritten in full would require an independently retained anchor to expose the rewrite. A production permissioned ledger could retain evidence commitments, version references and access-decision records, while confidential documents remain in controlled off-chain storage. Authorization services enforce access; ledger records alone do not enforce it.

## What works here, and what remains proposed

| Working in the browser | Proposed production capability |
| --- | --- |
| Deterministic English / Chinese scenario routing | Live agent orchestration over permitted data APIs |
| Synthetic cross-company, cross-year and property examples | Licensed and validated company and external records |
| Role-dependent presentation and denial interactions | Authenticated, server-enforced entitlements |
| Simulated credential, mandate and payload checks | Real issuer-chain, agent-key, revocation and signature verification |
| Explicit financial calculations | Reviewed accounting and valuation methods for specific cases |
| Local SHA-256 chain consistency and JSON export | Independently anchored evidence history with governance |

There is **no live LLM, financial database, property discovery service, IRS connection, real vLEI verification or blockchain network** connected to this website. Real reference links explain standards and possible data sources; they do not authenticate the fictional providers or records.

## XBRL compatibility and architecture direction

The question-first experience can build on XBRL rather than replace it. A future implementation can preserve filing facts, taxonomy concepts, dimensions, units and periods, then connect them to legal entities, assets and external observations. A linked object or evidence layer would organize identifiers, source references, versions and relationships; it is not a claim that XBRL lacks structured facts or dimensions.

The proposed architecture separates three jobs: **data and semantics**, **identity and authorization**, and **evidence and reasoning**. Implementing live connectors, entity/asset matching, agent delegation, server policy and independent evidence anchoring remains research and engineering work.

## Run locally

No package installation or build is required. From this repository directory:

```bash
python -m http.server 8000
```

Open `http://localhost:8000/`. Use localhost or HTTPS so the browser can expose Web Crypto. Refreshing resets the in-memory demonstration, including source toggles, corrections and evidence history. Google Fonts are optional; system-font fallbacks are provided.

## Files

- `index.html` — page structure and navigation.
- `styles.css` — responsive woodland visual design.
- `data.js` — synthetic data, permissions and real reference links.
- `app.js` — scenario routing, calculations, role views and guided tour.
- `trust.js` — local hash-chain implementation and explicitly simulated credential checks.
- `audit.html` — interactive, synthetic continuous-auditing case.
- `internal-audit.html` — five-tab Internal Auditor workspace and synthetic transaction case.
- `assets/` — artwork and icon assets.
- `PRESENTATION.md` — a six-to-eight-minute professor demonstration.

The live copy is hosted in the `/honeycomb/` directory of the creator's GitHub Pages repository. This repository is the canonical project source. The academic demonstration is not affiliated with Disney or the Winnie the Pooh rights holders.
