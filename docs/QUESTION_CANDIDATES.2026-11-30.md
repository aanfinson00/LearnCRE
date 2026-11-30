# Question candidates — 2026-11-30

Ten draft situational cases for review, aimed at the thinnest parts of the
shipped bank. Nothing here is registered in the app yet: each draft is written
in the `SituationalCase` shape (`src/types/situational.ts`) so an approved one
can be dropped into `src/quiz/situational/<id>.ts` and registered in
`index.ts` with little rework. Mark each `[x]` approve / `[r]` reject / leave
`[ ]` and add notes inline.

## Where the bank is thin

Counted from the 71 situational cases in `src/quiz/situational/` on this date.

| Category | Cases | | Asset class | Cases | | Difficulty | Cases | | Role tag | Cases |
|---|---|---|---|---|---|---|---|---|---|---|
| absorption | **1** | | hotel | **1** | | beginner | **4** | | development | **9** |
| sensitivity | **2** | | retail | **2** | | intermediate | 33 | | mortgageUw | 19 |
| comp-selection | **2** | | industrial | **3** | | advanced | 34 | | portfolioMgmt | 25 |
| lease-econ | **2** | | mixed | 8 | | | | | assetManagement | 31 |
| pricing | 7 | | office | 9 | | | | | acquisitions | 40 |
| diagnostic | 7 | | multifamily | 11 | | | | | | |
| risk | 7 | | (none) | 37 | | | | | | |
| investment-thesis | 9 | | | | | | | | | |
| document-literacy | 13 | | | | | | | | | |
| deal-process | 21 | | | | | | | | | |

The four smallest categories hold 7 of 71 cases between them, against 21 for
deal-process alone. Hotel, retail and industrial together have 6. Only 4 cases
are beginner level.

**Note on "approved":** the community-submission table
(`question_submissions.status`) could not be read — the `learncre` Supabase
project is paused — so these counts are the questions shipped in the repo, not
submission approvals.

## What this batch adds

| # | Category | Difficulty | Asset | Roles |
|---|---|---|---|---|
| 1 | absorption | beginner | industrial | acquisitions |
| 2 | absorption | intermediate | retail | development, mortgageUw |
| 3 | absorption | advanced | industrial | development, acquisitions |
| 4 | sensitivity | beginner | retail | acquisitions |
| 5 | sensitivity | intermediate | hotel | assetManagement, mortgageUw |
| 6 | sensitivity | advanced | industrial | development |
| 7 | comp-selection | intermediate | retail | acquisitions |
| 8 | comp-selection | advanced | hotel | acquisitions |
| 9 | lease-econ | beginner | industrial | assetManagement, acquisitions |
| 10 | lease-econ | intermediate | retail | assetManagement |

If all ten were approved: absorption 1 → 4, sensitivity 2 → 5, comp-selection
2 → 4, lease-econ 2 → 4, hotel 1 → 3, retail 2 → 6, industrial 3 → 7,
beginner 4 → 7, development 9 → 12.

---

## 1. "Record leasing year" — so why did vacancy go up?

- [ ] `id: gross-vs-net-absorption` · absorption · beginner · industrial · acquisitions

**Scenario.** A broker's market report for an industrial submarket leads with
"2.4 million SF of new leases signed — a record year for demand." You're
screening a deal there and want to know whether the submarket actually
tightened. The same report, further down, lists tenant move-outs and new
construction deliveries for the year.

| Data | |
|---|---|
| Inventory, start of year | 50.0M SF |
| Vacancy, start of year | 5.0% (2.5M SF) |
| New leases / move-ins | 2.4M SF |
| Move-outs | 1.9M SF |
| New deliveries (vacant on delivery) | 1.5M SF |

**Question.** What happened to the submarket's vacancy over the year?

- ✅ **Vacancy rose to about 6.8%. Net absorption was only 0.5M SF, and 1.5M SF of new supply delivered on top of it.**
  Net absorption = move-ins − move-outs = 2.4M − 1.9M = 0.5M SF. Vacant space ends at 2.5M + 1.5M − 0.5M = 3.5M SF on a 51.5M SF base = 6.8%. Supply outran demand three to one, whatever the headline says.
- ◻️ **Vacancy fell to roughly 0.2% — 2.4M SF of leasing nearly cleared the 2.5M SF that was vacant.**
  Treats gross leasing as if nobody left and nothing was built. Gross leasing counts space that changes hands; it says nothing about the net change in occupied space.
