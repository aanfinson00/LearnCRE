# Question candidates: 2026-12-25

Ten draft questions for the thinnest areas of the bank. **All are pending review; none are in the live app.** Tick a box to approve.

## Where the bank is thin

Counts are the 71 situational cases in the live app. "Live" stands in for "approved": the app's own approve/reject records are in the `learncre` database, which is paused.

| Category | Live | Drafts here |
|---|---|---|
| Absorption | 1 | 3 |
| Comp selection | 2 | 2 |
| Lease economics | 2 | 3 |
| Sensitivity | 2 | 2 |
| *For comparison: deal process* | 21 | 0 |

Also thin: hotel (1), retail (2), industrial (3) and beginner level (4). The drafts lean toward those.

I searched the earlier unmerged batches for each topic and dropped ideas they already covered.

## Drafts

### 1. Student housing has one move-in day

- [ ] Approve
- `absorption` · multifamily · intermediate · roles `development`, `mortgageUw` · id `student-housing-single-move-in`

A new 500-bed student housing property opens August 1, when nearly all student leases in town begin. On March 1 it has 275 signed leases and is adding 30 a month. The budget assumes 95% occupancy. If the pace holds, what occupancy should you plan on for the first school year?

- A. 95%, just two months late. *At 30 a month you would reach 475 beds in October, but by then most students have signed elsewhere.*
- B. 55%. *Counts only the leases signed by March 1.*
- **C. About 85%.** *275 + (5 months × 30) = 425 of 500 beds. Few students move mid-year, so the August figure largely sticks.*
- D. 100%, because students have to live somewhere. *They have other choices, including dorms and older rentals.*

**Takeaway:** An ordinary apartment building can catch up a month at a time. Student housing that misses its move-in date usually waits a year.

### 2. A coworking company leased the space. Who is using it?

- [ ] Approve
- `absorption` · office · intermediate · roles `acquisitions`, `portfolioMgmt` · id `coworking-absorption-quality`

An office market reports 300,000 SF of net absorption this year. Of that, 120,000 SF is a coworking company that opened new locations and has filled half of its desks. The rest went to ordinary tenants that fully use their space. About how much of the absorption is backed by businesses using the space today?

- A. 300,000 SF. *That is space leased. Half of the coworking space has no user yet.*
- **B. 240,000 SF.** *180,000 SF of ordinary tenants + half of 120,000 SF.*
- C. 180,000 SF. *Removes all the coworking space, but half of its desks have paying members.*
- D. 60,000 SF. *Counts only the filled coworking space and drops the ordinary tenants.*

**Takeaway:** A coworking lease is partly a bet on future demand. If the desks stay empty, that space can come back to the market.

### 3. No new hotels are coming, but there is new supply

- [ ] Approve
- `absorption` · hotel · advanced · roles `acquisitions`, `development` · id `hotel-short-term-rental-supply`

A town has 1,000 hotel rooms, and 700 are filled on an average night. Next year, travelers will need 60 more rooms a night. No hotels are being built, but the town has approved 80 one-bedroom short-term rentals, expected to be 50% occupied. Assume each occupied rental takes one room-night from the hotels. What will hotel occupancy be?

- A. 76%. *Adds the 60 rooms of demand and ignores the rentals.*
- B. About 70%. *Adds the 80 rentals to the hotel room count. They take guests, but they aren't hotel rooms.*
- C. 68%. *Assumes the rentals are full every night.*
- **D. 72%.** *The rentals take 80 × 50% = 40 rooms a night. 700 + 60 − 40 = 720 of 1,000.*

**Takeaway:** A hotel construction list doesn't show every competitor. Check short-term rental permits before giving hotels all the demand growth.

### 4. The tenant bought its own building

- [ ] Approve
- `comp-selection` · retail · intermediate · roles `acquisitions`, `mortgageUw` · id `comp-tenant-purchase-option`

You are valuing a single-tenant store. Four recent sales of similar stores were at cap rates near 6.5%. A fifth sold for $6.0M on $480,000 of NOI, an 8.0% cap rate. The buyer was the store's tenant, using a right to buy at a fixed price that was written into its lease ten years ago. How should you treat the fifth sale?

- **A. Leave it out.** *The price was set ten years ago, so it says nothing about what buyers pay today. At 6.5%, the same NOI would be worth about $7.4M.*
- B. Average it in, for a cap rate of about 6.8%. *This lets a ten-year-old price pull down today's value.*
- C. Give it the most weight, because the tenant knows the building best. *The tenant's knowledge didn't set the price. The old lease did.*
- D. Use it as a sign that cap rates are rising. *The other four sales show no such move.*

**Takeaway:** The closing date tells you when a sale was recorded, not when its price was set. Ask how the price was agreed before using the comp.

### 5. The building next door charges $200 more

- [ ] Approve
- `comp-selection` · multifamily · beginner · roles `assetManagement`, `acquisitions` · id `rent-comp-utilities-included`

Your apartments rent for $1,500 a month, and residents pay their own utilities. A nearly identical building next door charges $1,700 with utilities included. Utilities run about $150 a month per apartment. How far is your rent below the comp?

