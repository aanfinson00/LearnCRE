# Question candidates — 2026-12-01

Ten candidate situational questions for review. **None of these are in the app yet** — nothing here is registered in `src/quiz/situational/index.ts`. Mark each one and the accepted ones can be converted to `SituationalCase` files as-is (every field the type needs is below).

Status legend: `[ ]` awaiting review · `[x]` approved · `[r]` rejected · `[e]` approved with edits (note them inline)

## How the gaps were picked

"Approved" was measured as **what is shipped in the situational bank on `main`** (72 cases). The cloud `question_submissions` table, which holds the pending / approved / integrated statuses, could not be read: the `learncre` Supabase project is paused, and this run did not un-pause it.

| Category | Shipped cases | Candidates here |
|---|---|---|
| absorption | 1 | 3 |
| comp-selection | 2 | 2 |
| lease-econ | 2 | 3 |
| sensitivity | 2 | 2 |
| diagnostic / pricing / risk | 7 each | — |
| investment-thesis | 9 | — |
| document-literacy | 13 | — |
| deal-process | 21 | — |

Secondary gaps the candidates also lean into:

- **Difficulty** — only 4 of 72 shipped cases are beginner (33 intermediate, 34 advanced). Three candidates are beginner.
- **Asset class** — hotel 1, retail 2, industrial 3 (vs. office 9, multifamily 11). Candidates add hotel 1, retail 2, industrial 2.
- **Role** — development is tagged on 9 cases (vs. acquisitions 40). Three candidates carry the development tag.

Quiz templates, walkthroughs, Excel templates and longform prompts were not counted in this pass.

---

## Absorption

### [ ] 1. How long does this office lease-up actually take?

`id: office-leaseup-months` · absorption · **beginner** · office · development / acquisitions

**Scenario.** A newly delivered 200,000 SF suburban office building opens 25% pre-leased. The leasing team has been signing about 10,000 SF a month and expects that pace to hold. Your model treats the building as stabilized at 90% leased, and the construction loan's extension test is tied to hitting that number.

| | |
|---|---|
| Building size | 200,000 SF |
| Pre-leased at delivery | 25% (50,000 SF) |
| Leasing pace | 10,000 SF / month |
| Stabilized occupancy | 90% |

**Q: Roughly how many months from delivery to stabilization?**

- ✅ **About 13 months — you only need to lease the gap between 50,000 SF and the 180,000 SF stabilization target.**
  - Stabilized = 200,000 × 90% = 180,000 SF. Already leased: 50,000 SF. Gap: 130,000 SF ÷ 10,000 SF/mo = 13 months. Both adjustments matter: pre-leasing shortens the runway and the stabilization target is below 100%.
- ◻️ **About 18 months — 180,000 SF at 10,000 SF a month.**
  - Gets the 90% target right but ignores the 50,000 SF already signed. Overstating lease-up by five months adds carry and interest reserve the deal doesn't need, which can make a good project look like it misses.
- ◻️ **About 20 months — 200,000 SF at 10,000 SF a month.**
  - Ignores both the pre-leasing and the stabilization definition. Buildings are not underwritten to 100%; a structural vacancy allowance is standard.
- ◻️ **About 15 months — the remaining 150,000 SF at 10,000 SF a month.**
  - Credits the pre-leasing but leases the building to 100%. The last 10% is the slowest space to fill and is not part of the stabilization test.

**Takeaway.** Lease-up time = (stabilized SF − already-leased SF) ÷ pace. Get both ends of the gap right before you argue about the pace.

- Stabilization is a defined occupancy, usually 90–95%, never 100%.
- Pre-leasing comes off the top before you divide by pace.
- Then stress the pace: a 20% slower pace here turns 13 months into about 16.

---

### [ ] 2. Record leasing volume — so why is vacancy rising?

`id: gross-vs-net-absorption` · absorption · intermediate · industrial · acquisitions / portfolioMgmt

**Scenario.** A broker's market report leads with "4.0 million SF of leasing activity — a record year" for a 50 million SF industrial submarket. Buried further down: tenants vacated or downsized out of 3.1 million SF over the same year, and 2.5 million SF of new buildings delivered. Vacancy started the year at 6.0%. You're underwriting rent growth for an acquisition here.