- ◻️ **Vacancy fell to about 4%, because 0.5M SF of net absorption came off the 2.5M SF vacant.**
  Gets net absorption right and then forgets the deliveries. New buildings add to both the vacant space and the inventory base.
- ◻️ **You can't tell without rent data — rents are what show whether a market tightened.**
  Rents are a useful cross-check, but vacancy is a matter of arithmetic here and every input is on the page.

**Takeaway.** Gross leasing measures activity; net absorption measures demand. A market only tightens when net absorption exceeds new deliveries.

- Net absorption = move-ins − move-outs.
- Change in vacant SF = deliveries − net absorption.
- When a report leads with gross leasing, go find the net number.

---

## 2. Will the shop space lease in time for the loan test?

- [ ] `id: retail-preleasing-loan-test` · absorption · intermediate · retail · development, mortgageUw

**Scenario.** You're developing a 120,000 SF grocery-anchored center. The
50,000 SF grocer is signed, and 20,000 SF of the 70,000 SF of shop space is
pre-leased. The center delivers in 6 months. Your construction loan has an
extension test 18 months from today: the center must be 85% leased. Comparable
centers have leased shop space at about 2,500 SF per month once open; leasing
before opening typically runs at about half that pace.

| Data | |
|---|---|
| Total GLA | 120,000 SF |
| Leased today | 70,000 SF (58%) |
| Delivery | Month 6 |
| Extension test | Month 18, 85% leased |
| Shop leasing pace | 2,500 SF/mo open · ~1,250 SF/mo pre-opening |

**Question.** How comfortable should you be with the 18-month test?

- ✅ **Not very. You need 32,000 SF more, and the test is hit somewhere between month 16 and month 19 depending on pre-opening leasing — a cushion of two months at best.**
  85% × 120,000 = 102,000 SF, less 70,000 leased = 32,000 SF to go. At half pace for 6 months you lease 7,500 SF, leaving 24,500 SF ÷ 2,500 = 9.8 months, so month 15.8. With no pre-opening leasing it is 6 + 12.8 = month 18.8, a miss. That is too thin to leave alone: push pre-leasing now, or negotiate the test date or threshold while you still have leverage. Also check whether "leased" means signed or open and paying rent.
- ◻️ **Comfortable — 32,000 SF at 2,500 SF/mo is about 13 months, well inside 18.**
  Applies the post-opening pace to the six months before the center exists. Shop tenants commit slowly to a building they can't walk.
- ◻️ **Very comfortable — the grocer is signed, and the anchor is what the lender cares about.**
  The anchor makes the shops leasable, but the covenant is a percentage of total GLA. The grocer is 42% of the center; it can't carry an 85% test.
- ◻️ **It will fail — only 58% is leased and there is no opening-day traffic to show tenants.**
  Too pessimistic. Even at half pace before opening the math reaches 85% by about month 16. The right read is "tight," not "fails."

**Takeaway.** A lease-up covenant has to be tested against the pace you'll actually get in each phase, not one blended rate. When the cushion is a month or two, the fix is in the loan documents or the pre-leasing budget, and the time to do it is before closing.

- Convert the covenant to SF first, then to months.
- Pre-opening leasing pace is a fraction of stabilized pace.
- Read the definition of "leased" — signed, in occupancy, or paying.

---

## 3. Six big boxes, two tenants a year

- [ ] `id: spec-industrial-segment-absorption` · absorption · advanced · industrial · development, acquisitions

**Scenario.** Your 600,000 SF spec distribution building delivers in 12 months.
The pro forma assumes a 6-month lease-up to a single tenant, supported by a
broker's line that "the submarket absorbs 2 million SF a year against 4 million
SF vacant." You pull the data apart by building size.

| Data | |
|---|---|
| Submarket vacant / annual net absorption | 4.0M SF / 2.0M SF |
| Vacant existing buildings over 500k SF | 2 (1.2M SF) |
| Spec buildings over 500k SF under construction | 3 (1.8M SF), all unleased |
| Leases over 500k SF signed, trailing 3 years | 6 (about 2 per year) |
| Your building | 600k SF, delivers month 12 |

**Question.** What lease-up should you underwrite?

