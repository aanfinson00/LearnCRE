# Question candidates — 2026-12-02

Ten candidate situational questions aimed at the thinnest parts of the bank. Nothing here is wired into the app: these are drafts for review. Mark each one, and the accepted ones can be converted to `src/quiz/situational/<id>.ts` files as-is (every draft already carries the full `SituationalCase` shape: scenario, data grid, question, one best option, explained distractors, takeaway, three tips).

Status legend: `[ ]` awaiting review · `[x]` approved · `[r]` rejected · `[e]` approve with edits (add a note)

## How the gaps were measured

Coverage was counted from the 71 situational cases registered in `src/quiz/situational/` on `main`. The Supabase `question_submissions` table (where community submissions carry an `approved` status) could not be read because the `learncre` Supabase project is paused, so community approvals are not reflected in these counts.

| Category | Cases in bank | Added here |
| --- | ---: | ---: |
| absorption | 1 | 3 |
| comp-selection | 2 | 3 |
| lease-econ | 2 | 2 |
| sensitivity | 2 | 2 |
| diagnostic | 7 | — |
| pricing | 7 | — |
| risk | 7 | — |
| investment-thesis | 9 | — |
| document-literacy | 13 | — |
| deal-process | 21 | — |

Secondary gaps the drafts also lean into:

| Dimension | Thin spot in bank | Drafts that hit it |
| --- | --- | --- |
| Difficulty | beginner: 4 of 71 (advanced 34, intermediate 33) | 1, 5, 7, 9 |
| Asset class | hotel 1, retail 2, industrial 3 (multifamily 11, office 9) | hotel: 3, 5 · retail: 2, 4, 8 · industrial: 1, 6, 7 |
| Role | development: 9 tags (acquisitions 40, asset mgmt 31) | 1, 2, 3, 10 |

---

## Absorption

### 1. How many months of supply is your spec building facing?

- [ ] Review status
- Proposed id: `months-of-supply-industrial`
- *Situational · absorption · beginner · industrial · acquisitions/development*

You are underwriting a speculative warehouse in a 40 million SF industrial submarket. Vacancy is 6%. Another 1.8 million SF of spec product is under construction and delivers within the next year; 25% of it is pre-leased. Net absorption over the trailing 12 months was 1.5 million SF.

- **Submarket inventory:** 40,000,000 SF
- **Vacancy:** 6.0%
- **Under construction:** 1,800,000 SF
- **Pre-leased share of pipeline:** 25%
- **Trailing-12 net absorption:** 1,500,000 SF

**Q: Roughly how many months of supply is the submarket carrying?**

- ✅ **A.** About 30 months — existing vacancy plus the unleased part of the pipeline, divided by annual net absorption.
  - Vacant today: 40M × 6% = 2.4M SF. Unleased pipeline: 1.8M × 75% = 1.35M SF. Total available: 3.75M SF. At 1.5M SF a year that is 2.5 years, or 30 months. The market will not lease to zero vacancy, so read this as a gauge of competition, not a countdown: anything well above 24 months says your lease-up assumption needs room.
- ◻️ **B.** About 19 months — 2.4M SF of vacancy at 1.5M SF a year.
  - Counts only what is vacant today. The spec buildings under construction will be competing for the same tenants during your lease-up, so leaving them out understates supply by more than a third.
- ◻️ **C.** About 34 months — vacancy plus the full 1.8M SF pipeline.
  - Right idea, but the 450,000 SF that is already pre-leased is not competing for tenants. Only the unleased 1.35M SF belongs in the numerator.
- ◻️ **D.** About 11 months — the unleased pipeline at 1.5M SF a year.
  - Counts only the new buildings and ignores the 2.4M SF already sitting vacant, which is the larger share of what a tenant can tour today.

**Takeaway:** Months of supply is available space divided by the pace of net absorption, and available space means existing vacancy plus unleased deliveries. It turns a vacancy rate into a time estimate, which is what a lease-up budget actually needs.

- Numerator: vacant space today plus the unleased share of the pipeline.
- Denominator: net absorption, not gross leasing volume.
- Pre-leased construction is demand already spoken for; exclude it.

### 2. 420,000 SF of leasing — so why did vacancy rise?

- [ ] Review status
- Proposed id: `gross-vs-net-absorption-retail`
- *Situational · absorption · intermediate · retail · development/assetManagement*

