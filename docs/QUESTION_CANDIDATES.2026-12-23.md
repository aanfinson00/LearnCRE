# Question candidates: 2026-12-23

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

Earlier unmerged batches keep returning to the same ideas: gross vs. net absorption, free rent vs. face rent, renew vs. re-lease, dark anchors, 50 bps of cap rate vs. 5% of NOI, and hotel revenue down 10%. These ten avoid them.

## Drafts

### 1. Are there enough new jobs to fill the new apartments?

- [ ] Approve
- `absorption` · multifamily · intermediate · roles `acquisitions`, `development` · id `jobs-to-apartment-demand`

A metro has 40,000 apartments at 5% vacancy. Employers are expected to add 4,000 jobs next year, and the metro has historically filled one apartment for every five jobs added. Developers will deliver 2,300 new apartments over the same year. Roughly where does vacancy end up?

- A. About 3.5%. *Counts only the unfilled new units (1,500) and forgets the 2,000 apartments that are vacant today.*
- B. About 4.7%. *Assumes every new unit fills, which would take 11,500 jobs.*
- **C. About 8.3%.** *4,000 ÷ 5 = 800 apartments of demand. Vacant units: 2,000 + 2,300 − 800 = 3,500, on a base of 42,300.*
- D. About 8.8%. *Right number of vacant units, but divided by the old 40,000 base.*

**Takeaway:** Turn job growth into units before comparing it with supply. "4,000 new jobs" sounds larger than "2,300 new units" but supports only about a third of them.

### 2. Is there room for a second grocer?

- [ ] Approve
- `absorption` · retail · intermediate · roles `development`, `acquisitions` · id `retail-demand-gap`

You want to build a 45,000 SF grocery store. The trade area has 20,000 households that each spend $6,000 a year on groceries. Existing stores total 160,000 SF and sell $600/SF. Your grocer needs $600/SF to sign. Assuming existing stores draw only on this trade area, what does the unmet demand tell you?

- A. There is room: households spend $120M and the new store needs only $27M. *Ignores the $96M existing stores already capture.*
- **B. It falls short: the $24M of unmet demand supports about $533/SF, so the store must win about $3M from competitors.** *$120M of spending − $96M of existing sales = $24M. The store needs 45,000 × $600 = $27M.*
- C. There is no room: existing stores already meet all the demand. *Existing sales are $96M against $120M of spending, so $24M is going elsewhere.*
- D. You can't tell without the market's retail vacancy rate. *Vacancy describes space. This question is about spending, and the data given answers it.*

**Takeaway:** Retail demand is measured in dollars first and square feet second. The gap between spending and existing sales shows how much a new store must take from competitors.

### 3. The new building leased fast, from your other building

- [ ] Approve
- `absorption` · industrial · beginner · roles `portfolioMgmt`, `development` · id `portfolio-cannibalized-leasing`

Your fund opens a new warehouse and quickly leases 100,000 SF at $9.00/SF a year. The tenant is moving out of 100,000 SF it rents at $7.00/SF in an older building your fund also owns. Until that older space is re-leased, how much annual rent has the fund gained?

- **A. $200,000.** *$900,000 of new rent − $700,000 of lost rent.*
- B. $900,000. *True for the new building alone. The fund also lost a tenant.*
- C. $1,600,000. *Adds the two rents, as if the tenant were paying for both spaces.*
- D. $0, because the tenant only moved. *Occupied space did not change, but the rent per SF went up by $2.00.*

**Takeaway:** Ask where each new tenant is coming from. A fast lease-up that empties a sister building is mostly a transfer, and the fund now has space to refill.

### 4. The comp doesn't pay full property taxes

- [ ] Approve
- `comp-selection` · multifamily · advanced · roles `acquisitions`, `mortgageUw` · id `comp-tax-abatement-adjustment`

A nearby apartment building sold for $50.0M on $3.0M of NOI, a 6.0% cap rate. Its NOI includes $600,000 a year of property tax savings that end two years after the sale. Your building pays full taxes. Ignoring discounting, which cap rate from this sale applies to your building?

- A. 6.0%, because it is the actual price over the actual NOI. *Treats two years of tax savings as permanent income, which would underprice your building.*
- B. 7.2%, after adding the tax savings to NOI. *Wrong direction. The savings are already in the $3.0M.*
- C. None: a tax-abated sale can't be used as a comp. *The savings have a known amount and end date, so you can adjust for them.*
- **D. About 4.9%.** *Fully taxed NOI is $3.0M − $0.6M = $2.4M. Two years of savings are worth $1.2M, so the buyer paid $48.8M for the ongoing income. $2.4M ÷ $48.8M = 4.9%.*

**Takeaway:** Split temporary income out of both the NOI and the price before reading a cap rate from a comp.

### 5. The comp has more office space than your warehouse

- [ ] Approve
- `comp-selection` · industrial · intermediate · role `acquisitions` · id `comp-office-finish-adjustment`

A 100,000 SF warehouse sold for $140/SF. Offices fill 30% of it. Your 100,000 SF warehouse is 5% office and otherwise the same. Buyers in this market pay about $60 more per SF for office space than for plain warehouse space. What price does the comp suggest for your building?