- ✅ **Something like 18–24 months, not 6. In your size segment there will be six buildings chasing about two tenants a year.**
  The competitive set is the 500k+ segment: 2 vacant, 3 under construction, plus yours. At about two deals a year that is roughly three years of supply, and a building in the middle of that queue waits around a year and a half to two years. Underwrite the carry for that, and look at whether the building can be demised for two 300k SF users to reach a deeper tenant pool.
- ◻️ **6 months holds — the submarket absorbs 2.0M SF a year and your building is only 600k SF.**
  Uses whole-submarket absorption for a product that only a handful of tenants can use. Most of that 2.0M SF is smaller deals that will never tour a 600k SF box.
- ◻️ **About 24 months — 4.0M SF vacant ÷ 2.0M SF per year is two years of supply.**
  Lands near the right number by the wrong route. It ignores the 1.8M SF of unleased construction and mixes size segments; with a different pipeline this method would be badly off.
- ◻️ **Lease-up risk is minimal — new Class A product always leases ahead of older vacant buildings.**
  Four of the five competitors are also new Class A spec. Being newest is not an advantage when most of the queue is the same vintage.

**Takeaway.** Absorption has to be measured in the segment your building competes in. Count the buildings a real tenant would tour, count the tenants that size per year, and work out your place in line.

- Segment absorption by size before quoting months of supply.
- Unleased construction is tomorrow's vacancy — include it.
- For big-box spec, think in deals per year, not SF per year.

---

## 4. Which hurts more: 50 bps of cap rate or 5% of NOI?

- [ ] `id: cap-vs-noi-value-sensitivity` · sensitivity · beginner · retail · acquisitions

**Scenario.** You've valued a neighborhood retail center at a 6.5% cap rate on
$2.0M of NOI. Your VP asks which of two downside cases worries you more: the
cap rate ends up 50 bps wider than you assumed, or NOI comes in 5% below your
underwriting.

| Data | |
|---|---|
| Underwritten NOI | $2,000,000 |
| Underwritten cap rate | 6.5% |
| Underwritten value | $30.8M |
| Case A | Cap rate 7.0% |
| Case B | NOI $1,900,000 |

**Question.** Which case takes more off the value?

- ✅ **The cap rate. 50 bps wider costs about 7.1% of value; a 5% NOI miss costs 5%.**
  Case A: $2.0M ÷ 7.0% = $28.6M, down $2.2M (7.1%). Case B: $1.9M ÷ 6.5% = $29.2M, down $1.5M (5.0%). A shortcut for the cap move: the change in bps divided by the new cap rate, 50 ÷ 700 = 7.1%.
- ◻️ **The NOI miss — 5% is ten times bigger than 0.5%.**
  Compares percentage points of cap rate with percent of NOI. A 50 bps move on a 6.5% cap is a 7.7% change in the cap rate itself.
- ◻️ **They're about the same — both are small changes to one input.**
  Close, but $700k apart on this deal. The lower the starting cap rate, the wider the gap gets.
- ◻️ **Neither matters much if the lease terms are long.**
  Long leases protect NOI, not the cap rate a future buyer applies. Value still moves with the cap.

**Takeaway.** Value moves one-for-one with NOI, and by the cap rate change divided by the new cap rate. At low cap rates a small move in basis points is a large move in value.

- %Δ value from NOI = %Δ NOI.
- %Δ value from cap ≈ −Δ cap ÷ new cap.
- 50 bps matters far more at a 4.5% cap than at an 8% cap.

---

## 5. RevPAR is down 10%. How far does NOI fall?

- [ ] `id: hotel-operating-leverage` · sensitivity · intermediate · hotel · assetManagement, mortgageUw

**Scenario.** You asset-manage a 200-key hotel with $20.0M of revenue and
$6.0M of NOI. A new competitor opens and your budget now assumes revenue falls
10%, driven by occupancy. About 60% of your operating costs are fixed
(management, base staffing, property tax, insurance, utilities base load); the
rest move with revenue. Annual debt service is $3.8M.

| Data | |
|---|---|
| Revenue | $20.0M |
| Operating expenses | $14.0M (60% fixed / 40% variable) |
| NOI | $6.0M (30% margin) |
| Debt service | $3.8M (DSCR 1.58x) |
| Revenue shock | −10% |

**Question.** What does a 10% revenue decline do to NOI?