A broker's year-end report for a 12 million SF retail submarket leads with "420,000 SF of leasing activity." You own a center there with 60,000 SF to lease and the report is being used to defend a 12-month lease-up. The detail behind the headline: 150,000 SF was renewals in place, 120,000 SF was tenants relocating within the submarket (they vacated 110,000 SF to do it), and 150,000 SF was tenants new to the submarket or expanding. Separately, store closures and move-outs gave back 190,000 SF.

- **Headline leasing activity:** 420,000 SF
- **Renewals in place:** 150,000 SF
- **Relocations within submarket:** 120,000 SF leased / 110,000 SF vacated
- **New-to-market and expansions:** 150,000 SF
- **Closures and move-outs:** 190,000 SF

**Q: What was net absorption for the year, and what does it say about the lease-up?**

- ✅ **A.** About negative 30,000 SF — occupied space shrank, so the headline does not support a quick lease-up.
  - Net absorption is the change in occupied space. Renewals change nothing. Relocations add 120,000 and remove 110,000, for +10,000. New tenants add 150,000. Closures remove 190,000. Net: 10,000 + 150,000 − 190,000 = −30,000 SF. Demand contracted slightly while the report described a busy year, so the 60,000 SF needs a longer lease-up or a rent and concession plan that takes share from other centers.
- ◻️ **B.** Positive 420,000 SF — that is the space tenants committed to.
  - That is gross leasing activity. It counts renewals and relocations, which fill no additional space, and it ignores everything tenants gave back.
- ◻️ **C.** Positive 230,000 SF — leasing activity less the 190,000 SF of closures.
  - Subtracts move-outs but still treats renewals as new demand and ignores the 110,000 SF the relocating tenants left behind.
- ◻️ **D.** Positive 150,000 SF — only new-to-market and expansion deals count.
  - Correctly drops renewals but stops before subtracting the space given back. Absorption is a net figure; the closures belong in it.

**Takeaway:** Gross leasing measures deal volume; net absorption measures whether more space is occupied than a year ago. Only the second tells you whether there is demand left over for your vacancy.

- Renewals and same-submarket relocations are activity, not growth.
- Net absorption = move-ins minus move-outs; check it against the change in vacancy.
- When a report leads with gross leasing, ask for the net figure before you trust the pace.

### 3. A new 200-key hotel opens into a 72% market — when does it recover?

- [ ] Review status
- Proposed id: `hotel-new-supply-absorption`
- *Situational · absorption · advanced · hotel · development/acquisitions*

Your 200-key hotel is about to open into a competitive set of 1,200 rooms running 72% occupancy. Room-night demand in the set has been growing 4% a year and you expect that to continue. Your pro forma assumes the market, including your hotel, is back at a 70% stabilized occupancy when your ramp-up ends.

- **Existing competitive set:** 1,200 rooms
- **Current occupancy:** 72%
- **New supply (your hotel):** 200 rooms
- **Demand growth:** 4% per year
- **Stabilized market occupancy assumed:** 70%

**Q: About how long until the enlarged market is back to 70% occupancy?**

- ✅ **A.** A little over 3 years — demand has to grow about 13% to fill 70% of 1,400 rooms.
  - Occupied rooms today: 1,200 × 72% = 864 a night. After opening the same demand is spread over 1,400 rooms, so occupancy drops to about 62%. Reaching 70% takes 980 occupied rooms, which is 13.4% more demand. At 4% compounding, year 3 gets to roughly 972 (69.4%) and year 4 to roughly 1,011 (72.2%), so the market crosses 70% early in year 4. A pro forma that stabilizes in 24 months is assuming your hotel takes share from the set the whole way.
- ◻️ **B.** Immediately — the market is already above 70%.
  - Ignores the new rooms. Adding 200 rooms to 1,200 is a 16.7% supply increase, and occupancy resets to about 62% on opening day.
- ◻️ **C.** About 2 years — the gap is roughly 8 points and demand grows 4% a year.
  - Treats 4% demand growth as 4 points of occupancy. Growth of 4% on a 62% base is about 2.5 points a year, so 8 points takes more than 3 years.
- ◻️ **D.** About 4 years — demand must grow by the full 16.7% supply increase.
  - That is the time to get back to 72%, the old occupancy. The pro forma only needs 70%, which takes 13.4% demand growth and arrives close to a year sooner.

