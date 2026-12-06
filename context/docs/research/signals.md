# Signals: public evidence that a company needs PaidHR now

Raw research, not conclusions. Source tags [S#] map to the table at the bottom. All checked 2026-12-06. INFERRED marks inference. "Not found" means I looked and could not find it. This file lists signal types, the public evidence that supports each, and how to detect them. It is not a scored matrix yet.

## 1. Compliance deadlines

- Nigeria Tax Act 2025 effective 1 January 2026 with new PAYE bands, rent relief replacing CRA, taxable gratuity and bonuses. [S1]
- Annual employer return due 31 January 2027. Late filing penalty NGN 100,000 for the first month and NGN 50,000 for each month after. [S1]
- Penalties for failing to deduct (40%) or remit (10% plus interest) PAYE come from one source (DLA Piper). [S1]
- Kenya: NSSF phase four effective 1 February 2026; SHIF 2.75% employee deduction; Housing Levy status disputed. [S2]
- INFERRED: employers still on spreadsheets or on payroll software not updated for 2026 are the most exposed. A prospect saying it has not updated payroll for the new tax law is a strong signal. Not yet observed in the sources.
- See market.md for the full detail and the conflicts between sources.

## 2. Hiring signals (prospect-side)

What to look for (INFERRED from PaidHR's own ICP statements):
- A company posting HR Manager, HR Officer, Payroll Officer or People Operations roles, which suggests the HR function is being built or overloaded.
- Rapid headcount growth into PaidHR's plan bands: Standard "20 - 100" employees and Enterprise "100+". [S3]
- Hiring across several African countries, which fits PaidHR's cross-border and multi-entity claims. [S4]

Public evidence of the pattern on PaidHR itself: PaidHR is hiring an Account Executive in Lagos (posted 2026-08-08) and a Brand & Content Intern in Lekki (posted 2026-01-23). The CEO posted on 2026-10-02: "Hiring sales executives across senior and junior positions at the organization." That is a signal about PaidHR, not about its buyers. LinkedIn shows 69 employees. [S5], [S12]

## 3. Funding signals

- PaidHR's own ICP in funding terms: Not found. PaidHR does not state a funding-stage ICP.
- INFERRED: recently funded African startups (seed to Series B) hiring fast are a natural fit, since PaidHR's investor, Accion Venture Lab, and its use of funds both point at growth-stage SMEs and enterprises. [S6]
- Detection: funding news on TechCabal, Techpoint, Disrupt Africa, then match to headcount.

## 4. New HR leaders

- Not found as a sourced PaidHR signal. INFERRED standard trigger: a new Head of People, HR Director or CFO usually reviews tooling in the first 90 days.
- Detection: LinkedIn posts "I'm happy to share that I'm starting a new position" for HR titles, or company posts announcing hires.

## 5. Expansion signals

- PaidHR claims cross-border payroll in "45+" to "49" currencies. [S4]
- Ghana is a new market: WhatsApp and USSD access launched across Nigeria, Ghana and Kenya on 2026-10-19. Frontline and distributed workforces in those countries are the stated target ("I'm happy to chat"). [S12]
- A company announcing new country offices, EOR use, or contractors abroad matches the cross-border pitch. INFERRED.
- Competitor pull: Workpay sells EOR and payroll in 54 African countries, so firms comparing EOR options are in market. [S7]

## 6. Switching signals

- Free competitors entering (LeadstackHR free platform, June 2026) and PaidHR's own "FREE December payroll or 13th-month payroll" offer (2026-12-02) both give a year-end window to switch. INFERRED. [S8], [S9]
- Employee-complaint patterns (late salaries, wrong deductions) are asserted by vendors but I found no measured data. [S10]

## 7. Employee financial-wellness signals

- PaidHR sells EWA and loans: "Support your team without spending a naira." [S3]
- INFERRED: employers with salary-advance requests, retention problems, or low pay bands relative to PaidRight benchmarks (median monthly gross ₦217,000 in PaidHR's own report) are candidates. [S11]

## 8. PaidHR's own demand-gen activity (context for timing)

- Events: GITEX Nigeria 2026, Hall 5, Stand H5-S097 (post 2026-08-31); Moonshot 2026 (post 2026-10-28); PaidHR Thrive Series on 2026-09-10, 12 PM WAT. [S9]
- Content: PaidRight Salary Benchmark Report 2026, statutory remittance posts, performance management series, WhatsApp bot launch. [S9]
- LinkedIn engagement on the company page is low (most posts 2 to 60 reactions in the last 50 posts) while the CEO's PaidHiring post had 59 reactions. [S9]

## How to detect these signals with Treg (prices checked with treg catalog get, 2026-12-06)

| Signal | Endpoint | Price |
|---|---|---|
| Job postings at one company | blitzapi.jobs.company | $0.001 per result |
| Job postings, routed across providers | treg.companies.jobs.search | variable, check before use |
| LinkedIn company posts | harvestapi.linkedin.company.posts | $0.004 per call |
| X posts by handle | scrapecreators.x.user.posts | $0.00188 per call |
| Resolve a company from a domain | crustdata.companies.identify | free |
| Find a company's domain from its name | hunter.x.domain-finder | free |
| Company tech stack | jobspipe.companies.technologies | $0.00588 per success |
| Company enrichment | treg.companies.enrich | variable, check before use |

Review sites (G2, Capterra): no Treg tool exists and direct fetches returned 403. Not found.

## Sources

| ID | URL | Checked |
|---|---|---|
| S1 | https://www.dlapiperafrica.com/en/nigeria/insights/2026/FAQs-on-payroll-taxes-and-employer-liability , https://www.forvismazars.com/ng/en/insights/local-publications/local-insights/nigeria-tax-reforms-2026 | 2026-12-06 |
| S2 | Search-result summaries: https://www.rsm.global/kenya/sites/default/files/media/RSMEA%20Newsletter%20-%20NSSF%20New%20Rates%20for%202026.pdf , https://help.nativeteams.com/kenya-payroll-changes-2026 | 2026-12-06 |
| S3 | https://www.paidhr.com/pricing , https://www.paidhr.com/earned-wage-access-pade/employers | 2026-12-06 |
| S4 | https://paidhr.com , https://www.paidhr.com/platform/global-payroll-employers | 2026-12-06 |
| S5 | LinkedIn jobs via treg call blitzapi.jobs.company (company https://www.linkedin.com/company/getpaidhr) | 2026-12-06 |
| S6 | https://www.accion.org/news/paidhr-raises-1-8m-seed-round-led-by-accion-venture-lab-to-boost-africas-growing-workforce/ | 2026-12-06 |
| S7 | https://www.myworkpay.com/pricing | 2026-12-06 |
| S8 | https://www.thisdaylive.com/2026/06/19/leadstackhr-launches-free-hr-platform-to-end-nigerias-payroll-spreadsheet-crisis/ (search excerpt) | 2026-12-06 |
| S9 | PaidHR LinkedIn posts via treg call harvestapi.linkedin.company.posts (50 posts, 2026-08-17 to 2026-12-02) | 2026-12-06 |
| S10 | https://www.vanguardngr.com/2026/06/adopt-payroll-tech-or-risk-stagnation-expert-warns-nigerian-smes/amp/ (search excerpt) | 2026-12-06 |
| S11 | TechCabal post about PaidHR's report, posted 2026-10-12, via the same LinkedIn call | 2026-12-06 |
| S12 | CEO LinkedIn posts via treg call harvestapi.linkedin.user.posts (2026-10-02, 2026-10-19) and company profile via harvestapi.linkedin.company.profile | 2026-12-06 |