- ✅ **NOI falls about 24%, to roughly $4.6M, and DSCR drops to about 1.20x.**
  Fixed costs stay at $8.4M. Variable costs are 28% of revenue: 28% × $18.0M = $5.04M. NOI = $18.0M − $8.4M − $5.04M = $4.56M, down 24%. That is 2.4x operating leverage, and it takes DSCR from 1.58x to 1.20x. A decline driven by room rate rather than occupancy would be worse, since fewer costs fall with it.
- ◻️ **NOI falls 10%, to $5.4M — the margin stays at 30%.**
  Assumes every cost is variable. Hotels carry a large fixed cost base, which is exactly why margins compress in a downturn.
- ◻️ **NOI falls 33%, to $4.0M — the full $2.0M of lost revenue drops to the bottom line.**
  Assumes every cost is fixed. Occupancy-driven declines do shed housekeeping, supplies, franchise fees and other per-room costs.
- ◻️ **NOI falls about 14% — management will cut costs to protect the margin.**
  Cost cuts are a response, not a baseline, and the easy ones are already inside the variable 40%. Underwrite the mechanical result first.

**Takeaway.** Hotel NOI moves by a multiple of revenue because so much of the cost base is fixed. Know that multiple for your asset before you size debt or set a covenant cushion.

- Operating leverage ≈ (revenue − variable costs) ÷ NOI.
- Rate-driven declines flow through harder than occupancy-driven ones.
- Translate every revenue case into DSCR, not just NOI.

---

## 6. Cost, rent or cap rate: which miss costs the most profit?

- [ ] `id: dev-profit-sensitivity-ranking` · sensitivity · advanced · industrial · development

**Scenario.** Your industrial development budget is $100M all-in, with
stabilized NOI of $7.0M and a 5.5% exit cap. Investment committee asks you to
rank three downside cases by how much development profit each destroys: a 10%
cost overrun, rents 10% below pro forma, or an exit cap 50 bps wider. The
leases are NNN, so a 10% rent miss is roughly a 10% NOI miss.

| Data | |
|---|---|
| Total cost | $100M |
| Stabilized NOI / yield on cost | $7.0M / 7.0% |
| Exit cap / value | 5.5% / $127.3M |
| Base profit | $27.3M |
| Cases | Cost +10% · Rent −10% · Exit cap +50 bps |

**Question.** Which case does the most damage, and why?

- ✅ **The rent miss. It costs about $12.7M of profit, against $10.6M for the cap move and $10.0M for the overrun.**
  Rent −10%: $6.3M ÷ 5.5% = $114.5M, profit $14.5M. Cap +50 bps: $7.0M ÷ 6.0% = $116.7M, profit $16.7M. Cost +10%: profit $17.3M. A dollar of cost is a dollar of profit, but a dollar of NOI is worth about $18 at a 5.5% cap. All three together: $6.3M ÷ 6.0% = $105M against $110M of cost, a $5M loss.
- ◻️ **The cost overrun — $10M is the only hard-dollar loss; the others are paper.**
  The other two are larger and just as real at sale or refinance. Cost overruns are the most visible risk, not the largest.
- ◻️ **The exit cap — valuation is always most sensitive to cap rate.**
  Often true for a stabilized acquisition, but here the rent miss is larger. Which input dominates depends on the size of the shocks and the starting spread.
- ◻️ **They're equal — each is a 10%-type shock to a $100M deal.**
  The shocks hit different bases. Cost applies to $100M; rent and cap apply to $127M of value.

**Takeaway.** In development, revenue assumptions are leveraged by the exit multiple while costs are not. A team that spends all its diligence on the GMP and none on the rent comps is guarding the smaller risk.

- $1 of NOI ≈ $1 ÷ exit cap of value.
- Rank downside cases in profit dollars, not percent shocks.
- Always run the combined case — the risks are correlated.

---

## 7. Five retail comps, one grocery-anchored subject

- [ ] `id: retail-anchor-comp-selection` · comp-selection · intermediate · retail · acquisitions

**Scenario.** You're pricing a 95,000 SF grocery-anchored center. The grocer is
the #1 chain in the market, has 12 years of term left and reports sales of
$650/SF. The broker's package lists five "retail comps" and suggests averaging
them.

