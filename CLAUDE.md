# PaidHR GTM Context OS

## Company
PaidHR (paidhr.com) is a Lagos-based HR and payroll platform for African employers, covering payroll, statutory remittance, HRIS, performance, cross-border payroll and earned wage access (source: context/docs/research/company.md).

## How this folder works
- `context/icp/`: ideal customer profiles and segments. Read before targeting, scoring or writing to any audience. Files: `icp.md`, `personas.md`, `signal-matrix.md` (segments, scored signals, tracker; `signal-matrix.html` is a readable view).
- `context/positioning/`: positioning, category and competitor framing. Read before writing any message or pitch. Files: `positioning.md`, `value-proposition.md`, `competitors.md`.
- `context/messaging/`: value props, proof points, tone and approved claims. Read before drafting any copy. Files: `messaging.md`, `facts.md` (only source of names and numbers).
- `context/brand-kit/`: logos, colors, fonts, voice rules. Read before producing anything visual or branded. File: `brand.md`.
- `context/docs/research/`: raw research notes with source links. Read when you need a company fact or its citation. Also `context/docs/case-studies.md` for customer stories.
- `knowledge-base/playbooks/`: repeatable GTM workflows and specs. Read before running or building a workflow.
- `knowledge-base/learnings/`: what worked and what did not. Read before repeating or changing an approach.
- `inspiration/`: ads and examples to learn from, with source links. Read before writing copy or designing a campaign.
- `meetings/`: meeting notes and call summaries. Read when preparing follow-ups or checking past decisions.
- `output/campaigns/`: finished drafts and campaign assets. Write deliverables here; read to avoid duplicating past work.
- `output/outbound/`: outbound sequences, emails and call scripts. Write drafts here; read before sending anything or reusing copy.
- `output/social/`: social posts and content drafts. Write drafts here; read before publishing or repeating a topic.
- `output/data/`: lead lists, signal matrices and analysis outputs. Read when you need prior data; CSV and XLSX files stay out of Git.
- `tools/`: scripts and integrations. Read before automating a task or adding a tool.
- `weekly-priorities/`: one file per week (YYYY-Www.md). Read at the start of every session.
- `work-log/`: one log per week, matching the priorities file. Read to see what changed; append after every change.
- `.claude/skills/`: reusable Claude skills for this project. Read when a task matches an existing skill.

## Rules
- Cite a source (URL or file path) for every company fact.
- Never invent numbers. If a figure has no source, say it is unknown.
- No em dashes in any copy.
- Ask before sending or publishing anything.
- Log every change in this week's work log.

## Tools
- **treg** (CLI, `./tools/bin/treg`): paid data lookups. Check the price before every call. Run with `TREG_CONFIG=.treg/config.json` (set in `.claude/settings.local.json`). Never commit `.treg/` or tokens.
- **Miro** (MCP, plugin `miro@miro-ai`): diagrams and boards. Connected.
- **Notion** (MCP, `.mcp.json`): where finished docs are published. GitHub stays the source of truth. Ask before publishing. Added, but approve it and sign in with `/mcp` before first use.

## Skills
Project skills in `.claude/skills/`. Run the one that matches the task. Many name Clay, EmailBison, Instantly or PlusVibe, which are not set up here yet.
- `signal-matrix`: build ICP and signal matrices by segment.
- `campaign-strategy`: generate 15-25 outbound campaign ideas.
- `build-workflow-spec`: turn one idea into an approved workflow spec.
- `campaign-copy`: write cold email and DM copy from an approved spec.
- `campaign-qa`: QA a table or campaign against its spec.
- `campaign-contract`: write the Clay build sheet for a campaign.
- `clay-build-plan`: step-by-step Clay build guide and flow diagram.
- `design-clay-table-json`: write the Clay table JSON from a contract.
- `import-clay-table`: import a table into Clay and test it (spends credits).
- `build-clay`: build or audit a Clay outbound workbook.
- `prompt-builder`: build reusable per-row AI prompts.
- `save-clay-schema`: save an approved table to the local registry.
- `export-tables`: export Clay tables to CSV.
- `calculate-costs`: report spend on one Clay table.
- `workspace-cost-audit`: report a month of Clay workspace spend.
- `inbox-placement-test`: test cold email inbox placement (builds real campaigns).
- `miro-gtm-flowchart`: draw a GTM system as a Miro flowchart.
- `agent-browser`: drive a browser to click, fill forms and scrape.
- `crawl4ai`: crawl sites to Markdown, free and local.
- `treg`: paid data lookups through Treg.