- A. $122/SF. *Removes all of the comp's office value ($18/SF) and gives your building no credit for its own 5%.*
- **B. $125/SF.** *The gap is 25% of the building. 25% × $60 = $15/SF, and $140 − $15 = $125.*
- C. $140/SF, because the buildings are the same size. *Same size, but the comp's price includes 25,000 SF more office space than yours has.*
- D. $155/SF. *Adjusts the wrong way. The comp has the better finish, so its price comes down.*

**Takeaway:** Adjust the comp toward your building, and only for the difference between them. If the comp is better, subtract.

### 6. "Four months free": free of what?

- [ ] Approve
- `lease-econ` · industrial · beginner · roles `assetManagement`, `acquisitions` · id `base-vs-gross-free-rent`

A tenant is leasing 100,000 SF at $9.00/SF base rent plus $3.00/SF for taxes, insurance and maintenance, both annual. You agreed to "four months free." The tenant's draft waives all charges for those months. You meant base rent only. How much more does the tenant's version cost you?

- A. Nothing: four months is four months. *The length matches, but the amount waived each month does not.*
- B. $300,000. *That is the base rent waived under either version: $900,000 × 4/12.*
- **C. $100,000.** *The $3.00/SF of expenses is the only difference: $300,000 × 4/12.*
- D. $400,000. *That is the full cost of the tenant's version, not the difference between the two.*

**Takeaway:** Always write down which charges are free. If expenses are waived too, the landlord still pays those bills.

### 7. Your tenant is subleasing at a profit

- [ ] Approve
- `lease-econ` · office · intermediate · role `assetManagement` · id `sublease-profit-split`

Your tenant pays $30/SF a year for 20,000 SF with three years left. It subleases all of the space for the full three years at $35/SF, and spends $100,000 on commissions and build-out to do it. Your lease gives you 50% of sublease profits after the tenant recovers its costs. What is your total share over the three years?

- A. $150,000. *Splits the $300,000 rent spread before the tenant recovers its costs.*
- B. $50,000. *Half of one year's $100,000 spread, not three years after costs.*
- C. $1,000,000. *Splits all the sublease rent left after costs. Profit is only the amount above the rent the tenant pays you.*
- **D. $100,000.** *Rent spread: $5 × 20,000 × 3 = $300,000. Less $100,000 of costs = $200,000. Half is $100,000.*

**Takeaway:** How the lease defines "profit" matters as much as the percentage. Check which costs come out first and how quickly.

### 8. Billing residents for utilities

- [ ] Approve
- `lease-econ` · multifamily · beginner · roles `assetManagement`, `acquisitions` · id `utility-billback-income`

You own a 200-unit apartment building that is 94% occupied. You pay utilities of $150 per unit per month on every unit. A new program will bill each occupied unit for 80% of that cost. If rents, occupancy and utility use don't change, how much does annual NOI rise once every lease includes the charge?

- **A. About $271,000.** *188 occupied units × $120 × 12 = $270,720.*
- B. $288,000. *Bills all 200 units. Nobody pays the bill for a vacant one.*
- C. About $338,000. *Bills occupied units for the full cost instead of 80%.*
- D. $360,000. *That is your entire utility bill, not the part you recover.*

**Takeaway:** Bill-back income depends on occupancy and the recovery rate. Then test the "rents don't change" assumption: residents compare total monthly cost, not just rent.

### 9. How fast must income grow just to stand still?

- [ ] Approve
- `sensitivity` · office · intermediate · roles `acquisitions`, `mortgageUw` · id `breakeven-income-growth`

An office building collects $2.0M a year and spends $900,000 on operating expenses. All leases are full-service gross, with no expense pass-throughs. Expenses are expected to rise 5% next year. How much must income grow to keep NOI flat?

- A. 0%: NOI stays flat if income does. *Expenses rise $45,000, so NOI would fall by the same amount.*
- **B. 2.25%.** *Expenses rise $900,000 × 5% = $45,000. $45,000 ÷ $2.0M = 2.25%.*
- C. About 4.1%. *Divides the $45,000 by NOI ($1.1M). The question asks for growth in income.*
- D. 5%, to match expense growth. *That would grow NOI by 5% too. Income is the larger base, so it needs less.*

**Takeaway:** Break-even income growth = expense growth × expense ratio. Here that is 5% × 45%. Rent growth below that level shrinks NOI.

### 10. What rate increase pays for the staff raise?

- [ ] Approve
- `sensitivity` · hotel · advanced · roles `assetManagement`, `acquisitions` · id `hotel-wage-increase-adr-offset`

A hotel sells 45,000 room-nights a year at a $200 average rate. Payroll is $3.6M and is about to rise 6%. Brand, management and booking fees take 10% of every extra dollar of room revenue. If the number of room-nights sold holds, how much must the average rate rise to keep NOI flat?

- A. $4.80. *Covers the $216,000 raise but forgets the 10% in fees on the added revenue.*
- B. $12.00, to match the 6% raise. *Applies 6% to the room rate. Payroll is much smaller than room revenue, so the rate needs to rise less.*
- **C. About $5.33.** *Raise: $3.6M × 6% = $216,000. Revenue needed: $216,000 ÷ 90% = $240,000. $240,000 ÷ 45,000 = $5.33.*
- D. About $4.32. *Takes 10% off the $4.80 instead of dividing by 90%. Fees mean you need more revenue, not less.*

**Takeaway:** Turn a cost shock into dollars per room-night sold, then gross it up for fees. After that, ask whether guests will pay it: this answer assumes no lost bookings.
