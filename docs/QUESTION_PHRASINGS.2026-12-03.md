# Candidate question phrasings — 2026-12-03

Ten candidate situational questions aimed at the thinnest parts of the bank. These are **proposals for review**, not shipped content: nothing here is registered in `src/quiz/situational/index.ts`. Each is written to the `SituationalCase` shape so an approved one can be dropped into a file with little rework.

## How the gaps were measured

Counts come from the 71 situational cases shipped in `src/quiz/situational/`. The `question_submissions` table (where `approved` / `integrated` status lives) could not be read because the `learncre` Supabase project is paused, so community-submission approvals are **not** reflected here.

| Dimension | Thin | Well covered |
|---|---|---|
| Category | absorption 1, comp-selection 2, lease-econ 2, sensitivity 2 | deal-process 21, document-literacy 13, investment-thesis 9 |
| Difficulty | beginner 4 | intermediate 33, advanced 34 |
| Asset class | hotel 1, retail 2, industrial 3 | multifamily 11, office 9, mixed 8 (38 untagged) |
| Role | development 9 | acquisitions 40, assetManagement 31, portfolioMgmt 25, mortgageUw 19 |

What the ten candidates add:

| # | Category | Asset class | Difficulty | Roles |
|---|---|---|---|---|
| 1 | absorption | retail | beginner | development, acquisitions |
| 2 | absorption | industrial | intermediate | acquisitions, portfolioMgmt |
| 3 | absorption | hotel | advanced | development, acquisitions |
| 4 | comp-selection | retail | beginner | acquisitions |
| 5 | comp-selection | hotel | intermediate | acquisitions, assetManagement |
| 6 | lease-econ | industrial | beginner | assetManagement, acquisitions |
| 7 | lease-econ | retail | intermediate | assetManagement, mortgageUw |
| 8 | sensitivity | hotel | intermediate | assetManagement, mortgageUw |
| 9 | sensitivity | industrial | beginner | acquisitions, mortgageUw |
| 10 | sensitivity | multifamily | advanced | development |

Review legend: mark each heading `[x]` accept · `[r]` reject · `[e]` accept with edits.

---

## 1. [ ] Strip center lease-up: how long to 90%?

`id: retail-leaseup-to-stabilization` · absorption · retail · beginner · development, acquisitions

**Scenario.** Your firm just delivered a 60,000 SF unanchored strip center. It opened 40% pre-leased. Since opening, the leasing team has signed about 3,000 SF of shop space per month, and the broker expects that pace to hold. The construction lender defines stabilization as 90% leased.

**Data**
- Total GLA: 60,000 SF
- Pre-leased at opening: 40%
- Leasing pace: 3,000 SF/month
- Stabilization threshold: 90% leased

**Q: Roughly how long until the center hits the lender's stabilization threshold?**

- ✅ **About 10 months — you need 30,000 more SF to get from 24,000 leased to 54,000.**
  - Target leased: 60,000 × 90% = 54,000 SF. Already leased: 60,000 × 40% = 24,000 SF. Gap: 30,000 SF ÷ 3,000/mo = 10 months. Note this is *leased*, not *rent-paying*: build-out and free rent usually push rent commencement several months later.
- ◻️ **About 12 months — 36,000 SF of vacancy at 3,000 SF/month.**
  - Solves for 100% leased, not the 90% threshold. Stabilization is defined by the loan document, and unanchored strip rarely runs full.
- ◻️ **About 18 months — 54,000 SF at 3,000 SF/month.**
  - Ignores the 24,000 SF already pre-leased. You only need to lease the gap, not the whole target.
- ◻️ **About 20 months — 60,000 SF at 3,000 SF/month.**
  - Ignores both the pre-leasing and the 90% threshold.

**Takeaway.** Lease-up time is (target leased SF − leased SF today) ÷ monthly pace. Read the stabilization definition first, then solve for the gap, not the building.

**Tips**
- Stabilization is whatever the loan agreement says it is; find the number before you model.
- Pre-leasing shortens the gap, so credit it.
- Leased is not the same as paying rent; add a commencement lag for cash flow.

---

## 2. [ ] Strong absorption, rising vacancy: where does the submarket land?

`id: industrial-supply-vs-absorption` · absorption · industrial · intermediate · acquisitions, portfolioMgmt

**Scenario.** An industrial submarket has 50 million SF of inventory at 6.0% vacancy. Developers have 2.5 million SF of speculative space delivering over the next 12 months, none of it pre-leased. Net absorption has run at 2.0 million SF per year and the broker's pitch is that "demand is as strong as ever." Your deal assumes vacancy tightens.

