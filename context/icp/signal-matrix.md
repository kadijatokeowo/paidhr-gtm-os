# PaidHR signal matrix (work in progress)

Built 2026-12-06 from `context/icp/icp.md`, `context/icp/personas.md`, `context/docs/research/` and the method in `knowledge-base/playbooks/signal-matrix-framework.md` and `workflow-anatomy.md`. Research tags: [company], [customers], [competitors], [market], [signals], [voice]. INFERRED means a reading of the research or the playbook, not a stated fact. This is a draft to validate with sales, not a final deliverable.

**What I assumed instead of asking.** You set the axes (segments by personas), so I skipped the axis confirmation gate. I also did not stop to confirm the company summary or priority cells. Please check these points: PaidHR sells one product suite (angle changes per cell, not product); the markets are Nigeria first, then Kenya; the segment ranking in `icp.md` is INFERRED and untested.

**Tool coverage warning.** Every Treg endpoint named below was found in the catalog and priced on 2026-12-06. Only one has been proven on Nigerian data: `blitzapi.jobs.company` returned PaidHR's own Lagos and Lekki postings [signals]. Coverage of the others for Nigeria and Kenya is UNVERIFIED. Test each on 20 accounts before building.

## Matrix 1: Segments

### Segment definitions

Mutually exclusive by sector and size. Agencies and consultants are a separate channel and are not scored here [icp].

| Code | Segment | Observable filters | Priority | Source |
|---|---|---|---|---|
| S1 | Nigerian tech or finance company, 20 to 200 employees | HQ in Nigeria; sector fintech, payments, investing, credit, POS, hosting or similar; LinkedIn headcount 20 to 200 | High | 7 of 12 named customers are tech or finance [customers]; size follows Standard plan and the 2025 "under 200" target [company] |
| S2 | Nigerian or Kenyan logistics, retail, manufacturing or banking company, 20 to 200 employees | HQ in Nigeria or Kenya; those sectors; headcount 20 to 200 | Medium | Stated 2025 target; only two named customers match (Heroshe, ReelFruit) [customers] |
| S3 | Enterprise, any sector, over 200 employees | HQ in Nigeria, Kenya or South Africa; headcount over 200 | Unranked | Enterprise plan exists; no named customer has a known size [company], [customers] |

Prospect examples for every segment: Requires Clay or Treg research with the filters above. I did not name prospects because none could be verified from the research. Existing customers usable as lookalike seeds for S1: Risevest, Flutterwave, Mono, Kredete, GetEquity, Mira, GO54 [customers].

Segment assessment (all INFERRED, no deal data):

| Segment | Signal density | Product fit | Penetrability |
|---|---|---|---|
| S1 | High: funding, hiring and headcount data exist for tech and finance | High: most named customers | Medium: LinkedIn coverage for Nigerian startups is likely good, unverified |
| S2 | Medium: hiring data yes, funding signals not useful | Medium: frontline fit with WhatsApp and USSD, few named customers | Medium: Google Maps may add physical signals, unverified |
| S3 | Medium: more public footprint | Unknown: no known-size customer | Medium |

### Angle per cell (segment by persona)

PaidHR is one product suite, so the angle changes per cell. Pillars come from `messaging.md`: P1 compliance, P2 one platform, P3 employee pay access, P4 reach every worker. All angles are INFERRED hypotheses to test.

| | Champion: HR lead | Economic buyer: founder, CEO or finance head | Influencer: payroll and finance operations |
|---|---|---|---|
| **S1: Nigerian tech or finance, 20 to 200** | P2 then P1: payroll, hiring, leave and filings in one place instead of separate tools; "Hire without the hundred spreadsheets" [voice] | P1: filings and 13th-month payroll handled before the 31 January 2027 return [market] | P1: payroll closes on time and journals push to your ERP ("Your ERP stays") [company] |
| **S2: Logistics, retail, manufacturing or banking, 20 to 200** | P4 then P2: payslips, leave and earned wages on WhatsApp and USSD for staff without desks [company] | P3 then P1: employees get earned pay at no employer cost by default, with penalties avoided [company], [market] | P1: PAYE, pension, NHF and NSITF filed after each payroll run [voice] |
| **S3: Enterprise, over 200** | P2: performance (OKRs and Balanced Scorecard) next to payroll for HR administrators [company] | P1 and cross-border: compliance liability and staff paid in several currencies (49 per most sources) [company] | Payroll API, open API keys and a dedicated product specialist [company] |

## Matrix 2: Signals