| | |
|---|---|
| Starting inventory | 50.0M SF |
| Starting vacancy | 6.0% (3.0M SF) |
| Gross leasing activity | 4.0M SF |
| Space vacated / given back | 3.1M SF |
| New deliveries | 2.5M SF |

**Q: Where does vacancy end the year?**

- ✅ **About 8.8% — net absorption was only 0.9M SF against 2.5M SF of new supply, so vacant space grew.**
  - Net absorption = 4.0M − 3.1M = 0.9M SF. Vacant SF = 3.0M + 2.5M delivered − 0.9M absorbed = 4.6M. New inventory = 52.5M. 4.6 ÷ 52.5 ≈ 8.8%. Supply outran net demand by 1.6M SF, which is a softening market regardless of the headline.
- ◻️ **About 3% — 4.0M SF of leasing more than absorbs the 2.5M SF delivered.**
  - Uses gross leasing as if it were net. Gross activity counts every signed lease, including tenants who simply moved from one building to another. Only the change in occupied space reduces vacancy.
- ◻️ **It holds near 6% — new buildings don't count against vacancy until they've had time to lease.**
  - Some data providers exclude under-construction space, but delivered space is in inventory the day it delivers. Excluding it hides exactly the competition your asset will face.
- ◻️ **About 10.5% — all 2.5M SF of new supply lands on top of the existing 3.0M SF vacant.**
  - Right denominator, but it ignores the 0.9M SF of positive net absorption. Demand was positive; it just wasn't large enough.

**Takeaway.** Gross leasing measures activity; net absorption measures demand. Vacancy moves on net absorption versus deliveries, and nothing else.

- Net absorption = change in occupied SF, not leases signed.
- Vacancy rises whenever deliveries exceed net absorption.
- When a report leads with gross leasing, go find the net number.

---

### [ ] 3. Is 25 leases a month a fair share or a stretch?

`id: leaseup-fair-share-capture` · absorption · advanced · multifamily · development / acquisitions

**Scenario.** A developer's pro forma for a 300-unit apartment project assumes 25 net leases per month through lease-up. The submarket has absorbed about 1,200 units a year, and that pace is expected to continue. Five projects totalling 1,500 units, including this one, will be leasing up over the same window. Nothing about the product or location obviously sets it apart from the other four.

| | |
|---|---|
| Subject | 300 units |
| Competing lease-up supply (incl. subject) | 1,500 units |
| Submarket net absorption | 1,200 units / year |
| Pro forma pace | 25 units / month |
| Stabilized occupancy | 93% (279 units) |

**Q: How do you test the 25-per-month assumption?**

- ✅ **Fair share is about 20 a month — the pro forma needs 25% of demand from 20% of the supply, so underwrite closer to 20 and about 14 months to stabilize.**
  - The subject is 300 ÷ 1,500 = 20% of the competing supply. 20% × 1,200 = 240 units a year, or 20 a month. The pro forma's 25 a month (300 a year) is 25% of submarket demand, a 1.25× penetration with no stated reason for it. At 20 a month, 279 units takes about 14 months rather than 11, which is three more months of carry and interest reserve.
- ◻️ **25 a month is conservative — 1,200 units a year is 100 a month across the submarket, so the project only needs a quarter of it.**
  - That is the stretch, stated as if it were comfort. A quarter of demand is more than the project's one-fifth share of the new supply, and the existing stock also competes for those same renters.
- ◻️ **Use 60 a month — 1,200 a year across five projects is 240 each, plus the pro forma's own 25.**
  - Double counts. The fair-share figure of 240 a year already is the project's leasing; it is not additive to the pro forma pace.
- ◻️ **Capture math doesn't apply — a new building sets its own pace through concessions.**
  - Concessions can buy pace, but at the cost of effective rent, and every competing lease-up has the same tool. If the plan is to buy share, the pro forma rents need to show the concession.

**Takeaway.** A lease-up pace is a market-share claim. Divide it by submarket absorption and compare it with the project's share of competing supply before accepting it.