**Takeaway:** New supply resets occupancy on opening day, and recovery depends on compounding demand growth applied to a lower base. Work in occupied room-nights first and convert to occupancy at the end.

- Occupied rooms = rooms × occupancy; hold that fixed when supply is added.
- Percent demand growth is not the same as occupancy points.
- Compare the market's recovery time with the ramp in the pro forma; the difference is share you must take.

---

## Comp selection

### 4. Which rent comps set the market rent for an unanchored strip?

- [ ] Review status
- Proposed id: `retail-rent-comp-selection`
- *Situational · comp-selection · intermediate · retail · acquisitions/assetManagement*

You are setting the market rent for a vacant 2,000 SF in-line shop in a 45,000 SF unanchored strip center. The broker's package offers four lease comps and suggests "market is mid-$30s."

- **Comp 1:** 1,900 SF in-line shop in the grocery-anchored center across the street — $38 NNN, signed 3 months ago
- **Comp 2:** 1,800 SF in-line shop, unanchored strip half a mile away — $29 NNN, signed 4 months ago, 2 months free on a 5-year term
- **Comp 3:** 6,000 SF drive-thru outparcel on the same corridor — $48 NNN, signed 6 months ago
- **Comp 4:** 2,400 SF in-line shop, unanchored strip one mile away — $28 NNN, signed 7 months ago, no concessions
- **Average of all four:** $35.75 NNN

**Q: Which comps should anchor your market rent?**

- ✅ **A.** Comps 2 and 4 — same format and size, recent — putting market rent in the high $20s; Comp 1 is a ceiling, not a comp.
  - Comps 2 and 4 are unanchored in-line shops of similar size signed in the last seven months. Comp 2's two free months trim its effective rent slightly, so the pair supports roughly $28 to $29. Comp 1 carries a grocery-anchor traffic premium the subject does not have, and Comp 3 is a different product: pads and drive-thrus price on visibility and stacking, not shop-space economics.
- ◻️ **B.** All four — the $35.75 average smooths out the differences.
  - Averaging across formats imports an anchor premium and an outparcel premium into a property that has neither. The result overstates rent by roughly 25%.
- ◻️ **C.** Comp 1 — it is the closest and the most recent.
  - Proximity and recency matter, but only among like properties. Tenants pay more to sit next to a grocer because of the daily foot traffic; that rent is not achievable in an unanchored strip across the street.
- ◻️ **D.** Comp 3 — it is on the same corridor and shows what the best retailers will pay.
  - It shows what a drive-thru user pays for a pad site. The subject space cannot deliver a drive-thru lane or pad visibility, so the rent does not transfer.

**Takeaway:** A rent comp has to match what the tenant is actually buying: format, anchor draw, and size come before distance. Out-of-format comps are useful as upper or lower bounds, not as inputs to the average.

- Match format first (anchored vs unanchored, in-line vs pad), then size, then date and distance.
- Convert face rents to effective rents before comparing.
- An average of unlike comps is a number without a property behind it.

### 5. Which sales comps price a select-service hotel?

- [ ] Review status
- Proposed id: `hotel-per-key-comp-selection`
- *Situational · comp-selection · beginner · hotel · acquisitions*

You are pricing a 120-key branded select-service hotel built in 2016 in a suburban submarket. Four hotel sales have closed nearby in the past year.

- **Comp 1:** 125-key select-service, built 2015, same submarket, 8 months ago — $142,000 per key
- **Comp 2:** 310-key full-service convention hotel downtown, 25,000 SF of meeting space — $265,000 per key
- **Comp 3:** 110-key select-service, built 2018, adjacent submarket, 5 months ago — $151,000 per key
- **Comp 4:** 98-key economy motel, exterior corridors, built 1988 — $58,000 per key
- **Average of all four:** $154,000 per key

**Q: Which comps should you use, and what value do they indicate?**

- ✅ **A.** Comps 1 and 3 — about $142,000 to $151,000 per key, or roughly $17 to $18 million.
  - Both are select-service hotels of similar size and age that traded recently in the same or a neighboring submarket. Applying their range to 120 keys gives $17.0 to $18.1 million. Full-service and economy hotels have different revenue per room, cost structures, and buyers, so their per-key prices do not describe this property.
- ◻️ **B.** All four — the $154,000 average reflects the whole market.
  - The average lands near the right answer only because one comp that is far too high and one that is far too low happen to offset. Swap either one out and the figure moves by tens of thousands of dollars per key. A comp set should be right for a reason.