| Data | |
|---|---|
| Comp A | Grocery-anchored, same trade area, 14 yrs anchor term — 6.25% |
| Comp B | Grocery-anchored, 8 mi away, anchor has 3 yrs left and $350/SF sales — 7.25% |
| Comp C | Unanchored strip center, same corridor — 7.75% |
| Comp D | Shadow-anchored (grocer owns its own box, not in the sale) — 7.00% |
| Comp E | Single-tenant grocer, 20-yr NNN sale-leaseback — 5.50% |

**Question.** How do you use this comp set?

- ✅ **Anchor on Comp A, treat B and D as ceilings the subject should price inside, and drop C and E. That points to roughly 6.25–6.50%.**
  A is the only like-for-like trade. B has the right format but a weak anchor on short term, so its 7.25% carries anchor risk the subject doesn't have. D's buyer doesn't control or collect rent from the grocer, so it trades wider. C has no anchor at all, and E is a bond-like net lease priced on credit and term, a different buyer pool.
- ◻️ **Average all five — about 6.75% — since the highs and lows offset.**
  The average is an accident of which comps were included. Swap one in or out and it moves 25 bps, with no link to the subject's risk.
- ◻️ **Use Comp E at 5.50% — it's the same grocer credit, and credit is what drives the cap rate.**
  A 20-year single-tenant lease is priced like a bond. A multi-tenant center has shop rollover, leasing costs and management on top of the anchor.
- ◻️ **Average A and B at about 6.75% — only grocery-anchored comps count.**
  The right two comps to read closely, but averaging ignores that the subject's anchor looks like A's and nothing like B's.

**Takeaway.** For anchored retail, the comp is the anchor as much as the building: who it is, how long it's committed, and how well it trades. Format alone doesn't make a comp.

- Match anchor term and sales before matching size or age.
- Shadow-anchored centers trade wider than anchored ones.
- Never mix single-tenant net lease caps into a multi-tenant set.

---

## 8. Pricing a hotel when every comp has a different PIP

- [ ] `id: hotel-pip-adjusted-comps` · comp-selection · advanced · hotel · acquisitions

**Scenario.** You're bidding on a 150-key select-service hotel. The franchise
will require a property improvement plan (PIP) of about $25,000 per key at
change of ownership. The broker offers four comps.

| Data | |
|---|---|
| Subject | 150 keys, select-service, $25k/key PIP owed by buyer |
| Comp 1 | Select-service, PIP completed by seller — $180k/key |
| Comp 2 | Full-service, 400 keys, 30,000 SF meeting space — $310k/key |
| Comp 3 | Select-service, same brand family, ~$30k/key PIP owed by buyer — $150k/key |
| Comp 4 | Extended-stay, sold at a 4.0% cap on trough-year NOI |

**Question.** What do the comps say the subject is worth?

- ✅ **About $155k per key, or roughly $23M. Comps 1 and 3 both show an all-in basis near $180k/key once PIP is included; take the subject's $25k PIP off that.**
  Comp 1 is $180k with nothing left to spend. Comp 3 is $150k + $30k = $180k all-in. Two independent trades agreeing on all-in basis is a strong read. $180k − $25k = $155k × 150 keys = $23.25M. Comp 2 is a different business (food and beverage, group demand, different margins and buyers), and a cap rate on trough NOI describes the year, not the value.
- ◻️ **About $165k per key — the midpoint of Comps 1 and 3.**
  Averages two prices that already agree once you adjust them. It also leaves the subject's own PIP out, so the buyer pays for the renovation twice.
- ◻️ **About $213k per key — the average of the three per-key comps.**
  Lets a 400-key full-service hotel pull up the price of a select-service asset. Per-key prices aren't comparable across service levels.
- ◻️ **Apply Comp 4's 4.0% cap to the subject's NOI — cap rates are cleaner than per-key prices.**
  A cap rate on depressed NOI is meaningless as a pricing multiple. The buyer of Comp 4 was pricing a recovery, not paying 25x earnings.

**Takeaway.** Hotel comps have to be put on an all-in basis — price plus the capital the buyer still owes — before they can be compared. Then subtract the subject's own capital need.

- All-in basis per key = price + PIP + deferred capital.
- Don't mix select-service and full-service per-key prices.
- Check what year's NOI a quoted hotel cap rate is based on.

---

## 9. Higher rent with free months, or lower rent without?

- [ ] `id: net-effective-rent-two-offers` · lease-econ · beginner · industrial · assetManagement, acquisitions