**Data**
- Existing inventory: 50.0M SF
- Current vacancy: 6.0% (3.0M SF)
- Spec deliveries, next 12 months: 2.5M SF
- Trailing net absorption: 2.0M SF/year

**Q: If absorption holds at the trailing pace, where is submarket vacancy in 12 months?**

- ✅ **About 6.7% — vacancy rises even though absorption stays strong.**
  - Vacant SF: 3.0M + 2.5M delivered − 2.0M absorbed = 3.5M. Inventory: 52.5M. Vacancy = 3.5 ÷ 52.5 ≈ 6.7%. Deliveries outrun absorption by 0.5M SF, so the market loosens by roughly 70 bps. An underwriting that assumes tightening needs absorption above 2.5M SF.
- ◻️ **About 2.0% — 2.0M SF of absorption against 3.0M SF of vacancy.**
  - Ignores the pipeline entirely. Trailing absorption only tightens a market when supply is not being added.
- ◻️ **About 10.5% — the 2.5M SF of new space stacks on top of existing vacancy.**
  - Ignores absorption. This is the zero-demand case, useful as a downside, but not the base case the prompt describes.
- ◻️ **Still 6.0% — strong demand offsets new supply.**
  - "Strong" is not a number. Supply of 2.5M against demand of 2.0M is a 0.5M SF net add to vacancy.

**Takeaway.** Vacancy moves on absorption *minus* deliveries, over a growing inventory base. Healthy demand and rising vacancy can both be true.

**Tips**
- Always net the pipeline against absorption before forming a rent-growth view.
- Recompute the denominator: new deliveries raise inventory too.
- Ask how much of the pipeline is pre-leased; spec space is the part that hits vacancy.

---

## 3. [ ] New hotel pro forma: stabilized in year one?

`id: hotel-ramp-up-underwriting` · absorption · hotel · advanced · development, acquisitions

**Scenario.** A developer is pitching a 150-key select-service hotel opening next year. The pro forma shows 72% occupancy at a $160 ADR from opening day. Comparable new openings in the market have ramped at roughly 55% in year one and 65% in year two before reaching 72% in year three. The construction loan carries interest from day one.

**Data**
- Keys: 150
- Pro forma ADR: $160
- Pro forma year-1 occupancy: 72%
- Typical ramp: 55% / 65% / 72%
- Year-1 RevPAR: $115.20 pro forma vs $88.00 on the ramp

**Q: What is the main problem with the pro forma, and how big is it?**

- ✅ **It skips the ramp. Year-1 room revenue is overstated by about $1.5M, and the capital stack needs a reserve to carry that shortfall.**
  - RevPAR gap: $160 × (72% − 55%) = $27.20. Times 150 keys × 365 nights = 54,750 room-nights, so about $1.49M of room revenue that will not exist in year one, plus a smaller shortfall in year two. Hotels have no leases, so occupancy has to be built from zero through sales and brand-channel momentum. The fix is a ramp schedule plus an operating-deficit and interest reserve sized to it.
- ◻️ **The ADR is too high. New hotels must discount heavily, so cut ADR and keep occupancy.**
  - Some opening-rate discounting is real, but the comps describe an occupancy ramp at market rate. Cutting ADR without fixing occupancy still leaves year one overstated.
- ◻️ **Nothing material. Stabilized value is what matters, and year three matches the comps.**
  - Stabilized value drives the exit, but the ramp drives how much equity is needed to get there. Underfunding the ramp is how viable hotels hit a liquidity wall.
- ◻️ **Occupancy of 72% is unachievable for select-service; underwrite 55% permanently.**
  - The comps reach 72% by year three. The issue is timing, not the stabilized level.

**Takeaway.** Hotels ramp over two to three years. A pro forma that opens stabilized overstates early revenue and understates the reserves needed to survive the ramp.

**Tips**
- RevPAR = ADR × occupancy; a ramp in either one flows straight to revenue.
- Size the operating-deficit and interest reserve off the ramp schedule, not the stabilized year.
- Check ramp assumptions against actual recent openings in the same market.

---

## 4. [ ] Closest comp or most similar comp?

`id: retail-anchor-comp-weighting` · comp-selection · retail · beginner · acquisitions

**Scenario.** You are pricing a 95%-leased grocery-anchored neighborhood center. The broker hands you four sale comps. One is directly across the street and closed last month. Two others are grocery-anchored centers a few miles away. The fourth is a power center.

**Data**
- Comp A: grocery-anchored, 5 miles away, sold 4 months ago, 6.25% cap
- Comp B: grocery-anchored, same trade area, sold 6 months ago, 6.50% cap
- Comp C: unanchored strip, across the street, sold 1 month ago, 7.75% cap
- Comp D: power center, 10 miles away, sold 2 years ago, 7.25% cap