- A. $200. *Compares a rent without utilities to one that includes them.*
- **B. $50.** *$1,700 − $150 = $1,550 for the apartment alone, against your $1,500.*
- C. $350. *Adds the utilities to the comp's rent instead of taking them out.*
- D. You are $150 above it. *Subtracts the utilities but forgets the $200 gap you started with.*

**Takeaway:** Compare what the resident pays in total for the same package. Strip out utilities, parking or furniture before calling a rent below market.

### 6. How big should the tenant's guarantee be?

- [ ] Approve
- `lease-econ` · office · intermediate · roles `assetManagement`, `mortgageUw` · id `letter-of-credit-sizing`

A startup wants to lease your office space for $25,000 a month. You would spend $400,000 building out the space and $100,000 on the broker's commission. If the startup fails, finding a new tenant takes about eight months, and the build-out would have no value to the next tenant. You want a letter of credit, a bank's promise to pay you if the tenant defaults. How large must it be to cover a failure right after move-in?

- A. $75,000. *Three months' rent is a common starting point, but it ignores the money you spend up front.*
- B. $200,000. *Covers eight months of lost rent only.*
- C. $500,000. *Covers your up-front spending but no lost rent.*
- **D. $700,000.** *$400,000 + $100,000 + (8 × $25,000).*

**Takeaway:** Size the security to what you could lose, not to a set number of months. As the tenant pays rent and your up-front cost is recovered, the amount can step down.

### 7. A solar company wants to rent your roof

- [ ] Approve
- `lease-econ` · industrial · intermediate · role `assetManagement` · id `solar-roof-lease-net-income`

A solar company offers $40,000 a year for 20 years to put panels on your warehouse roof. The roof will need replacing once during that time. The draft lease makes you pay $250,000 to remove and reinstall the panels when it does. Ignoring the timing of payments, what is the offer worth per year?

- **A. $27,500.** *($40,000 × 20 − $250,000) ÷ 20.*
- B. $40,000. *Ignores the cost of moving the panels.*
- C. $15,000. *Spreads the $250,000 over 10 years instead of 20.*
- D. $52,500. *Adds the cost of moving the panels instead of subtracting it.*

**Takeaway:** Roof income comes with roof obligations. Replace an aging roof before the panels go up, or make the solar company pay to move them.

### 8. An airline wants 30 rooms every night

- [ ] Approve
- `lease-econ` · hotel · advanced · roles `assetManagement`, `acquisitions` · id `hotel-airline-contract-displacement`

An airline offers your hotel a one-year contract: 30 rooms for its crews all 365 nights at $100 a room. On 100 nights a year you would sell out anyway, and those 30 rooms would have gone for $180. On the other 265 nights they would sit empty. Each occupied room costs you $30 a night to service. How much does the contract add to annual profit?

- A. About $1,095,000. *That is the contract's total revenue, before costs and lost guests.*
- B. About $767,000. *Subtracts the service cost but ignores the $180 guests you turn away.*
- **C. About $317,000.** *265 nights × 30 rooms × $70 = $556,500 gained. 100 nights × 30 rooms × $80 = $240,000 lost.*
- D. It loses money, because $100 is below your $180 rate. *True on sold-out nights, but on most nights the rooms would earn nothing.*

**Takeaway:** Judge a discounted contract night by night. It adds profit when rooms would be empty and costs you when they would have sold for more.

### 9. The average covers the loan. Does the building?

- [ ] Approve
- `sensitivity` · industrial · advanced · roles `mortgageUw`, `acquisitions` · id `single-tenant-average-hides-default`

A warehouse has one tenant and earns $1.0M of NOI. The lease ends this year. There is a 70% chance the tenant renews on the same terms and a 30% chance it leaves and the building earns nothing next year. The loan payment is $600,000 a year. A colleague models next year's NOI at $700,000, which covers the loan 1.17 times. What is the chance that next year's NOI falls short of the loan payment?

- A. Zero, because coverage is 1.17 times. *The $700,000 is an average. The building will earn either $1.0M or nothing.*
- **B. 30%.** *If the tenant leaves, there is no income to pay the $600,000.*
- C. 17%. *That is the cushion in the averaged case, not a probability.*
- D. 70%. *That is the chance the tenant stays, when NOI covers the loan about 1.67 times.*

**Takeaway:** Averages work for many small tenants. With one tenant, model each outcome separately and make sure you can fund the bad one.

### 10. Vacancy doubles. What happens to NOI?

- [ ] Approve
- `sensitivity` · mixed · beginner · roles `acquisitions`, `assetManagement` · id `vacancy-doubling-noi-impact`

A fully leased building would collect $2.0M a year in rent. Vacancy is 5%, and expenses are $800,000 whether or not space is leased. If vacancy doubles to 10%, how much does NOI fall?

- A. By half, because vacancy doubled. *Vacancy doubled, but from a small base. Most of the rent is still coming in.*
- B. By 5%. *That is the change in the vacancy rate, not in NOI.*
- C. By about 5.3%. *That is the fall in rent collected: $1.9M to $1.8M.*
- **D. By about 9.1%.** *NOI goes from $1.1M to $1.0M. The full $100,000 comes out of a smaller number.*

**Takeaway:** Fixed expenses magnify a rent loss. Always carry a vacancy change all the way down to NOI before judging it.