- ◻️ **C.** Comp 2 — it is the largest and most institutional trade.
  - A full-service convention hotel earns food, beverage, and meeting revenue the subject does not have and costs far more to build. Its per-key price would overvalue the subject by about 80%.
- ◻️ **D.** Comp 4 — it sets a conservative floor.
  - A 1988 exterior-corridor motel is a different service tier with a different guest and a much lower rate. Using it does not make the valuation conservative; it makes it wrong in the other direction.

**Takeaway:** Hotel comps have to match service tier before anything else, because price per key follows revenue per room. A blended average that happens to look reasonable is not evidence.

- Match service tier (economy, select-service, full-service) first.
- Then match size, age, brand, and submarket.
- Check that the answer still holds if you remove any one comp.

### 6. The appraisal blends four industrial cap rates — which ones can a lender rely on?

- [ ] Review status
- Proposed id: `industrial-cap-comp-quality`
- *Situational · comp-selection · advanced · industrial · mortgageUw/acquisitions*

You are sizing a loan on a 250,000 SF multi-tenant warehouse with $2.0 million of NOI, rents at market, and three years of weighted average lease term. The appraisal concludes a 5.75% cap rate, the average of four sales, and cites a fifth sale for price per SF.

- **Comp A:** sale-leaseback, 15-year lease to an investment-grade tenant — 5.1% cap
- **Comp B:** one building in a 12-property national portfolio sale, price allocated by the buyer — 5.3% cap
- **Comp C:** single-asset sale, 220,000 SF multi-tenant, 4-year WALT — 6.2% cap
- **Comp D:** single-asset sale, 300,000 SF multi-tenant, 2.5-year WALT — 6.4% cap
- **Comp E:** vacant building bought by an owner-user — no cap rate, price per SF only
- **Loan request:** 65% of appraised value

**Q: Which cap rate should you underwrite, and what does it do to the loan?**

- ✅ **A.** About 6.2% to 6.4%, from Comps C and D — value falls about 9% and the loan about $2 million.
  - C and D are single-asset sales of multi-tenant buildings with short lease terms, which is what the collateral is. Comp A is priced on a 15-year investment-grade income stream, closer to a bond than to this rent roll. Comp B's price is an allocation inside a portfolio trade and may carry a portfolio premium. Comp E has no income to capitalize. At 6.3%, value is about $31.7 million against $34.8 million at 5.75%, and a 65% loan drops from roughly $22.6 million to $20.6 million.
- ◻️ **B.** 5.75% — four sales is a better sample than two.
  - Sample size does not help when half the sample is a different kind of asset. Two comps that match the collateral carry more information than four that do not.
- ◻️ **C.** About 5.2%, from Comps A and B — they are the institutional trades.
  - Those are the two prices least like the subject: one reflects long-term credit, the other a portfolio allocation. Using them would size the loan to a value this building could not fetch on its own.
- ◻️ **D.** Use Comp E's price per SF instead — it avoids the cap-rate argument.
  - An owner-user pays for occupancy and suitability for their own operation, not for income. That price can sit above or below investor value and says nothing about what a lender recovers from a leased asset.

**Takeaway:** A cap-rate comp carries the lease term, credit, and deal structure of the sale it came from. Screen comps for those conditions of sale before averaging, especially when the result sets loan proceeds.

- Sale-leasebacks and long credit leases price the tenant, not the building.
- Allocated portfolio prices are estimates; single-asset trades are evidence.
- Owner-user sales give a price per SF, not an investor cap rate.

---

## Lease economics

### 7. What is the net effective rent on this warehouse lease?

- [ ] Review status
- Proposed id: `net-effective-rent-basics`
- *Situational · lease-econ · beginner · industrial · assetManagement/acquisitions*

A tenant signs a 5-year lease on a 100,000 SF warehouse at a flat $10.00 per SF NNN. To win the deal the landlord gives 5 months of free rent at the start and a $5.00 per SF tenant improvement allowance. Ignore leasing commissions and the time value of money.

- **Face rent:** $10.00/SF NNN, flat
- **Term:** 60 months
- **Free rent:** 5 months
- **TI allowance:** $5.00/SF

**Q: What is the net effective rent per SF per year?**

