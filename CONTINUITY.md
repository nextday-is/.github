# Continuity: Nextday runs without Baldvin for two weeks — Nextday standard

Nextday is one person on purpose. That only works if every routine runs by itself, every decision has a written
rule, and someone can find everything if Baldvin cannot work. Source: Dan Martell, *Buy Back Your Time*, and EOS
(*Traction*): a business that stops when the founder stops is not finished yet. See [PRINCIPLES.md](PRINCIPLES.md).

## What runs by itself

| Routine | Where it runs | What happens if Baldvin is away |
|---------|---------------|---------------------------------|
| New lead alert, confirmation email to the lead with the booking link | Zapier workflows "Nextday – SMS alert on new lead", "Nextday – lead alert (Trial30 form)" | Leads still get the email and can book themselves |
| Booking page (15 min, Teams) | HubSpot Meetings, `meetings-eu1.hubspot.com/baldvin` | Block the calendar (one all-day "Lokað" event) and nobody can book |
| Meeting reminders and after-meeting follow-up | Zapier workflow "Nextday – meeting reminder texts" | Reminders go to Baldvin's inbox; nothing reaches customers until he sends |
| Lead triage, morning list, CRM sweep, weekly projects, security watch | Claude scheduled tasks | Drafts and briefs pile up; nothing is sent or merged without him |
| Client warehouses (nightly DK loads, money checks) | Cloudflare Workers per client | Keep running; Sentry alerts go to Baldvin |
| Client questions | Clients ask Claude through the Nextday connector (`nextday.is/mcp`) | Answered from the warehouse without Baldvin |

## What still needs Baldvin (and the plan to shrink it)

| Needs him | Why | Next step |
|-----------|-----|-----------|
| Phone calls and meetings | The sale is personal | Booking page and the free leak scan prepare every meeting |
| Approving pull requests, spend, agreements | Safety | Docs-only changes with green checks may merge themselves (to set up) |
| Sending texts | They go from his phone | SMS service sending from "Nextday" (to set up) |
| Onboarding a new client (DK key, agreement, first load) | Done by hand today | One intake form and the onboarding script (`client-onboarding.md`) |

## If Baldvin cannot work (illness, travel without signal)

1. **Pause sales:** one all-day "Lokað" event in the Nextday calendar closes the booking page; pause the Meta
   campaigns in Ads Manager.
2. **Clients keep their data:** warehouses run on their own. Tell clients through one short email from the
   templates; no data work happens until Baldvin is back.
3. **Access for someone Baldvin trusts:** the password manager's emergency access (set up once; never shared
   passwords in documents) opens Microsoft 365, Cloudflare, GitHub, HubSpot, Meta and Zapier. The Microsoft
   break-glass admin account is part of it.
4. **Company:** Nextday ehf., kt. 641126-1360. Bookkeeping, VAT and the bank are listed in nextday-platform
   `docs/guidelines/company.md`.

## Rule

Anything Baldvin does twice by hand becomes a skill, a workflow or a scheduled task, and gets a line in the first
table. Anything only he knows gets written into the repo it belongs to. Review this page each quarter.