**Q: Which comps should carry the most weight in your cap rate?**

- ✅ **A and B. Same product type and anchor profile matter more than being the nearest or newest sale.**
  - A grocery anchor changes the risk of the income: daily-needs traffic, a long-term credit lease, and stickier inline tenants. Buyers price that as a different product from unanchored strip. A and B are recent enough and bracket the answer at roughly 6.25–6.50%. C is useful only as evidence of the local spread between anchored and unanchored.
- ◻️ **C. It is across the street and the most recent trade.**
  - Location and recency are important, but only among comparable product. Using a 7.75% unanchored cap would underprice the subject by a wide margin.
- ◻️ **All four, averaged. More data points give a more reliable answer.**
  - Averaging gives about 6.94%, a number that describes no actual property type. Unlike comps add noise, not reliability.
- ◻️ **D. Power centers are the largest and most institutional comp.**
  - Different format, different tenant mix, 10 miles out, and two years stale.

**Takeaway.** Filter comps for product type first, then weigh location and recency. A nearby sale of a different product is context, not a comp.

**Tips**
- Anchored and unanchored retail trade at different caps; do not blend them.
- Two good comps beat four mixed ones.
- Keep the off-type comp as a sanity check on the spread.

---

## 5. [ ] RevPAR index of 118: against whom?

`id: hotel-compset-selection` · comp-selection · hotel · intermediate · acquisitions, assetManagement

**Scenario.** You are underwriting the purchase of a 180-key upscale select-service hotel near an airport. The seller's package highlights a RevPAR index of 118, meaning the hotel earns 18% more revenue per available room than its competitive set. Reading the benchmarking report, you see the set is five hotels: two economy properties, one 30-year-old limited-service hotel, and two upscale select-service hotels of similar age.

**Data**
- Subject: 180 keys, upscale select-service, 6 years old
- Seller's comp set: 5 hotels
- Of those, true peers: 2 (upscale select-service, similar age)
- Reported RevPAR index: 118
- Subject RevPAR vs the two true peers: roughly at parity

**Q: How should you treat the 118 index in your underwriting?**

- ✅ **Rebuild the comp set around true peers and underwrite from the re-based index, which is closer to 100.**
  - An index is only as meaningful as the set behind it. Economy and aging limited-service hotels charge materially lower rates, so including them inflates the subject's index. Against real competitors the hotel is at fair share. That removes the "outperformer" story and also means there is no easy index gain to underwrite either way.
- ◻️ **Accept it. The benchmarking report is third-party data, so the index is objective.**
  - The data is third-party, but the hotel's owner or manager chooses the set. The arithmetic is objective; the peer selection is not.
- ◻️ **Read 118 as proof of pricing power and underwrite above-market ADR growth.**
  - Compounds the error. The premium is against cheaper product, not evidence the hotel can push rate against its real competitors.
- ◻️ **Discard the benchmarking data and rely on the hotel's own trailing-12 financials.**
  - Throws away the most useful market context. The fix is a better set, not no set.

**Takeaway.** A hotel comp set should match chain scale, age, location, and demand source. Check who is in the set before you believe the index.

**Tips**
- Index above 100 means above fair share, but only relative to the chosen set.
- Owners pick their own comp set; always ask to see the list.
- Re-base to true peers before using the index to justify rate or occupancy growth.

---

## 6. [ ] Five months free: what is the rent really worth?

`id: industrial-net-effective-rent` · lease-econ · industrial · beginner · assetManagement, acquisitions

**Scenario.** A tenant will sign a 5-year lease on your 100,000 SF warehouse at $8.00/SF NNN, flat for the term, in exchange for 5 months of free rent up front. Your leasing report needs the net effective rent so the deal can be compared with another proposal that has no free rent.

**Data**
- Size: 100,000 SF
- Face rent: $8.00/SF NNN, flat
- Term: 60 months
- Free rent: 5 months

**Q: What is the net effective rent, ignoring TI, commissions, and time value?**

- ✅ **About $7.33/SF — you collect 55 of 60 months.**
  - Total rent collected: $8.00 × (55 ÷ 12) = $36.67/SF over the term. Spread over 5 years: $7.33/SF per year. Equivalently $8.00 × 55/60. On 100,000 SF, the concession is worth about $333,000. A fuller version also deducts TI and leasing commissions amortized over the term.
- ◻️ **$8.00/SF — that is the rent in the lease.**
  - That is face rent. Net effective rent exists precisely to strip out concessions so deals can be compared.
