# Ten Today — Sales-to-Finance Deal & Discount Approval System

**Live:** [tentoday.vercel.app](https://tentoday.vercel.app) · **Product:** [tentoday.vercel.app/app.html](https://tentoday.vercel.app/app.html) · Built by **Rupak Ghanpathi**, ex-HDFC Bank Business Analyst

## Business problem
Deals stall between the sales rep and the approver, and discounts given after a sale often don't pay back. Reps sit on 100+ open leads with no clear next action, and a pending discount leaves nobody owning the clock.

## System design & controls
- **Today, capped at 10:** each rep gets 10 ranked actions with a reason for each; rescheduling can't fake "on time".
- **Approval routing:** a discount ask freezes the rep's task and moves the clock to the approver, who sees the ask, the margin floor and the customer's overdue balance. Limits by role; nobody approves their own ask.
- **Post-sale discount controls:** seven checks (break-even, right approver, paperwork, GST acceptance, cash received, record integrity); a failed check becomes a ticket with an owner and a deadline.
- **Tamper-evident record:** every ask, decision and order is SHA-256 hash-chained; approvals hand off to Every Rupee for settlement.
- **Tested:** 86 automated tests, 30 UAT cases, and the approval flow also built on ServiceNow with 6 ATF tests.

## Live demo
[Product](https://tentoday.vercel.app/app.html) · [Discount controls](https://tentoday.vercel.app/app.html#controls) · [Executable specification](https://tentoday.vercel.app/cockpit.html) · [Case: one ₹64,000 discount](https://tentoday.vercel.app/case.html)

> Built Sep–Dec 2026, the way I worked at HDFC: BRD → rules → UAT → release. Every change is in the commit history.

## Where it fits
Deals stall between the rep and the approver. Industry surveys suggest slow approvals cost deals: in Conga's own survey, 45% of companies lost a deal in six months to slow quote approval ([Conga](https://conga.com/resources/blog/how-shorten-your-sales-cycle-fix-handoffs-not-hustle), vendor survey). Ten Today freezes the rep's follow-up while a discount approval is pending, puts the clock on the approver, and shows the three numbers needed to decide: ask, margin floor and the customer's overdue balance. Validate with sales heads before relying on it.

## The product (new)
**[tentoday.vercel.app/app.html](https://tentoday.vercel.app/app.html)**: Ten Today as a working product. Switch between Rahul and Neha (sales reps), Kavita (sales manager) and Arjun (sales head); each can only do their own part.
- **Rep:** Today capped at 10 and ranked by the four rules, each with a reason. ✓ Done needs an outcome, and a stage move creates the next task once. Reschedule keeps ageing from the original target, and a second move needs a blocker. On hold needs a reason and a revisit date, and the task comes back by itself.
- **Discount ask:** freezes the task and routes it. Kavita takes up to 10% within the margin floor. The sales head takes anything above that, or any customer 30+ days overdue.
- **Approver:** sees the ask, the margin floor and the overdue balance, then approves with a cap and an expiry, counters (the rep accepts or declines) or sends it back with a reason. Nobody decides their own ask, and nothing stays stuck.
- **Manager:** sees the workload, and a move needs confirming first. Frozen tasks and tasks with an approved discount stay with their rep.
- Every rule lives in `site/engine.js` and is tested in `tests/engine.test.mjs` (35 tests, `node --test tests/engine.test.mjs`), including approval escalation, dealer credit (limit and credit days), schemes with maker-checker and the Every Rupee handoff contract v1. Every action shows its result and the next step.

**Also enforced:** a placed order can't carry more discount than was approved (cap plus scheme), an expired approval blocks the order, and one approval covers one order. Sundays and holidays don't count toward the approval deadline. A manager on leave hands approvals to a stand-in for set dates, logged as "acting for". Discount effectiveness shows win rate with and without discounts. CSV import of dealers and tasks is all-or-nothing, and approvals and orders export to CSV.

**Buckets, MIS-style:** each dealer sits in one bucket (FMCG or Pharma) and each rep owns buckets. A manager can move a task within its bucket. A wrong-bucket move becomes a transfer request with a reason that a different manager must approve, and the task stays put until then.

**Sealed approval record:** every ask, decision, hand-over and order is fingerprinted with SHA-256 together with the entry before it (a hash chain, not a blockchain). The bar at the top of the product verifies it live and can simulate an insider edit. Approvals sent to Every Rupee carry a fingerprint, so finance can see whether the link was edited on the way.

## Discount controls (live at `/app.html#controls`)
Seven checks on every discount given after a sale: is it worth it (break-even before anyone approves), is the right person saying yes, is it really a discount (a promotion payment, a damaged-goods return, or a payout that also carries the buyer's ad bill), is the paperwork right and on time, did the buyer accept it on the GST portal, did the right money arrive, and can anyone change the record. A failed check becomes a ticket with an owner, a deadline and the rupees at stake; every step is hash-chained.

What a reader should get from one screen: the money at risk, which checks are failing, and the payout advice that shows one bank credit carrying two different things (a discount and an ad invoice). The rules are tested in `tests/controls.test.mjs` (31 tests); rules are effective-dated, so a note issued before 1 Nov 2026 is judged under the old rule and one after under the new one.

## Executable specification
`site/cockpit.html`: the rules, running. A phone with the Today queue capped at 10 and ranked by the four rules; ✓ Done, Reschedule (original target still counts), On hold (blocked without a reason and revisit date), Stage moved (auto-closes and creates the next task once). Beside it, the manager's workload view with a confirm-first rebalance that never moves approvals to a rep, the live metric (% done within original target) and guardrail, an audit trail, 18 executable UAT cases covering every edge case in the study, a "Close the day" review (the daily loop from the 1-3-5 method: unfinished work carries over and keeps ageing, never silently postponed), plus two anti-gaming rules (a second reschedule needs a blocker and keeps ageing from the original target; a pending discount approval freezes the rep's task for that customer and shows ask, margin floor and the customer's overdue balance), and Jira-ready story and UAT CSVs. Synthetic data; runs in the browser.

**[Read the full case study (PDF, 4 pages)](Sales_ToDo_Module_Case_Study.pdf)** · **[One-pager (PDF)](Sales_ToDo_Module_One_Pager.pdf)**

[![One-pager preview](preview.png)](Sales_ToDo_Module_One_Pager.pdf)

## The problem
On a phone, a list of everything is a list of nothing. The quote that's going cold looks exactly like the 40 records around it.

## The ranking rule (applied in this order)
1. **Priority tier**: P1 = 5+ days past target · P2 = 1–4 days · P3 = due today
2. **Blocking stage**: within a tier, approvals come first
3. **Days overdue**: older before newer
4. **Deal value**: only a tie-break, so a big deal doesn't jump the queue

Callbacks are pinned at the time the customer agreed. Future tasks wait in an Inbox.

## Design decisions
| Decision | Trade-off |
| --- | --- |
| Rules, not AI, in V1 | Less clever ranking, but a salesperson can see why a task is on top |
| Tasks close when the stage moves | No asking someone to qualify a lead that's already qualified |
| Four push triggers only | Fewer alerts, so the important one gets read |
| Workload view, not scores | Managers rebalance stuck work; no productivity rankings in V1 |

## How I'd know it worked
% of tasks done within their **original** target, so rescheduling can't fake "on time". Guardrail: tasks rescheduled 3+ times.

## Skills shown
Problem framing · workflow and state design · prioritisation rules · edge cases · MVP scoping · success metrics and guardrails