- Fair share = subject units ÷ competing units × submarket absorption.
- Penetration above about 1.0× needs a specific reason: location, product, or price.
- Each month of slower lease-up costs carry, interest reserve, and IRR.

---

## Comp selection

### [ ] 4. Which sale comp carries the cap rate?

`id: retail-sale-comp-weighting` · comp-selection · **beginner** · retail · acquisitions / mortgageUw

**Scenario.** You're setting a cap rate for a 95,000 SF grocery-anchored neighborhood center. It is 96% occupied, and the grocer has 12 years of lease term left. The broker's package includes four sales and averages them to a 6.6% cap. You have to decide which one deserves the most weight.

| Comp | Description | Sold | Cap |
|---|---|---|---|
| A | Grocery-anchored, 110,000 SF, 3 miles away, 94% occupied, 10 years of anchor term | 5 months ago | 6.4% |
| B | Unanchored strip center on the adjacent parcel, 18,000 SF | 1 month ago | 7.5% |
| C | 400,000 SF power center across town | 3 months ago | 7.1% |
| D | Grocery-anchored center in the same submarket | 4 years ago | 5.5% |

**Q: Which comp gets the most weight?**

- ✅ **Comp A — same anchor type, similar size and occupancy, similar anchor term, and recent enough to reflect today's pricing.**
  - A matches on the things that drive retail cap rates: anchor type, remaining anchor term, occupancy, and scale. Five months old and three miles away are small adjustments next to those. Start at 6.4% and adjust slightly for the subject's longer anchor term.
- ◻️ **Comp B — it is the closest and the most recent.**
  - Proximity and recency don't fix a different product. An unanchored strip has no grocer driving traffic and a different, smaller buyer pool. Its 7.5% says little about what an anchored center trades for.
- ◻️ **Comp D — same submarket and same product type.**
  - The right product at the wrong time. A four-year-old cap rate reflects a different interest-rate and capital-markets environment. It is useful for context, not for pricing.
- ◻️ **Average all four — more data points give a more reliable number.**
  - Averaging mixes three different products and two different markets in time. The 6.6% average lands near a sensible number here by accident; with a different set of bad comps it wouldn't.

**Takeaway.** Weight comps by how well they match the income stream being priced. Same product, same tenancy profile, and a recent date come before nearest and newest.

- Match product type and anchor profile first, then date, then distance.
- Comps older than 12–18 months are context, not evidence.
- Never average comps you wouldn't use individually.

---

### [ ] 5. Three rent comps — which one is actually the highest?

`id: rent-comp-net-effective` · comp-selection · intermediate · industrial · acquisitions / assetManagement

**Scenario.** You're setting market rent for a vacant 150,000 SF warehouse. Three recent leases in comparable buildings are quoted at $9.50, $10.25 and $11.00 per SF. All are five-year terms. The leasing broker says "the market is clearly $11." The lease abstracts tell a more complicated story.

| Comp | Face rent | Structure | Free rent | TI |
|---|---|---|---|---|
| 1 | $9.50 | NNN | None | $5.00/SF |
| 2 | $10.25 | NNN | 5 months | $10.00/SF |
| 3 | $11.00 | Modified gross — landlord pays $2.25/SF of expenses | 2 months | $5.00/SF |

**Q: Ranked by what the landlord actually nets, which comp is strongest?**

- ✅ **Comp 1, at about $8.50 net effective. Comps 2 and 3 both net to roughly $7.40.**
  - Straight-line over five years, on an NNN basis. Comp 1: $9.50 − $1.00 TI = $8.50. Comp 2: free rent is $10.25 × 5/12 = $4.27, or $0.85 a year; TI is $2.00 a year; $10.25 − $0.85 − $2.00 = $7.40. Comp 3: $11.00 − $2.25 expenses = $8.75 NNN-equivalent; free rent $1.83, or $0.37 a year; TI $1.00 a year; about $7.38. The lowest face rent is the best deal for the landlord.
- ◻️ **Comp 3 — $11.00 is the highest rent in the set.**
  - It is the highest face rent on a different lease structure. Once the landlord's $2.25 of expenses comes out, it starts below Comp 2 before any concessions.