- ◻️ **About $4.67/SF — subtract five months of rent from the annual figure.**
  - Charges the whole concession against one year. Free rent is spread across the full term.
- ◻️ **$7.60/SF — take 5% off for the 5 free months.**
  - There is no basis for 5%. Five of 60 months is 8.3% of the term.

**Takeaway.** Net effective rent = total rent actually collected ÷ term. Face rent tells you what the lease says; net effective tells you what the deal is worth.

**Tips**
- Free months ÷ total months = the percentage haircut on flat rent.
- Compare proposals on net effective, never on face rent.
- Next refinements: amortize TI and commissions, then discount for time value.

---

## 7. [ ] The grocer leaves: how much NOI is really at risk?

`id: retail-cotenancy-exposure` · lease-econ · retail · intermediate · assetManagement, mortgageUw

**Scenario.** The grocery anchor at your 120,000 SF center has told you it will not renew, and its lease expires in 9 months. The anchor pays $12/SF on 45,000 SF. Reviewing the inline leases, you find six tenants totaling 22,000 SF with co-tenancy clauses: if the anchor space is not operating, their base rent drops to 50% until a replacement anchor opens, and after 12 months of failure they may terminate. Those six tenants average $30/SF.

**Data**
- Anchor: 45,000 SF at $12/SF ($540,000/year)
- Inline tenants with co-tenancy: 22,000 SF at $30/SF ($660,000/year)
- Co-tenancy remedy: 50% base rent, then termination right after 12 months
- Time to anchor expiration: 9 months

**Q: What is the annual base rent at risk once the anchor goes dark, before any termination?**

- ✅ **About $870,000 — the anchor's $540,000 plus $330,000 of co-tenancy rent reductions.**
  - Anchor rent lost: 45,000 × $12 = $540,000. Co-tenancy abatement: 22,000 × $30 × 50% = $330,000. The second number is easy to miss because those tenants are still open and still "leased." The 12-month clock matters more: if no replacement opens in time, the remaining $330,000 can walk too, so re-tenanting speed is the whole game.
- ◻️ **$540,000 — only the anchor's rent goes away.**
  - Reads the rent roll but not the leases. Co-tenancy clauses tie inline rent to the anchor's operation.
- ◻️ **About $1.2M — the anchor plus all $660,000 of the co-tenancy tenants' rent.**
  - That is the downside if the 12-month cure period lapses and all six terminate. It is the stress case, not the day-one loss.
- ◻️ **Nothing until the 12-month cure period ends.**
  - Backwards. The rent reduction starts when the anchor stops operating; the 12 months gates termination, not abatement.

**Takeaway.** In anchored retail, losing the anchor costs more than the anchor's rent. Abstract co-tenancy clauses and add their abatement and termination exposure to the downside.

**Tips**
- Co-tenancy has two stages: rent reduction first, termination right later. Model both.
- Check whether the trigger is the anchor *operating* or merely *paying rent*.
- A lender sizing to in-place NOI will want the co-tenancy exposure quantified.

---

## 8. [ ] Hotel revenue falls 10%: what happens to NOI?

`id: hotel-operating-leverage` · sensitivity · hotel · intermediate · assetManagement, mortgageUw

**Scenario.** A full-service hotel generates $10.0M of total revenue and $3.0M of NOI. Of its $7.0M in expenses, about 40% varies with revenue (housekeeping labor, supplies, franchise and management fees) and 60% is fixed (base staffing, utilities, property tax, insurance). Your downside case has revenue falling 10%.

**Data**
- Revenue: $10.0M
- Expenses: $7.0M (40% variable, 60% fixed)
- NOI: $3.0M (30% margin)
- Downside: revenue −10%

**Q: By roughly how much does NOI fall?**

- ✅ **About 24% — NOI drops to roughly $2.28M.**
  - Variable expenses: $2.8M, falling 10% to $2.52M. Fixed stays at $4.2M. New NOI: $9.0M − $2.52M − $4.2M = $2.28M, down $720,000 or 24%. Only 28 cents of every lost revenue dollar is saved; 72 cents falls through to NOI. That operating leverage is why hotel DSCR moves much faster than hotel revenue.
- ◻️ **About 10% — NOI moves in line with revenue.**
  - True only if every expense were variable and margin held at 30%. Fixed costs do not shrink with occupancy.
- ◻️ **About 33% — the full $1.0M comes out of NOI.**
  - Treats all expenses as fixed. Some costs do flex down with fewer occupied rooms and lower fee bases.
- ◻️ **About 3% — a 10% revenue decline times the 30% margin.**
  - Multiplies two percentages that do not belong together. The margin tells you the level of NOI, not its sensitivity.