Scoring uses the four tests from the playbook: clear buying reason (R), enough volume (V), data you can get (D), natural story (N). High is 2, Medium is 1, Low is 0, total out of 8. Volume is INFERRED for every signal because the research has no counts. Status values: VERIFIED, VERIFIED (COMPOUND), PARTIAL, KILLED.

Forcing question: could a Clay operator or Treg user run this today with no ambiguity? Each row names the exact tool and price from the Treg catalog (checked 2026-12-06).

### Scorecard

R = clear buying reason, V = enough volume, D = data you can get, N = natural story. Each is 0 to 2, total out of 8.

| ID | Type | Signal | Mother intent | R | V | D | N | Total | Status |
|---|---|---|---|---|---|---|---|---|---|
| SG1 | Universal | Posting for HR, payroll or people-ops roles (HR Manager, Payroll Officer, Payroll Accountant) | Hiring specific roles | 2 | 1 | 2 | 2 | **7** | VERIFIED for the tool; volume and Nigerian coverage of search unproven |
| SG2 | Universal | Many open roles at once (3 or more across functions) | Companies in hypergrowth (hiring velocity) | 1 | 1 | 2 | 1 | **5** | PARTIAL: the threshold is INFERRED |
| SG3 | Universal | Headcount crossing 20 or 100 employees (PaidHR plan bands) | Companies in hypergrowth (headcount) | 1 | 1 | 1 | 1 | **4** | VERIFIED (COMPOUND): LinkedIn counts lag (PaidHR shows 69 employees against an 11 to 50 band) [company]; pair with SG1 |
| SG4 | Universal | New Head of People, HR Director, CFO or Finance Manager in the last 90 days | New leadership | 2 | 0 | 1 | 2 | **5** | PARTIAL: reason is INFERRED from the playbook, not from Nigerian data |
| SG5 | Universal | Funding round announced in the last 6 months | Companies fundraising or growing | 1 | 0 | 1 | 2 | **4** | PARTIAL: Africa coverage UNVERIFIED. PaidHR's own seed was oversubscribed, so investors exist [company] |
| SG6 | Niche-specific (regulatory) | Nigeria Tax Act deadlines: annual employer return due 31 January 2027; PAYE on gratuity, bonuses and 13th-month pay; rent-relief evidence | Regulatory changes | 2 | 2 | 2 | 2 | **8** | VERIFIED (COMPOUND): applies to every employer, so it sets timing, not who to target [market] |
| SG7 | Niche-specific (regulatory) | Kenya NSSF phase four (1 February 2026) and SHIF 2.75% deduction | Regulatory changes | 1 | 1 | 1 | 1 | **4** | PARTIAL: Housing Levy status disputed and rates not verified against NSSF or KRA [market] |
| SG8 | Universal | Announcing a new country, office or branch | New product launches or expansion | 1 | 0 | 1 | 2 | **4** | PARTIAL: needs a keyword filter on post text |
| SG9 | Niche-specific (physical) | Multi-location footprint (branches, stores, depots) | Niche-specific play | 1 | 1 | 1 | 1 | **4** | PARTIAL: Nigerian Maps coverage UNVERIFIED; links to the frontline pitch by inference |
| SG10 | Universal | Job postings that name a competitor tool (SeamlessHR, Workpay, Sage) | Companies using specific software | 1 | 0 | 1 | 1 | **3** | VERIFIED (COMPOUND): technographics only work paired with SG1 or SG4 |

### Data source and tool

