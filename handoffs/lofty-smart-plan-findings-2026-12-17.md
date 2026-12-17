# Lofty Smart Plan investigation — findings (2026-12-17)

Source: Lofty REST API via the Lofty MCP connector (read-only). No changes were made in Lofty.
The browser steps (Smart Plan editor, enrolled-lead list, remove-from-plan) could not be run:
the Claude-in-Chrome tools are not available in this cloud session and no computer is attached.
The original handoff file `handoffs/lofty-smart-plan-fix.md` does not exist on any branch of this repo.

## 1. The plan behind the 5:00 AM text  [Verified]

Plan name: **Lofty User Actions - Buyer Back to Website 30+** (a Lofty-library plan, auto-applied
when a lead returns to the website after 30+ days; the `Auto` tag is Lofty, not n8n).

Steps, from the system logs of 4 leads (Brett, Connie, Jessica Blanding, Lucero Rodriguez):

| step | content | timing |
|---|---|---|
| 1 | Auto Email "Welcome Back!" | ~10 min after enrollment |
| 2 | Auto Text "Any listings catch your eye?" → body "Hi {First}, Have any homes caught your eye? Would love to schedule a private showing..." | ~10 min after step 1 |
| 3 | Agent task "Call to see if the lead is thinking about buying a home soon. Stop the smart plan if you reach the lead." | ~10 min after step 2 |

Why 5:00 AM: the text step is NOT scheduled for 5 AM. When step 2 falls at night it is held and
released at exactly 11:00:00 UTC = 5:00 AM Central (= 6:00 AM Eastern).

| lead | enrolled (UTC) | email sent | text sent | local |
|---|---|---|---|---|
| Brett Lavergne | Sat Dec 5 20:50 CST | 21:00 CST | **Sun Dec 6 05:00:08 CST** | held ~8 h |
| Connie B. | Tue Nov 17 22:51 CST | 23:01 CST | **Wed Nov 18 05:00:07 CST** | held ~6 h |
| Jessica Blanding | Mon Dec 14 05:51 CST | 06:01 CST | 06:11 CST | not held |
| Lucero Rodriguez | Mon Dec 14 08:52 CST | 09:02 CST | 09:12 CST | not held |

So Sunday is incidental (Brett happened to browse Saturday night). The real control is the
team-level quiet-hours / texting window, not this plan's step schedule.
[Likely] the window start is 6:00 AM in **Eastern** time: Kris's Lofty profile `timeZoneId` is
`America/New_York`, and 6 AM Eastern = 5 AM Central. Two fixes to look for in the Lofty UI:
(a) set the texting / Smart Plan send window to 9:00 AM–6:00 PM, and (b) check the account/team
time zone is America/Chicago. Lofty help notes a per-step "within" time range exists
(https://help.lofty.com/hc/en-us/articles/4407222860315); no Sunday/day-of-week exclusion was found
in Lofty's docs [Unsure].

## 2. Dereke's Nov 29 5:17 AM text was NOT this plan  [Verified]

Dereke Guilbeau (lead 1138852423375058): the Nov 29 11:17 UTC text is `textType: Manual`
(API-sent), content "Dereke, it's been a minute and I still haven't caught you..." — that is the
n8n follow-up drip, not a Smart Plan. His only Smart Plan is **Buyer Lead - Long-term Drip 2**
(monthly emails at ~13:30 UTC). He has never received the "homes caught your eye" text.
Also, in Lofty Dereke is `leadType 2 = Buyer`, source "Other" — not a Fast Expert seller.

## 3. Leads that have been through "Buyer Back to Website 30+"  [Verified, partial]

The API cannot list a plan's enrollment. Proxy used: leads with the plan's open "Call to see if
the lead is thinking about buying" task (17 leads; open task ≠ necessarily still enrolled).

Seller-type among them:
- **Brett Lavergne** 1146383046345547 — Seller, Fast Expert, stage Past Clients (also on
  "Jeremy-Lofty Long Term Nurture - Seller Leads" since Sep 7)
- Natalie Mattke 1141842254941417 — Buyer+Seller, BoomTown
- Crystal Leblanc 1140461254756641 — Buyer+Seller, Other
- Tabitha Clark 1138810345839809 — Seller+Buyer, Past Clients

Buyer-only: Lucero Rodriguez (tagged "Please do not call DNC"), Jessica Blanding, Connie B.,
Burleylewis Lewis, Kiley M., Alejandra N, Damian Glover, Teesha Bob, Colleen Cormier,
Ursula Harrison, Johnny R., Susan Burns, Danielle M Boullard.

The trigger is website-activity based, so lead type is not checked. The durable fix is a
condition on the trigger (lead type contains Buyer) or a separate seller version of the plan.

## 4. Lisa Dixon (1149549663305466) — not on any Smart Plan  [Verified]

Her system log has zero `AgentAddSmartApplication` events. What she keeps receiving:

- Saved-search **property alert** emails ("1 New Home for Lisa: ...", `emailType: Auto`) and a
  monthly **Market Report** ("Lafayette, LA Real Estate Market Report (Nov, 2026)", Dec 12).
  Since her Dec 3 "stop": 13 alert emails + 1 market report (Dec 4, 6, 6, 7, 7, 7, 8, 9, 9, 10,
  10, 10, 12). Both were auto-created on Oct 13 when the Realtor.com inquiry arrived
  (`SystemPropertyAlertAdd` refId 69789435, `SystemMarketReportAdd` refId 19186530, website
  profile "Based on Search" id 31767519).
- n8n side: weekly Thursday land emails (last: Dec 3 16:15 UTC "A quick note on Lafayette land for
  later", ~2 h after she said stop) and the Thursday texts (last Dec 3). Nothing n8n after Dec 3.

Gap: `search_leads scope=saved_searches` returns 0 saved searches for her, so the MCP's
pause/delete tools have nothing to act on [Unsure why — possibly lead-owned website alerts are not
exposed]. The alerts must be paused in the Lofty UI: lead page → Property Alerts / Market
Snapshot → pause, and ideally mark email unsubscribed. `cannotCall` is already true; `unsubscription`
is false.

## 5. Lofty API capability check  [Verified]

Smart Plans are not in Lofty's public REST API (`openapi.json`: only `/v2.0/plan-tasks/*`, which are
Sales-Agent AI tasks). The MCP connector cannot read a plan's steps, schedule or enrollment, nor
remove a lead from a plan. Those remain UI-only.