- ✅ **A.** About $8.17 — total rent collected, less the TI allowance, spread over the five years.
  - The tenant pays rent for 55 of 60 months: $10.00 × 55 ÷ 12 = $45.83 per SF. Subtract the $5.00 allowance for $40.83, and divide by 5 years: $8.17. The concessions take about 18% off the face rent.
- ◻️ **B.** $10.00 — that is the rent in the lease.
  - That is the face rent. It is what the rent roll shows, but it overstates what the landlord earns once free rent and the allowance are counted.
- ◻️ **C.** About $9.17 — adjust for the free rent only.
  - $45.83 ÷ 5 = $9.17 handles the free rent but leaves out the $5.00 the landlord paid for improvements, which is just as much a cost of the deal.
- ◻️ **D.** $9.00 — adjust for the TI allowance only.
  - ($50.00 − $5.00) ÷ 5 = $9.00 handles the allowance but treats all 60 months as paying months.

**Takeaway:** Net effective rent is what the landlord keeps per year after spreading every concession over the term. It is the figure to use when comparing two deals with different face rents and concession packages.

- Net effective rent = (total rent paid − landlord concessions) ÷ lease years.
- Free rent and TI are both concessions; count both.
- Two leases with the same face rent can have very different effective rents.

### 8. Renew at $30 or hold out for a new tenant at $33?

- [ ] Review status
- Proposed id: `renew-vs-replace-tenant`
- *Situational · lease-econ · intermediate · retail · assetManagement*

A 10,000 SF shop tenant's lease is expiring. The tenant will renew for five years at $30 per SF NNN with a $5 per SF refresh allowance and no downtime. Your leasing broker believes a new tenant would pay $33, but expects 9 months of downtime, a $40 per SF TI package, and a commission of 6% of total rent. While the space is dark you carry about $10 per SF a year of unrecovered NNN costs.

- **Renewal:** $30.00/SF, 5 years, $5/SF TI, no downtime
- **New tenant:** $33.00/SF, 5 years, $40/SF TI, 6% commission
- **Expected downtime:** 9 months
- **Carry cost while vacant:** $10/SF per year
- **Space:** 10,000 SF

**Q: Over the next five years, which path leaves you better off?**

- ✅ **A.** Renew — it nets about $62 per SF more over five years, roughly $620,000.
  - Renewal: $30 × 5 − $5 = $145 per SF. New tenant, same five-year window: rent for 4.25 years is $140.25, less $40.00 TI, $9.90 commission (6% × $33 × 5), and $7.50 of carry, for $82.85. The gap is about $62 per SF. The new lease runs nine months past the window, but that tail is worth about $25 per SF and does not close it. The $3 rent premium would need to be several times larger to pay for the downtime and capital.
- ◻️ **B.** Replace — $33 is 10% more rent and a higher value at sale.
  - Capitalizing the extra $30,000 of NOI at a 7% cap adds about $430,000 of value, which is less than the roughly $620,000 of extra cost and lost rent, and it assumes the new tenant shows up on schedule. The higher rent is real; it is just smaller than its price.
- ◻️ **C.** Indifferent — the extra $3 over five years pays back the difference.
  - The $3 premium earns $15 per SF over a full five years. The added TI alone is $35 per SF, before downtime, commission, and carry.
- ◻️ **D.** Replace only if the renewal tenant refuses $33.
  - Asking for more on renewal is reasonable, but making $33 the condition risks the same downtime and capital you were trying to avoid. The renewal is worth taking at $30.

**Takeaway:** Compare a renewal and a new lease on net cash over the same period, not on face rent. Downtime, TI, commissions, and carry usually make a renewal worth more than a modestly higher rent from a new tenant.

- Put both options on the same time window before comparing.
- Downtime costs twice: lost rent plus carried expenses.
- Work out the rent premium a new tenant must pay to break even, then ask whether the market supports it.

---

## Sensitivity

### 9. Which hurts more: 25 bps of cap rate or a 3% NOI miss?

- [ ] Review status
- Proposed id: `cap-vs-noi-sensitivity`
- *Situational · sensitivity · beginner · multifamily · acquisitions/portfolioMgmt*

You have underwritten an apartment building at $1,000,000 of NOI and a 5.0% cap rate, for a $20.0 million value. Your investment committee asks which of two downside cases worries you more: the cap rate ends up 25 bps higher, or NOI comes in 3% below plan.