- ◻️ **Comp 2 — it is the highest rent among the true NNN leases.**
  - Right to compare like structures, but five months free and $10 of TI cost $2.85 a year. Concessions that large are the reason the face rent is high.
- ◻️ **They can't be compared — different structures and concessions make each lease its own data point.**
  - This is exactly what net effective rent is for. Declining to normalize leaves you with face rents, which is how the broker arrived at $11.

**Takeaway.** Compare rent comps on a net effective, same-structure basis. Face rent is the number the landlord advertises; net effective is the number the landlord keeps.

- Convert gross and modified-gross rents to NNN before comparing.
- Spread free rent and TI over the lease term, then subtract.
- High face rent with heavy concessions often signals a soft market, not a strong one.

---

## Lease economics

### [ ] 6. "One month free" — what rent goes in the model?

`id: mf-concession-effective-rent` · lease-econ · **beginner** · multifamily · acquisitions / assetManagement

**Scenario.** A newly built apartment community is advertising one-bedrooms at $2,400 a month with one month free on a 12-month lease. The offering memorandum's rent roll shows these units at $2,400. You're building the Year 1 revenue line and choosing a rent to use as a comp for a nearby deal.

| | |
|---|---|
| Asking (face) rent | $2,400 / month |
| Lease term | 12 months |
| Concession | 1 month free |

**Q: What effective monthly rent do you underwrite?**

- ✅ **$2,200 — eleven paid months spread over a twelve-month lease.**
  - $2,400 × 11 = $26,400 collected over 12 months = $2,200 a month. That is an 8.3% discount to face. The rent roll's $2,400 is the lease rate, not the cash the unit produces.
- ◻️ **$2,400 — the concession is a one-time marketing cost, not a rent reduction.**
  - It is only one-time if the next lease signs at $2,400 with no concession. In a lease-up with competing new buildings that is the assumption that needs proving. Year 1 cash is $2,200 either way.
- ◻️ **$2,215 — $2,400 × 12 ÷ 13.**
  - Treats the free month as a thirteenth month added to the lease. Here the free month sits inside the 12-month term, so the tenant pays for 11 months, not 12.
- ◻️ **$2,300 — concessions burn off during the year, so use the midpoint.**
  - A concession on a signed lease doesn't burn off mid-lease. Burn-off happens across the rent roll as leases renew, and only if the market supports it.

**Takeaway.** Effective rent = face rent × paid months ÷ lease months. Underwrite cash, and treat concession burn-off as a separate assumption that has to be defended.

- One month free on a 12-month lease is an 8.3% discount.
- A rent roll at face rent overstates revenue when concessions are in the market.
- Check whether renewals are signing at face or at effective.

---

### [ ] 7. Renew at $29 or re-lease at $31?

`id: renewal-vs-new-tenant-economics` · lease-econ · intermediate · retail · assetManagement

**Scenario.** A 5,000 SF in-line tenant at your shopping center is expiring. They will renew for five years at $29/SF with a modest refresh allowance. Your leasing broker thinks a new tenant would pay $31/SF, but the space would sit empty while it is marketed and built out. You need to recommend one path to the investment committee.

| | Renewal | New tenant |
|---|---|---|
| Rent | $29.00/SF | $31.00/SF |
| Downtime | None | 9 months |
| Free rent | None | 3 months |
| TI | $5/SF | $40/SF |
| Leasing commission | 2% of lease value | 6% of lease value |
| Unrecovered expenses while vacant | — | $8/SF per year |

**Q: Which path is better over the next five years?**

- ✅ **Renew — it nets about $137/SF over five years against about $69/SF for the new lease. A $2 rent premium doesn't come close to paying for the downtime and capital.**
  - Renewal: $29 × 5 = $145, less $5 TI and $2.90 commission = about $137/SF. New tenant: 12 months without rent leaves 48 months at $31 = $124; less $40 TI, $9.30 commission and $6.00 of carried expenses = about $69/SF. The gap is roughly $68/SF, or $342,000 on 5,000 SF. The new lease does run a year longer, but that tail doesn't close the gap.
