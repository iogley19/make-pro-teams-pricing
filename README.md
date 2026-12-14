# Make.com Pro vs Teams: Is the Extra $17/Month Worth It, What Changes at 500 MB and 240 API Calls, and How Many Credits You Really Need (Full Plan Table)

On Make's US price list, billed annually at 10,000 credits, Pro costs **$21 a month** and Teams costs **$38**. The $17 gap buys you the same 10,000 credits. What it adds is governance: more than one team, role-based permissions inside a team, a 500 MB file ceiling instead of 250 MB, 240 Make API calls a minute instead of 120, and Priority instead of High execution priority.

If one or two people build every scenario in your account, Pro covers it and the $17 is wasted. If several people touch production workflows and at least one of them should not be able to edit the connection that moves money, the upgrade is the cheapest control you'll buy this quarter.

Below are the parts the two plans share (more than most Pro vs Teams write-ups admit), the four differences that actually exist, the credit arithmetic that usually explains a bill problem better than a plan upgrade does, and the checks worth running before you pay.

> **Quick pick:** one or two builders, no permission drama: **Pro at $21/month** (US list, annual billing, 10,000 credits) is the right buy. Several builders sharing production scenarios: **Teams at $38** is worth it for the roles alone.
> 👉 [Start on Pro with annual billing](https://www.make.com/en/register?pc=mation)

## All five Make plans, US list, annual billing at 10,000 credits

| Plan | Make's own description | Price at 10,000 credits (annual / monthly) | What you gain over the plan below | Start |
| --- | --- | --- | --- | --- |
| **Free** | Experience the visual interface, build a first scenario | $0 / $0 | 1,000 credits a month, 2 active scenarios, 15-minute minimum interval | [Create a free account](https://www.make.com/en/register?pc=mation) |
| **Core** | Fundamental AI and automation needs | $12 / $16 | Unlimited active scenarios, 1-minute scheduling, Make API access, 100 MB files | [Start on Core](https://www.make.com/en/register?pc=mation) |
| **Pro** | Advanced AI features and high-performance execution | **$21 / $28** | Custom variables, full-text log search, High execution priority, 250 MB files, 120 API calls/min, yearly credit pool | [Start on Pro](https://www.make.com/en/register?pc=mation) |
| **Teams** | Teams streamlining automation together | **$38 / $51** | Everything in Pro, plus teams and team roles, 500 MB files, 240 API calls/min, Priority execution | [Start on Teams](https://www.make.com/en/register?pc=mation) |
| **Enterprise** | Scalable, secure, org-wide automation | Custom quote | SSO, audit logs, overage protection, per-team credit caps, admin read-only mode, enterprise apps (Workday, Coupa, ServiceNow, Greenhouse, Infor M3) | [See Enterprise terms on the pricing page](https://www.make.com/en/pricing?pc=mation) |

Prices above are the US list; Make serves a different price book depending on where the visitor is. The rest of this article sticks to the US list and flags the differences where they matter.

A second table for the parameters people usually compare one at a time:

|  | Free | Core | Pro | Teams |
| --- | --- | --- | --- | --- |
| Monthly price at 10,000 credits | $0 | $16 | $28 | $51 |
| Active scenarios | 2 | Unlimited | Unlimited | Unlimited |
| Shortest schedule | 15 min | 1 min | 1 min | 1 min |
| Longest single run | 5 min | 40 min | 40 min | 40 min |
| Largest file | 5 MB | 100 MB | 250 MB | 500 MB |
| Execution log retention | 7 days | 30 days | 30 days | 30 days |
| Yearly credit pool | — | No, resets monthly | Yes | Yes |
| Team roles | No | No | No | Yes |
| Execution priority (Make's wording) | Normal | Normal | High | Priority |
| Auto-purchase extra credits | No | Yes | Yes | Yes |
| Users included | Unlimited | Unlimited | Unlimited | Unlimited |

## What Pro and Teams share, so you can stop counting it as an upgrade reason

Start with the item that gets miscounted most often: **Teams does not include more users.** Every Make plan, including Free, includes unlimited users. Make doesn't sell seats. What Teams sells is the ability to decide what those users may do inside a team. If your reason for looking at Teams is "we're adding a fourth person," that's not a reason.

The other shared items:

- **Yearly credit pool.** Subscribe to Pro or Teams annually and your credits form one 12-month pool, so a heavy January doesn't strand you in February. Core on annual billing still resets monthly. Plenty of comparisons file the annual pool under Teams; Make's own comparison row, "Credits usage flexibility with yearly billing," is checked for both, and the Help Center states that only Pro and Teams get an annual package.
- **Custom variables.** Printed on the Pro card and checked for Teams. The Help Center says custom variables are available on Pro, Teams, and Enterprise.
- **Full-text execution log search.** Same card line on Pro, same check for Teams. You can search the contents of runs on either plan.
- **Data transfer.** Both scale at 5 GB per 10,000 monthly credits.
- **Log retention.** 30 days on both.

If your Pro vs Teams decision were based on any of the above, you'd be paying $17 a month for something you already have.

## The four differences that are real

| Feature | Pro | Teams | Where it comes from |
| --- | --- | --- | --- |
| Teams and team roles | Not included | Included | Teams card ("Everything in Pro, plus"); Help Center: below Teams you can only have one team and cannot manage roles in it |
| Maximum file size | 250 MB | 500 MB | Plan comparison table |
| Make API rate limit | 120 calls/min | 240 calls/min | Comparison table, "rate call limit/minute" |
| Execution priority | High | Priority | Comparison table wording; no speed figure is published |

On priority, the table prints two words and nothing else. There is no published multiple, no queue-time number. Treat "Priority" as a queue position, not a measurable speed guarantee, and don't upgrade for it unless you're already hitting peak-hour delays you can document.

**The role list, in plain terms** (from Make's Help Center):

- **Team Admin**: full control of team resources and settings, including members, audit logs, custom functions, and deleting the team.
- **Team Member**: full control of team resources and custom functions, can run and activate scenarios, but cannot manage members, team settings, audit logs, or delete the team.
- **Team Operator**: read-only on resources, but can activate, deactivate, and schedule scenarios.
- **Team Monitoring**: read-only on selected team information, scenarios, execution logs, templates, and usage. Cannot edit or operate.
- **Team Guest**: only handles credential requests addressed to that user. No general access.
- **Team Restricted Member**: a deprecated legacy role. The Help Center advises against assigning it to new people.

One detail that changes how you'd actually use this: permissions are all-or-nothing per resource type. A "Manage scenarios" permission applies to every scenario in that team, not a chosen subset. Make's own guidance is to use a separate team when you need to limit access to specific resources. That's the real reason the "more than one team" feature matters: separating finance workflows from marketing workflows takes two teams, and below the Teams plan you only get one.

**The templates caveat.** The Teams card lists "create and share scenario templates" under "Everything in Pro, plus." Make's Help Center, read at the same time, says templates are available on all Make plans and that anyone can create and share them. Two official sources disagree. I'm not going to pick a winner for you, and you shouldn't buy Teams on the strength of that line alone.

## Credits decide your bill more often than the plan does

Here's the arithmetic that reframes most upgrade questions. At $38 a month on the US annual list, you can buy 10,000 credits on Teams, 20,000 on Pro, or 40,000 on Core. Moving up a plan is an expensive way to buy capacity; moving up the credit slider inside your current plan is the cheap way.

Then check what you're actually spending credits on. Make charges 1 credit every time a trigger checks for new data, including checks that find nothing:

- A scenario scheduled every **15 minutes** burns 96 credits a day just checking, roughly **2,880 a month**, before it does any work.
- A scenario scheduled every **minute** burns **43,200 credits a month** doing nothing.

Billing is also per item, not per module. A trigger that returns 10 rows into a scenario with two actions costs 1 + 20 = 21 credits, not 3. Switch polling triggers to webhooks wherever the app offers one; that single change has rescued more Make bills than any plan upgrade.

Two worked examples at the 10,000-credit tier:

- **Small business, 5 scenarios, 750 runs a month, 2 actions each.** Instant triggers: 750 × (1 + 2) = **2,250 credits**, comfortably inside Core at $12. If all five scenarios poll every 15 minutes instead: 14,400 checks + 1,500 actions = **15,900 credits**, which no longer fits Core's 10,000.
- **Team of three, 5 scenarios, 5,000 runs a month, 3 actions each.** Instant triggers: 5,000 × (1 + 4) = **20,000 credits**. All polling: about **29,400 credits**.

The second example is where most "we need a bigger plan" conversations actually start. 20,000 credits on Pro costs $38 a month, the same as 10,000 on Teams. If your scenarios are sound and your volume is real, buying credits beats buying governance every time.

👉 [Price your credit tier on the Pro plan](https://www.make.com/en/register?pc=mation)

Heavy AI use changes the picture. Make's AI Provider converts tokens into credits, so a large-model call can cost several credits per operation, and Make's own example in its documentation has a single assistant reply consuming 140 to 160 credits. Bringing your own OpenAI, Anthropic, or Gemini key charges 1 credit per operation and leaves the token bill with the provider, which is usually cheaper at volume. Note that Make's pricing comparison lists "your own LLM key" for Pro and above while the Help Center describes it as available on paid plans generally, so test it in the account before you plan around it on Core.

If you do run short, extra credits cost your plan's per-credit price plus 25%, bought in blocks of 1,000. Auto-purchase adds 10,000 at a time on Core, Pro, and Teams, capped at your plan's own monthly credit count. Below Enterprise, running out means scenarios stop: incoming webhooks queue up, scheduled scenarios resume from the last successful run once credits are added, and nothing runs in the meantime.

## When Teams earns the $17

Forget the feature list for a minute and run this inventory:

1. List everyone who edited a scenario in your Make organization in the last 30 days.
2. Mark the scenarios that touch money, customer messages, or your CRM records.
3. For each of those, write down who should be able to edit it and who should only be able to look. If every line says "everyone," stay on Pro and spend the difference on credits.
4. Check that connections are owned by a shared operations identity rather than one person's mailbox. Roles won't save you if the credentials belong to an individual who might leave.

If step 3 produces even one "this person should not be able to edit that," the $17 has a job.

The break-even math, and it is arithmetic rather than a measured result: at 40,000 credits the US annual Teams premium is roughly $720 a year. One wrong-edit incident that takes an ops lead and a finance analyst half a day to unwind is about 8 person-hours, or roughly $480 at a loaded $60 an hour, before any customer or vendor damage. Two prevented incidents cover the year. At the 10,000-credit tier the premium is about $204 a year, less than a single incident. Swap in your own hourly rate. Nobody has published a measured test of how well Make's role permissions actually prevent these incidents, so treat this as a threshold for deciding, not a guarantee of savings.

The teams themselves fit a few shapes:

- **Two founders plus a VA who only watches runs:** Pro at 20,000 credits. The VA needs visibility, not a restricted role, and a handoff document covers the rest.
- **Thirty-person company where an ops lead, a finance analyst, and a marketer all build:** Teams, because the marketer must not be able to edit the finance connections.
- **Solo operator with heavy volume:** a higher credit tier on Core or Pro. Teams would add roughly $180 a month for roles nobody uses.

👉 [Compare Pro and Teams side by side on Make's pricing page](https://www.make.com/en/pricing?pc=mation)

## Price depends on where you're standing

Make picks a price book from your location, and every list is denominated in dollars, which makes the differences easy to miss:

| List | Core (10K, annual/monthly) | Pro | Teams | Pro to Teams gap |
| --- | --- | --- | --- | --- |
| United States | $12 / $16 | $21 / $28 | $38 / $51 | +$17 |
| Western Europe, Canada, Nordics, Israel | $11 / — | $20 / — | $36 / — | +$16 |
| Most other countries | $9 / $10.59 | $16 / $18.82 | $29 / $34.12 | +$13 |

The US list also carries the larger annual discount, which is why the pricing page shows "Save 25%" to US visitors and "Save 15% or more" elsewhere. Both labels are correct for their own list. Several 2026 reviews quote Pro at $16 or $20 because the author's browser resolved to a non-US book; those numbers are right for Berlin and wrong for Ohio.

Teams runs about 1.8 to 1.9 times the Pro price at every tier, so the premium grows with volume even though the governance features don't. That's the argument for deciding on governance now and credits separately, rather than bundling both into one upgrade.

## Two checks before you pay

**Confirm your price list and billing cycle.** Open the pricing page from the country you'll be billed in, and compare annual against monthly for the plan you've chosen. On the US list, monthly Teams is $51 against $38 annual, which is a bigger jump than the Pro to Teams gap itself.

**Confirm your credit count before adding a plan.** Pull your last 30 days of execution logs and count credits actually consumed, not runs. If you're within about 20% of your limit, price the next credit tier on your current plan first. Subscriptions are non-refundable once ordered, unused credits expire at the end of the cycle, and extra credits carry the 25% markup, so guessing high is expensive in both directions.

## The rule

One or two people building and no one who needs a restricted view: **Pro, $21 a month, US annual, 10,000 credits**, and put the $17 toward credits or a quarterly cleanup of your polling triggers. More than one team needed, or one person who must be kept out of the finance connection: **Teams, $38**, and spend ten minutes writing down who may edit what so the roles match reality.

👉 [Open a Make account and pick your plan](https://www.make.com/en/register?pc=mation)