- **Underwritten NOI:** $1,000,000
- **Underwritten cap rate:** 5.0%
- **Underwritten value:** $20,000,000
- **Case 1:** cap rate 5.25%, NOI unchanged
- **Case 2:** NOI down 3%, cap rate unchanged

**Q: Which case takes more off the value?**

- ✅ **A.** The 25 bps cap move — it costs about 4.8% of value against 3.0% for the NOI miss.
  - Case 1: $1,000,000 ÷ 5.25% = $19.05 million, down about $950,000. Case 2: $970,000 ÷ 5.0% = $19.4 million, down $600,000. At a 5% cap, 25 bps is one-twentieth of the cap rate, so it moves value by about 5%. It would take an NOI miss of nearly 5% to do the same damage.
- ◻️ **B.** The NOI miss — 3% is much bigger than 0.25%.
  - Compares the two numbers on different scales. The cap move is 25 bps on a base of 500 bps, which is a 5% change in the divisor, not a 0.25% change in value.
- ◻️ **C.** They are about the same.
  - They would be close at a higher cap rate: at an 8% cap, 25 bps costs about 3% of value. At a 5% cap the same 25 bps costs nearly 5%.
- ◻️ **D.** It cannot be compared without knowing the debt.
  - Leverage changes how much of the loss falls on equity, but the question is about property value, and value is NOI divided by cap rate regardless of financing.

**Takeaway:** A cap-rate move matters in proportion to the cap rate itself, so low-cap assets are the most exposed. As a quick rule, the percentage change in value is roughly the basis-point move divided by the cap rate.

- Value change ≈ −(cap move ÷ cap rate): 25 bps on 5% is about 5%.
- A percentage miss in NOI moves value by the same percentage.
- The lower the cap rate, the more the exit cap assumption drives the deal.

### 10. Which single miss does the most damage to development profit?

- [ ] Review status
- Proposed id: `development-profit-sensitivity`
- *Situational · sensitivity · intermediate · mixed · development/acquisitions*

A ground-up project has a $50 million total cost. At stabilization you underwrite $5.0 million of revenue, $1.75 million of largely fixed operating expenses, and $3.25 million of NOI, a 6.5% yield on cost. Valued at a 5.25% market cap rate, the project is worth about $61.9 million, an $11.9 million profit. Your partner asks which of three misses to worry about most.

- **Total cost:** $50,000,000
- **Stabilized revenue / expenses / NOI:** $5.0M / $1.75M / $3.25M
- **Yield on cost / market cap:** 6.5% / 5.25%
- **Underwritten profit:** about $11.9M
- **Miss 1:** costs run 10% over
- **Miss 2:** rents come in 10% below plan
- **Miss 3:** exit cap is 50 bps higher

**Q: Which miss cuts profit the most?**

- ✅ **A.** The 10% rent miss — profit falls about 80%, to roughly $2.4 million.
  - With expenses fixed, a 10% drop in revenue takes NOI from $3.25 million to $2.75 million, a 15% decline. Capitalized at 5.25% the value is $52.4 million, so profit is about $2.4 million and yield on cost falls to 5.5%, leaving only 25 bps of spread. The rent miss is magnified twice: once by fixed expenses, and again by the cap rate.
- ◻️ **B.** The 10% cost overrun — it comes straight out of profit.
  - It does, dollar for dollar: $5 million. Profit falls to about $6.9 million, a 42% decline. Painful, but a cost overrun is not multiplied by anything, which is why it is the smallest of the three.
- ◻️ **C.** The 50 bps cap expansion — exit pricing always dominates.
  - At a 5.75% cap the value is $56.5 million and profit is about $6.5 million, a 45% decline. Slightly worse than the cost overrun, but well short of the rent miss.
- ◻️ **D.** They are equivalent — each is roughly a 10% move.
  - A 10% move in each input produces very different outcomes because each one reaches profit through a different path. Profit is a thin margin between two large numbers, so the input that is multiplied the most does the most damage.

**Takeaway:** Development profit is the gap between value and cost, and revenue reaches it with the most leverage: fixed expenses turn a rent miss into a larger NOI miss, and the cap rate turns that into a larger value loss. Stress rents before anything else.

- Cost overruns hit profit one for one; revenue misses are capitalized.
- Fixed operating expenses make NOI fall faster than revenue.
- Track the spread between yield on cost and market cap rate; it is the margin of safety.
