# PaidHR ICP

Built only from `context/docs/research/`. Tags in brackets name the research file: [company], [customers], [competitors], [market], [signals], [voice]. INFERRED means a reading of the research, not a stated fact. Anything the research does not support is under Open questions.

## Working priority (INFERRED, untested)

The research cannot rank segments by win rate, so this order follows the evidence we have. Replace it when deal data arrives.

| Rank | Who | Evidence | Source |
|---|---|---|---|
| 1 | Nigerian tech or finance company with 20 to 200 employees and a company-specific trigger (Layer 3) | 7 of the 12 named customers are tech or finance. PaidRight data and the tax-law pressure are Nigeria-only. 20 to 200 follows the Standard band and the 2025 "under 200 employees" target | [customers], [market], [company] |
| 2 | Nigerian or Kenyan logistics, retail, manufacturing or banking company with 20 or more employees | Stated target in 2025 press, but only two named customers match (Heroshe, ReelFruit) and none is clearly retail or banking | [customers] |
| Unranked | Enterprise (100+ employees) | PaidHR sells an Enterprise plan, but no named customer has a known size | [company], [customers] |

## Layer 1: Firmographic

| Attribute | What the research supports | Source |
|---|---|---|
| Countries | Nigeria, Kenya, South Africa. Ghana appears only in the WhatsApp and USSD launch of 2026-10-19; Ghana customers: Not found | [company] |
| Company size | Standard plan 20 to 100 employees; Enterprise plan 100+ | [company] |
| Stated target (2025 press) | "logistics, retail, and manufacturing businesses with under 200 employees"; banking added by Nairametrics and The Ouut | [customers] |
| Named customers (12 on the case-study page; industry from each blurb, not from what PaidHR does for them) | 7 of 12 are tech or finance: Risevest, Flutterwave, Mono, Kredete, GetEquity, Mira, GO54. The other 5: Heroshe (shipping), AEC and Sygnite (engineering), Noi Polls (polling), ReelFruit (food) | [customers] |
| What the gap means | INFERRED: the stated target and the named customers do not match. Press-stated sectors have two matching names, tech and finance have seven. Confirm the real core before building lists | [customers] |
| Workforce shape | Frontline and distributed workforces: "a frontline or distributed workforce in Nigeria, Ghana or Kenya" | [customers] |
| Cross-border need | Teams paid in several currencies (cross-border payroll, 49 currencies per most sources, 45+ on the home page) | [company] |

Agencies and consultants are a separate channel ("Launch your own Payroll business today!"), not part of this ICP. Score them in their own motion. [company], [customers]

## Layer 2: Technographic

| Signal | What the research supports | Source |
|---|---|---|
| Spreadsheets or Excel for payroll | Asserted by vendors and trade press, not measured. Techpoint: converting SMEs off Excel to paid software "remains a significant uphill battle" | [market], [competitors] |
| Existing ERP | PaidHR pushes payroll journals to finance systems ("Your ERP stays"). SeamlessHR lists Microsoft, Sage, SAP and Oracle integrations | [company], [competitors] |
| Current HR or payroll vendor | SeamlessHR, Workpay, PaySpace (Deel Local Payroll), Cadana, free LeadstackHR | [competitors] |
| Mobile-first workers | CEO cites 195 million active mobile lines and WhatsApp on 95% of Nigerian smartphones (not checked at source) | [market] |

No tech-stack data has been pulled. Treg has `jobspipe.companies.technologies` at $0.00588 per success [signals].

## Layer 3: Intent signals

Calendar triggers apply to every employer, so they set timing, not who to target. Company-specific triggers choose who to target. INFERRED rule, untested: a target needs one company-specific trigger plus a calendar trigger.

### Calendar triggers (timing only)

| Trigger | Evidence | Source |
|---|---|---|
| Nigeria Tax Act | Effective 1 January 2026; annual employer return due 31 January 2027; late penalty NGN 100,000 then NGN 50,000 a month | [market], [signals] |
| Kenya statutory change | NSSF phase four effective 1 February 2026; SHIF 2.75% employee deduction; Housing Levy status disputed | [market] |
| Year-end payroll | PaidHR's own offer on 2026-12-02 for December or 13th-month payroll, with terms | [company] |
| Free competitor | LeadstackHR launched a free platform in June 2026 | [competitors] |

### Company-specific triggers (who to target)

| Trigger | Status | Detect with | Source |
|---|---|---|---|
| Posting for HR, payroll or people operations roles | INFERRED. Not observed for any named prospect | `blitzapi.jobs.company` $0.001 per result | [signals] |
| Headcount crossing 20 or 100 employees | INFERRED from the plan bands. Not observed | `crustdata.companies.identify` free; LinkedIn company profile `harvestapi.linkedin.company.profile` $0.004 per call | [company], [signals] |
| New HR leader, funding round, new country | INFERRED. Not observed | `harvestapi.linkedin.company.posts` $0.004 per call | [signals] |
| Staff paid in several currencies or hiring abroad | INFERRED from the cross-border pitch. Not observed | Job postings and company posts, as above | [company], [signals] |

No company-specific trigger has been confirmed on a real prospect yet. Run the detection on the first 20 Tier 1 accounts before trusting any of these.

## Layer 4: Persona

Three roles, detailed in `personas.md`: champion (HR lead), economic buyer (founder, CEO or finance head), influencer (payroll and finance operations, or an outside consultant). Titles in the research are loose: "HR manager", "HR administrators", "HR leaders", "C-Level" [voice], [company].

## Layer 5: Engagement readiness

| Question | What the research supports | Source |
|---|---|---|
| How do buyers start? | "Book a Demo", "Contact Sales", "Get Started". Pricing is not public | [company] |
| What lead asset exists? | PaidRight Salary Benchmark Report 2026 (25,000+ payroll records, 400+ employers) | [market], [voice] |
| What does onboarding look like? | A blog title mentions "Zero Upfront Costs, Self onboarding"; the post itself was not read | [company] |
| Who owns the evaluation, how long is the cycle, what budget exists? | Not found | none |

## Not a fit, and why

| Segment | Why | Source |
|---|---|---|
| Fewer than 20 employees | No plan band below 20. Workpay's Launch plan targets "smaller businesses" | [company], [competitors] |
| Teams that want a free tool | LeadstackHR is free; Techpoint says Excel users are hard to convert | [competitors], [market] |
| Companies that need an employer of record | Workpay sells EOR. No PaidHR EOR product appears in the research | [competitors] |
| Employers outside Nigeria, Kenya, South Africa and Ghana | Those are the only countries PaidHR names. Confirm before targeting others | [company] |
| Buyers who require SOC 2 or independent reviews | PaySpace shows SOC 1 and SOC 2. PaidHR says "ISO 27001 certified" on the home page but "aligned with" on its policy page. No G2 or Capterra reviews found | [competitors], [company], [customers] |
| Marketplaces and platforms that want embedded payroll infrastructure | Cadana's core pitch. PaidHR's Vuzo is new and its own description was not found | [competitors], [company] |

## Open questions

- The 2025 press says logistics, retail and manufacturing, but 7 of the 12 named customers are tech or finance. Which is the real core?
- Which of the 12 named customers fit the size bands, and what are their headcounts?
- Which segment closes fastest and keeps longest? Win and loss data is not in the research.
- Who signs, and who runs the evaluation, at a 20 to 100 person company versus 100+?
- Is Ghana a real market for payroll, or only for the WhatsApp and USSD launch?
- Does PaidHR sell outside the four named countries?