- ◻️ **Take the new tenant — $2 more rent is $10,000 of NOI, and at a 7% cap that adds about $143,000 of value.**
  - The value math is right and it is the best argument for re-leasing. It still loses: $143,000 of added value against roughly $342,000 of lost cash flow and capital. The trade works only when the rent premium is much larger.
- ◻️ **Take the new tenant — the higher rent resets the comps for the rest of the center.**
  - A real effect, but a $31 face rent bought with $40 of TI and three months free is a weak comp. Other tenants' brokers will read the concessions.
- ◻️ **It's a wash — the higher rent roughly offsets the downtime.**
  - Twelve months without rent is $31/SF of lost income by itself. A $2 premium earns back $8/SF over the remaining four years.

**Takeaway.** Compare renewal and re-leasing on total net cash over the same horizon. Downtime, TI and commissions usually outweigh a modest rent premium.

- Lost rent in downtime is often the single largest cost of turning a tenant.
- Break-even premium = (downtime + TI + commission gap) ÷ remaining paid years.
- Renewal probability deserves more attention in a model than market rent growth.

---

### [ ] 8. The tenant wants more TI and offers $2 more rent

`id: ti-amortization-into-rent` · lease-econ · intermediate · office · assetManagement / acquisitions

**Scenario.** A medical-office tenant signing a 10-year lease asks for an extra $20/SF of tenant improvements beyond the standard allowance. In return they offer to pay an additional $2.00/SF a year in rent "so the landlord is made whole." Ownership's policy is to earn 8% on any above-standard TI it funds.

| | |
|---|---|
| Extra TI requested | $20.00/SF |
| Lease term | 10 years |
| Tenant's offer | +$2.00/SF per year |
| Landlord's required return on TI | 8% |

**Q: Is +$2.00/SF enough?**

- ✅ **No — $2.00 a year only returns the $20 with no interest. At 8% over 10 years the amortized charge is about $2.98/SF.**
  - $2.00 × 10 = $20, a 0% return. Amortizing $20 at 8% over 10 years gives an annual payment of roughly $2.98 ($20 ÷ 6.71 annuity factor). Accepting $2.00 is an interest-free loan to the tenant, and one that carries the tenant's credit risk.
- ◻️ **Yes — ten years at $2.00 repays the full $20.**
  - Repays principal only. The landlord funds $20 on day one and gets it back over a decade; that capital has a cost, and the tenant could default before it is repaid.
- ◻️ **No — the landlord needs $3.60/SF: $20 plus 8% a year for ten years, divided by ten.**
  - Charges interest on the full $20 for all ten years even though the balance declines as it is repaid. $3.60 works out to a return of roughly 12%, not 8%.
- ◻️ **Yes — the extra rent raises NOI, and the higher value at sale covers the difference.**
  - TI amortization rent ends when the lease does, and buyers discount above-market rent. Counting on a full cap-rate multiple of an amortization payment double counts the capital.

**Takeaway.** Extra TI is a loan to the tenant. Price it like one: amortize at the required return over the lease term, not by dividing the dollars by the years.

- Dollars ÷ years returns principal at 0%.
- Rule of thumb: 8% over 10 years costs about $0.15 a year per $1 of TI.
- Tenant credit matters. Unamortized TI is lost if the tenant fails.

---

## Sensitivity

### [ ] 9. RevPAR falls 10% — what happens to NOI?

`id: hotel-operating-leverage` · sensitivity · intermediate · hotel · acquisitions / assetManagement / mortgageUw

**Scenario.** A select-service hotel produces $10.0M of revenue and $3.0M of NOI. About 60% of its operating costs are fixed: base staffing, property tax, insurance, franchise and system fees, utilities. Your downside case takes RevPAR down 10%, and a colleague has modeled NOI down 10% to match.

| | |
|---|---|
| Total revenue | $10.0M |
| Operating costs | $7.0M |
| NOI (30% margin) | $3.0M |
| Fixed share of costs | 60% ($4.2M) |
| Downside | Revenue −10% |

**Q: What does a 10% revenue decline do to NOI?**