**Scenario.** Two tenants want the same 100,000 SF warehouse on 5-year NNN
leases with flat rent and identical TI. Tenant A offers $9.00/SF with 6 months
free. Tenant B offers $8.40/SF with 1 month free. Your leasing broker favors A:
"It's the higher rent."

| Data | |
|---|---|
| Space / term | 100,000 SF / 60 months |
| Tenant A | $9.00/SF face, 6 months free |
| Tenant B | $8.40/SF face, 1 month free |
| TI and commissions | Same for both |

**Question.** Which offer has the higher net effective rent?

- ✅ **Tenant B: about $8.26/SF against $8.10/SF for A.**
  A pays for 54 of 60 months: $9.00 × 54/60 = $8.10. B pays for 59 of 60: $8.40 × 59/60 = $8.26. B collects about $16,000 a year more, and collects it sooner. A's higher face rent is still worth knowing about if you plan to sell after the free rent burns off, because buyers capitalize face rent.
- ◻️ **Tenant A — $9.00 is 7% above $8.40, and free rent is a one-time cost.**
  One-time, but large: six months is 10% of the lease term. Spread over the term it more than wipes out the 7% premium.
- ◻️ **They're equivalent — free rent and face rent always trade off evenly.**
  They trade off, but not evenly here. Run the months: 54 paid months at $9.00 is less than 59 paid months at $8.40.
- ◻️ **Tenant A — free rent doesn't affect NOI once the lease is stabilized.**
  True of year-two NOI, and it's why some owners choose A before a sale. It isn't the question asked: over the lease, A pays less.

**Takeaway.** Face rent is the headline; net effective rent is what you collect. Convert every offer to effective rent before comparing, then decide separately whether face rent matters for your exit.

- Simple NER = face rent × paid months ÷ total months (less TI and commissions per year).
- Each free month on a 5-year lease is about 1.7% of rent.
- High face rent with heavy concessions can flatter value at sale — know which you're solving for.

---

## 10. Renew at $31 or hold out for $35?

- [ ] `id: retail-renew-vs-replace` · lease-econ · intermediate · retail · assetManagement

**Scenario.** A 4,000 SF shop tenant's lease is expiring. They'll renew for 5
years at $31/SF with a $5/SF refresh allowance. Your leasing agent thinks a new
tenant would pay $35/SF but expects 9 months of downtime, 3 months of free
rent, a $40/SF buildout and a full commission. You compare the two over the
5 years from expiration.

| Data | |
|---|---|
| Renewal | $31/SF, $5/SF TI, 2% commission, no downtime |
| New tenant | $35/SF, $40/SF TI, 6% commission |
| New tenant timing | 9 months down + 3 months free |
| NNN charges unrecovered while vacant | about $10/SF per year |
| Space | 4,000 SF |

**Question.** Which path is worth more over the 5 years?

- ✅ **Renew. The renewal nets about $147/SF over five years against about $82/SF for the new tenant — roughly $260,000 on this space.**
  Renewal: $31 × 5 = $155, less $5 TI and $3.10 commission = $146.90. New tenant: 12 months without rent leaves 4 years × $35 = $140, less $40 TI, $10.50 commission and $7.50 of unrecovered NNN = $82. Even crediting the new lease's extra year beyond the window ($35) leaves it about $30/SF short.
- ◻️ **Replace — $35 is 13% more rent and resets the space to market.**
  Compares face rents and ignores what it costs to get there. $4/SF a year is $16–20/SF over the term; the downtime and buildout cost more than $80/SF.
- ◻️ **Tell the tenant it's $35 or they're out — market is market.**
  Could work, but you're betting $65/SF of downside for $20/SF of upside. Push toward market with the math in hand; don't push past the tenant's walk-away point.
- ◻️ **Replace — a new tenant on a fresh lease is worth more to a buyer than a renewal.**
  Both are 5-year leases. The renewal gives a buyer the same term with an operating history, and leaves $160,000 of capital unspent.

**Takeaway.** A renewal is usually worth more than a higher face rent from a new tenant, because downtime, buildout and commissions are paid up front and the rent premium trickles in. Work out the break-even rent before negotiating.

- Compare renewal and replacement on net dollars over the same window.
- Downtime costs lost rent plus unrecovered NNN charges.
- Knowing the tenant's replacement cost tells you how hard you can push.
