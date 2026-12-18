# Principles: who we learn from — Nextday standard

**We do not invent methods. We pick the proven one, write down where it comes from, and implement it 10 out of 10.**
Most of what Nextday does has been solved by someone who spent a career on it: dimensional warehouses (Kimball),
selling (Hormozi), measuring whether something worked (controlled experiments). Few people implement those methods
fully. Doing exactly that is the business: boring, proven, done properly, made fast with AI and MCP.

This page is the index. Every area of the company has one source, our own version of it, and a check that shows
whether we follow it. Like [NAMING.md](NAMING.md), every repo's `CLAUDE.md` points here.

## The rule

1. **Before designing anything, find the area below and read its source and our version.** Build from those.
2. **No area fits?** Pick a recognized method (a book, a standard, a well-known practitioner), add a row here, then
   build. Never design from a blank page.
3. **We deviate only on purpose.** When our version differs from the source, our version says so and why, in one line
   ("not Inmon: one star schema per client is enough at our size"). An undocumented difference is a bug.
4. **One source per area.** Two mentors with opposite advice in one area means we have not decided yet; decide and
   write it down.
5. **Lessons are dated and kept.** What we learn while implementing goes into the area's lessons file, so the next
   person (or Claude) does not learn it again.

## The index

| Area | Source we follow | Our version | How we check |
|------|------------------|-------------|--------------|
| **Sales, leads, offer** | Alex Hormozi: *$100M Offers* (value equation, guarantees), *$100M Leads* (the Core Four: warm outreach, cold outreach, content, paid ads; Rule of 100; lead magnets) and his lead nurture method (contact within 5 minutes, call first and double dial, 7+ touches in the first week, first meeting within 72 hours, confirmation and reminders, book the next meeting at the meeting) | The sales playbook (*söluleikbók*, Claude Docs); lead alert and meeting reminder workflows (Zapier); morning list and CRM sweep (Claude scheduled tasks); booking page in HubSpot | Friday scoreboard: touches per day, first contact within 5 minutes, lead → booked, booked → showed, showed → yes |
| **Trial, price and billing** | David Skok, *SaaS Metrics 2.0* (flat monthly recurring revenue, billed in advance); Common Paper order form (free pilot that rolls into the subscription unless cancelled) | Order form per customer (Icelandic): free trial of about 30 days, always running to the **last day of a month**; then a flat monthly fee without VAT, invoiced on the **1st of each month, in advance, for that calendar month**, 14 days to pay, cancel by email at month end. Invoices from Konto as an e-invoice (skeytamiðlun, lands in the customer's DK) plus a krafa in their online bank. Deliberately **no** guarantee or "money found" promise (dropped 18 Dec 2026: Icelandic buyers do not care about it) | Every customer invoiced on the 1st; no partial-month invoices; every paying customer has a signed order form |
| **Positioning** (what Nextday is, for whom, against what) | April Dunford, *Obviously Awesome* | Sales playbook: customer, comparison table (consultancy vs hire vs Nextday) | Every ad, page and call opens with the same one-line position |
| **Ad copy and messaging** | Eugene Schwartz, *Breakthrough Advertising* (five levels of awareness); Hormozi's hooks | nextday-platform `docs/guidelines/paid-social.md`; the free leak scan hook | Each ad names the awareness level it is written for |
| **Sales calls** | Hormozi's CLOSER framework (*$100M Closing*); Rob Fitzpatrick, *The Mom Test* for questions | Sales playbook, *Fundurinn og lokunin* (15 minutes) | Every meeting ends with yes, no or the next meeting booked |
| **Keeping and growing customers** | Mehta, Steinman and Murphy, *Customer Success* | Monthly 15-minute review | Renewal rate |
| **Data warehouse** | Ralph Kimball, *The Data Warehouse Toolkit* (dimensional modeling: star schema, declared grain, conformed dimensions, slowly changing dimensions), in medallion layers (bronze → silver → gold). Deliberately **not** Inmon's normalized enterprise model: one star per client is enough at our size | nextday-platform `docs/guidelines/data-warehouse.md`, `warehouse-vocabulary.json`, `docs/lessons/warehouse.md`; skill `nextday-data-warehouse` | `npm run check` lints names and layers; one money check per finding; reconciliations tie to the source |
| **Accounts and reporting lines** (which account is cash, revenue, debt) | The statutory format of the annual accounts (*lög um ársreikninga* nr. 3/2006) as the lines; Kimball's account dimension with its hierarchy as columns; the client's own filed annual accounts (ársreikningaskrá) as the answer key | nextday-platform `docs/adr/0023-account-reporting-lines.md`: level 1 statutory lines, level 2 operating lines (cash, credit line, VAT, payroll); the map is the client's data in its warehouse, never git, never an account's name | A map counts only when a filed year ties to the króna on every line (`get_<slug>_annual_accounts`); tie again each year the client files |
| **Standard vs a client's own** (what goes into shared code, what stays with one client) | SAP's *clean core* extensibility: keep the core standard; configuration before extension; extensions only through released extension points, decoupled so upgrades never break them; custom code tracked as debt and moved back to standard when it can be ([SAP: clean core extensibility](https://www.sap.com/documents/2024/09/20aece06-d87e-0010-bca6-c68f7e60039b.html)) | nextday-platform `docs/adr/0020-standard-core-and-client-extensions.md`: fix at the source, then a shared rule with a setting, then the client's statement saved as data, then a client module; promoted to standard when a second client needs it | A test fails on a client slug in shared code; each client's `CLAUDE.md` lists what is its own |
| **Source systems (DK and others)** | The vendor's own documentation and support cases, never memory | nextday-platform `connectors/<system>/` (README, lessons, onboarding) | A fix goes into the shared connector and its lessons in the same PR |
| **Did an action work** | Controlled experiments: random holdouts, CUPED (Deng, Xu, Kohavi, Walker 2013); synthetic control (Abadie) considered and rejected for small samples | nextday-platform `docs/guidelines/measurement.md` | Power checked before a promise; verdicts state their method |
| **AI agents and MCP** | Anthropic's guidance on building agents and tools, and the Model Context Protocol specification | nextday-platform `docs/guidelines/mcp-tools.md` (one tool per business question; serving modes; never estimate a missing number) | Tests for numbers, permissions and refusals |
| **Dashboards and design** | Elastic and PatternFly dashboard guidelines, Laws of UX | nextday-platform `docs/guidelines/design.md`; dataviz skill | `npm run design`; screenshots reviewed |
| **Privacy and client data** | GDPR (articles 28, 30, 33) as enacted in Iceland, lög nr. 90/2018 | nextday-platform `docs/guidelines/company.md`, `security.md`; each client repo's `docs/PRIVACY.md`; processing agreement before any data is read | Agreement signed by someone with authority before the first DK read; deletion runbook |
| **Engineering** | Short branches from `main` with pull requests, Conventional Commits, semantic versioning | [CONTRIBUTING.md](CONTRIBUTING.md); nextday-platform `docs/guidelines/engineering.md`, `deploy.md` | `npm run verify`; one approval and green CI; nothing deployed that is not on `main` |
| **Running the company** | Gino Wickman, *Traction* (EOS): scorecard, quarterly goals, weekly review | Friday scoreboard (morning list); weekly tasks | Quarterly goals written; scorecard every Friday |
| **Founder time** (one-person company, no hires) | Dan Martell, *Buy Back Your Time* (audit, then automate what is neither money nor energy; record once, turn into a playbook) | Claude skills and scheduled tasks, Zapier workflows; [CONTINUITY.md](CONTINUITY.md) | Each repeated task is a skill, a workflow or a scheduled task; nothing important lives only in Baldvin's head |
| **Customer contracts** | Common Paper's standard cloud service agreement | nextday-platform `docs/guidelines/templates/` (order form, processing agreement) | Signed before the first read; names the current company |
| **Company finance** | David Skok, *SaaS Metrics 2.0* (MRR, churn, CAC, payback); Mike Michalowicz, *Profit First* for cash | nextday-platform `docs/guidelines/company.md` | Monthly: MRR, churn, cash buffer |
| **Security standard** | ISO/IEC 27001 controls as a checklist; OWASP ASVS for the portals | nextday-platform `docs/guidelines/security.md`; weekly security watch | Answers a customer's security questionnaire from the docs |
| **Incidents** | Google, *Site Reliability Engineering* (severity, postmortems without blame) | nextday-platform `docs/lessons/operations.md` | Every incident gets a dated lesson and the customer is told |
| **Usability** | Steve Krug, *Don't Make Me Think* | nextday-platform `docs/guidelines/design.md` | A busy owner gets the page in five seconds |
| **Email and calendar** | Our own standard: Baldvin's voice, one ask per email, 15-minute Teams meetings, the booking page | Skills `baldvin-email-voice`, `outlook-threaded-reply`; sales playbook | Drafts follow the voice skill |
| **Names** | Our own standard (written once, used everywhere) | [NAMING.md](NAMING.md) | Lints in each repo |
| **Maturity** | Our own model, deliberately not DCAM or ISO 8000-62 (and never sold as either) | nextday-platform `docs/guidelines/maturity.md` | Evidence before a rating |
| **Icelandic on every page** | Plain written Icelandic from the context, never translated | nextday-platform `docs/guidelines/icelandic.md`, `icelandic-phrases.json` | `npm run check` rejects banned phrases |

## Adding or changing a row

A pull request to this repo: the area, the source (book, standard or person, with a link where there is one), where
our version lives and how we check it. Change the source only with a reason written in the PR; then update our version
in the same week, so the index never points at a method we no longer use.