- ✅ **NOI falls about 24%, to roughly $2.28M — fixed costs don't flex, so most of the lost revenue drops straight through.**
  - Revenue falls to $9.0M. Variable costs are $2.8M, or 28% of revenue, and fall to $2.52M. Fixed costs stay at $4.2M. NOI = $9.0M − $2.52M − $4.2M = $2.28M, down $0.72M or 24%. Flow-through is 72%: each lost revenue dollar costs 72 cents of NOI.
- ◻️ **NOI falls 10% — the margin holds at 30%.**
  - Holding the margin constant assumes every cost is variable. With $4.2M of fixed cost the margin compresses to about 25%.
- ◻️ **NOI falls about 33% — the full $1.0M of lost revenue comes out of NOI.**
  - Treats all costs as fixed. Some costs do fall with volume, such as housekeeping labor, supplies and commissions, so the hit is smaller. This is closer to right when the decline comes from rate rather than occupancy.
- ◻️ **NOI falls less than 10% — management cuts costs in a downturn.**
  - Managers do cut, but that is a response to model separately, not a default. Brand standards and minimum staffing limit how far costs can come down.

**Takeaway.** Fixed costs create operating leverage: the percentage change in NOI is a multiple of the percentage change in revenue. Hotels reprice nightly and carry heavy fixed costs, so they have the most of it.

- NOI change ≈ revenue change × flow-through ÷ margin.
- A rate-driven decline flows through harder than an occupancy-driven one.
- Size hotel debt on downside NOI, not on a constant margin.

---

### [ ] 10. 10% cost overrun or 10% rent miss — which hurts more?

`id: dev-cost-vs-rent-sensitivity` · sensitivity · intermediate · mixed · development

**Scenario.** A ground-up project is budgeted at $50M all-in and underwritten to $5.0M of stabilized revenue and $1.75M of operating expenses that are largely fixed. Stabilized assets like it trade at a 5.25% cap. Before committing, the investment committee asks which risk deserves more of the contingency discussion: a 10% cost overrun or rents coming in 10% under pro forma.

| | |
|---|---|
| Total project cost | $50.0M |
| Stabilized revenue | $5.0M |
| Operating expenses | $1.75M |
| Stabilized NOI | $3.25M |
| Yield on cost | 6.50% |
| Market cap rate | 5.25% |

**Q: Which miss does more damage?**

- ✅ **The rent miss — it cuts NOI by about 15% and takes yield on cost to 5.50%, leaving roughly $2.4M of profit. The cost overrun leaves about $6.9M.**
  - Rent miss: revenue $4.5M, NOI $2.75M (down 15.4% because expenses don't fall), yield on cost 5.50%, value $2.75M ÷ 5.25% = $52.4M, profit $2.4M. Cost overrun: cost $55M, yield on cost 5.91%, value unchanged at $61.9M, profit $6.9M. Base-case profit is $11.9M. The rent miss removes about 80% of it; the overrun about 42%.
- ◻️ **They are equivalent — 10% is 10%.**
  - Yield on cost is NOI over cost, so equal percentage moves in NOI and in cost would be close to equivalent. But a 10% rent miss is not a 10% NOI miss. Fixed expenses turn it into about 15%.
- ◻️ **The cost overrun — it is real cash out of pocket, while rents can recover later.**
  - The overrun is a one-time $5M. The rent miss is capitalized: $500,000 of lost NOI at a 5.25% cap is about $9.5M of value. Rents may recover, but underwriting on recovery is hope, not analysis.
- ◻️ **Neither matters much — yield on cost stays above the market cap rate in both cases.**
  - A positive spread isn't the same as an adequate one. At 5.50% the development spread is 25 bps, far too thin to pay for construction and lease-up risk.

**Takeaway.** Development profit is more sensitive to revenue than to cost, because a revenue miss is magnified by fixed expenses and then capitalized. A cost overrun is paid once; a rent miss is paid at the cap rate.

- Yield on cost = stabilized NOI ÷ total cost. Test both halves.
- A 10% rent miss is typically a 13–16% NOI miss.
- Value lost ≈ lost NOI ÷ cap rate, about 19× at a 5.25% cap.