| ID | Data source | Tool and price (Treg, checked 2026-12-06) | Applies to |
|---|---|---|---|
| SG1 | LinkedIn jobs, Lagos, Abuja, Nairobi | `harvestapi.linkedin.search.jobs` $0.001 per call; `blitzapi.jobs.company` $0.001 per result (proven on PaidHR's Lagos postings); `treg.companies.jobs.search` routed, variable. Clay alternative: Find Jobs at Company | S1, S2, S3 |
| SG2 | LinkedIn jobs, counted per company | `blitzapi.jobs.company` $0.001 per result, aggregate count per company | S1, S3 |
| SG3 | LinkedIn company profile and history | `harvestapi.linkedin.company.profile` $0.004; `companyenrich.companies.workforce` $0.0098 with history | S1, S2 |
| SG4 | LinkedIn profiles | `crustdata.people.search` $0.009 per result; `treg.people.search` routed, variable; `leadmagic.x.job-change-detector` $0.075 per call | S1, S2, S3 |
| SG5 | Funding feeds | `getleadsio.companies.funding.feed` $0.000855 per result; `aviato.companies.funding_rounds` $0.01 per success | S1 only |
| SG6 | DLA Piper, Forvis Mazars, EY (dated, public) | No tool needed. Calendar overlay on SG1 to SG4 | S1, S2, S3 (Nigeria) |
| SG7 | RSM, EY and Native Teams summaries | No tool needed. Calendar overlay | S2 Kenya only |
| SG8 | Company LinkedIn posts, news | `harvestapi.linkedin.company.posts` $0.004 per call; `treg.companies.news` routed, variable | S1, S3 |
| SG9 | Google Maps listings | `litescrape.google.serp.maps` $0.00015 per success; `serper.google.serp.places` $0.001 per call | S2 only |
| SG10 | Job post text | `jobspipe.companies.technologies` $0.00588 per success | S1, S2, S3 |

Universal signals: SG1, SG2, SG3, SG4, SG5, SG8, SG10 (7). Niche-specific: SG6, SG7, SG9 (3). The Clay or Treg build for SG1 to SG4 is the same for all three segments, with only the job-title keywords and headcount filters changing.

### Signals considered and killed or parked

| Signal | Decision | Why |
|---|---|---|
| Funding for S2 and S3 | Killed | The playbook says fundraising signals only work in VC-backed markets; logistics, retail, manufacturing and banking mid-market rarely appear in funding feeds |
| Website visitor identification | Killed | Individual-level identification works for US companies with 20k+ monthly visitors only, per the playbook |
| BuiltWith technographics for payroll or ERP tools | Killed | BuiltWith cannot detect backend tools, per the playbook. SG10 uses job postings instead |
| LinkedIn content engagement | Parked | The playbook flags low volume in emerging markets; not tested for Nigeria |
| Free competitor launch (LeadstackHR, June 2026) | Parked | Not a company-level signal; used only as context [competitors] |

## Top signals to build first

| Rank | Signal | Why |
|---|---|---|
| 1 | SG1: HR, payroll or people-ops role posted | Highest total among company-level signals (7 of 8). The tool is the only one proven on Nigerian data, it costs $0.001, and the story is plain: "I saw you are hiring a payroll accountant". Highest volume of any universal signal per the playbook |
| 2 | SG6: Nigeria tax deadline as an overlay on SG1 | Scores 8 of 8 but cannot choose accounts alone. Stack it on SG1 to give timing and a reason to reply before the 31 January 2027 return |
| 3 | SG4: New HR or finance leader | A new leader reviews tools early, per the playbook. Reason and story are strong. Volume is low, so run it as a second workflow, not the first |
| 4 | SG3: Headcount crossing 20 or 100 | Maps directly to PaidHR's own plan bands [company]. Weak alone because of stale LinkedIn counts, so use it as a filter on SG1 |
| 5 | SG5: Funding round (S1 only) | Fits the Rank 1 segment, where tech and finance companies raise. Africa coverage is unverified, so pilot it on 20 accounts before committing |

Start with SG1 plus SG6 on S1. Pilot on the first 20 accounts and check three things: the search returns Nigerian HR roles at all, the matched companies pass the S1 filters, and the cost per account stays near a cent. The research cannot say how many accounts qualify. That is the first number to measure.

## Matrix 3: Workflow tracker

One row per signal that was not killed. Remaining template columns (Campaigns, Campaign Status, Launch Date, Campaign Name, Persona, Industry, Company Size, Enrichment 1 to 5, Channel, Iteration, Changelog, Clay URL, Copy URL, Total Leads, Steps, Total Emails, Progress, Bounce) stay blank until campaigns launch.

| W # | Status | Workflow name | Mother intent |
|---|---|---|---|
| W1 | Planned | HR and payroll role hiring | Hiring specific roles |
| W2 | Planned | Hiring velocity | Companies in hypergrowth (hiring velocity) |
| W3 | Planned | Headcount band crossing | Companies in hypergrowth (headcount) |
| W4 | Planned | New HR or finance leader | New leadership |
| W5 | Planned | Recent funding, tech and finance | Companies fundraising or growing |
| W6 | Planned | Nigeria tax deadline overlay | Regulatory changes |
| W7 | Planned | Kenya statutory change overlay | Regulatory changes |
| W8 | Planned | New country or office announcement | New product launches or expansion |
| W9 | Planned | Multi-location footprint | Niche-specific play |
| W10 | Planned | Competitor tool in job posts | Companies using specific software |

## Open questions

- How many accounts pass the S1 filters in Nigeria? No count exists in the research.
- Do the job and headcount tools cover Nigerian and Kenyan companies well enough? Test on 20 accounts.
- Which segment actually closes fastest? Win and loss data is not in the research.
- Is the 20 to 200 band right for S1, or does PaidHR win more at 50 to 100?
- Who is the right sender for outbound? Sender is Not found in `facts.md`.