**Takeaway.** With a large fixed cost base, a revenue decline hits NOI at a multiple. Split expenses into fixed and variable before running any downside.

**Tips**
- Flow-through = 1 − variable expense ratio on the lost revenue.
- Lower-margin properties have more operating leverage, not less.
- Stress DSCR on NOI after operating leverage, not on a proportional haircut.

---

## 9. [ ] Cap rate moves 50 bps: what happens to value?

`id: cap-rate-move-value-impact` · sensitivity · industrial · beginner · acquisitions, mortgageUw

**Scenario.** You bought a warehouse producing $1.5M of NOI at a 5.0% cap rate, financed with a 65% LTV loan. Rates have risen and brokers now say comparable buildings trade at 5.5%. NOI is unchanged.

**Data**
- NOI: $1.5M
- Purchase cap rate: 5.0% (price $30.0M)
- Current market cap rate: 5.5%
- Loan: $19.5M (65% LTV at purchase)

**Q: Roughly how much has the property's value changed?**

- ✅ **Down about 9%, or roughly $2.7M.**
  - New value: $1.5M ÷ 5.5% = $27.27M, down $2.73M from $30.0M, or 9.1%. The shortcut: value changes by old cap ÷ new cap − 1 = 5.0/5.5 − 1. With the loan fixed at $19.5M, equity falls from $10.5M to about $7.8M, a 26% loss, and LTV drifts up to about 71.5%.
- ◻️ **Down about 0.5%, matching the 50 bps move.**
  - Confuses a change in the rate with a change in value. A half-point move on a 5% cap is a 10% change in the divisor.
- ◻️ **Down exactly 10%, because the cap rate rose by 10%.**
  - Close, but value is NOI ÷ cap, so a 10% higher cap divides value by 1.10, which is a 9.1% decline, not 10%.
- ◻️ **Unchanged, because NOI did not move.**
  - Value is NOI ÷ cap. Either input moving changes value.

**Takeaway.** The lower the starting cap rate, the more a given basis-point move hurts. And leverage multiplies the value change into a much larger equity change.

**Tips**
- Value change ≈ old cap ÷ new cap − 1.
- 50 bps on a 5% cap is about −9%; on a 7% cap it is about −7%.
- Translate value moves into equity and LTV before judging the damage.

---

## 10. [ ] Two small misses, one thin deal: stress the development spread

`id: development-spread-sensitivity` · sensitivity · multifamily · advanced · development

**Scenario.** A multifamily development is budgeted at $50M all-in and projected to stabilize at $5.0M of revenue and $1.75M of operating expenses. Comparable stabilized assets trade at a 5.25% cap. The investment committee asks for a combined downside: hard costs come in 10% over on the total budget and rents land 5% below pro forma, with operating expenses unchanged.

**Data**
- Budget: $50M · downside $55M
- Stabilized revenue: $5.0M · downside $4.75M
- Operating expenses: $1.75M (held flat)
- Base NOI: $3.25M · base yield on cost 6.50%
- Market cap rate: 5.25%

**Q: What does the combined downside do to the deal?**

- ✅ **Yield on cost falls to about 5.45%, the spread to market shrinks from 125 bps to about 20 bps, and profit drops from roughly $11.9M to about $2.1M.**
  - Downside NOI: $4.75M − $1.75M = $3.0M, a 7.7% drop on a 5% rent miss because expenses are fixed. Yield on cost: $3.0M ÷ $55M = 5.45%. Value at 5.25%: $57.1M against $55M of cost, so about $2.1M of profit versus $61.9M − $50M = $11.9M in the base case. Two ordinary misses erase more than 80% of the profit, before any cap rate movement.
- ◻️ **Yield on cost falls to about 5.9%; the cost overrun is what matters.**
  - That is $3.25M ÷ $55M, the cost shock alone. It leaves out the rent miss, and the two compound.
- ◻️ **Yield on cost falls to about 6.2%, in line with the 5% rent miss.**
  - Applies the rent decline proportionally to yield and ignores both the cost overrun and the fixed expense base.
- ◻️ **The spread is unaffected because the market cap rate did not change.**
  - The spread is yield on cost minus market cap. Yield on cost moved 105 bps even though the cap rate stood still.

**Takeaway.** Development profit lives in the spread between yield on cost and market cap. Cost and rent shocks hit the numerator and denominator at once, so run them together, not one at a time.

**Tips**
- Yield on cost = stabilized NOI ÷ total cost; recompute both halves in a downside.
- A 5% rent miss is a bigger NOI miss when expenses are fixed.
- A spread near 125 bps leaves little room; check what combined miss takes it to zero.
