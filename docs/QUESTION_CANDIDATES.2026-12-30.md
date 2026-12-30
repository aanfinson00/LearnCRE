# Question candidates: 2026-12-30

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

Also thin: hotel (1), retail (2), industrial (3), beginner level (4) and the development role (9). This batch has two hotel, two retail and two industrial drafts, five at beginner level, and two for development.

These counts will not move until drafts are approved: 110 earlier draft files sit on unmerged branches. I keyword-searched the October to December files for each topic and found no draft asking the same question.

## Drafts

### 1. Every tenant renewed, and vacancy still rose

- [ ] Approve
- `absorption` · office · beginner · roles `assetManagement`, `mortgageUw` · id `office-renewal-downsizing-vacancy`

A 200,000 SF office building is full. Tenants holding 120,000 SF have leases ending this year. All of them renew, but each takes 25% less space. What is the building's vacancy afterward?

- A. 0%. *Every tenant stayed, but they did not keep all of their space.*
- B. 25%. *Applies the cut to the whole building. Only 120,000 SF was up for renewal.*
- **C. 15%.** *120,000 × 25% = 30,000 SF empty, out of 200,000 SF.*
- D. 17.6%. *Divides the empty space by the 170,000 SF still leased instead of the whole building.*

**Takeaway:** A 100% renewal rate can hide lost income. Track the square feet that renewed, not the number of tenants.

### 2. How much must you lease just to stay even?

- [ ] Approve
- `absorption` · industrial · beginner · roles `assetManagement`, `portfolioMgmt` · id `annual-leasing-to-stay-even`

You own 1,000,000 SF of fully leased warehouses. Every lease runs five years, and the same amount of space expires each year. Tenants renew 70% of the space that expires. How much space must you lease to new tenants each year to stay full?

- A. 200,000 SF. *That is all the space expiring. Most of it renews.*
- **B. 60,000 SF.** *One-fifth of the space expires, or 200,000 SF. The 30% that leaves is 60,000 SF.*
- C. 140,000 SF. *That is the space that renews, not the space that leaves.*
- D. 300,000 SF. *Applies the 30% to every lease, but only one-fifth of them end each year.*

**Takeaway:** A full portfolio still needs new tenants every year. Compare that number with local demand before you assume it stays full.

### 3. Phase two opens before phase one is full

- [ ] Approve
- `absorption` · multifamily · intermediate · roles `development`, `mortgageUw` · id `phased-delivery-shared-pace`

You are building two 200-unit apartment phases on one site. Phase two opens six months after phase one. The site signs 20 leases a month in total, no matter how many buildings are open. How long after phase one opens will the full 400 units be 90% leased?

- A. 9 months. *Finds when phase one alone reaches 90%.*
- B. 15 months. *Gives phase two its own 20 leases a month, but the phases share the same renters.*
- C. 20 months. *Fills all 400 units instead of 90% of them.*
- **D. 18 months.** *90% of 400 is 360 units. 360 ÷ 20 = 18.*

**Takeaway:** A second phase adds units, not renters. If both phases draw on the same demand, model one leasing pace for the whole site.

### 4. The comp was a sale of a 40% stake

- [ ] Approve
- `comp-selection` · office · intermediate · roles `acquisitions`, `portfolioMgmt` · id `comp-partial-interest-sale`

An investor paid $12 million for a 40% ownership stake in an office building. The building has a $50 million loan, which stays in place, and earns $4.4 million of NOI. What cap rate does the sale imply for the whole building?

- **A. 5.5%.** *$12 million ÷ 40% = $30 million of equity. Add the $50 million loan for an $80 million value.*
- B. 14.7%. *Divides NOI by the $30 million of equity and leaves out the loan.*
- C. 7.1%. *Adds the loan to the $12 million paid, which covers only 40% of the equity.*
- D. 8.8%. *Divides NOI by the loan and ignores the equity.*

**Takeaway:** Scale a stake up to 100% of the equity, then add the debt. Also ask whether the buyer got any control, because a minority stake often sells at a discount.

### 5. The price included the business

- [ ] Approve
- `comp-selection` · retail · intermediate · roles `acquisitions`, `mortgageUw` · id `comp-includes-business-value`

A convenience store sold for $5.0 million. That price included the operating business, worth $1.2 million, and $300,000 of goods on the shelves. The building alone would rent for $227,500 a year, with the tenant paying all property costs. What cap rate should you take from the sale?

- A. 4.55%. *Uses the full price, including things that are not real estate.*
- B. 5.99%. *Removes the business but leaves the goods in the price.*
- **C. 6.5%.** *$5.0 million − $1.5 million = $3.5 million of real estate. $227,500 ÷ $3.5 million.*
- D. 4.84%. *Removes the goods but leaves the business in the price.*

**Takeaway:** Some properties sell with a business inside. Take out everything that is not real estate before you compare the cap rate.

### 6. The free parking isn't free

- [ ] Approve
- `lease-econ` · office · beginner · roles `assetManagement`, `acquisitions` · id `free-parking-effective-rent`

A tenant agrees to pay $30/SF a year for 20,000 SF, but only if it gets 50 parking spaces for free. You could rent those spaces to other people for $120 a month each. What is the lease really worth to you per SF each year?

- A. $30.00. *Ignores the parking income you give up.*
- **B. $26.40.** *50 × $120 × 12 = $72,000 a year, or $3.60/SF.*
- C. $29.70. *Subtracts only one month of parking income.*
- D. $33.60. *Adds the parking income, but the tenant is not paying it.*

**Takeaway:** Price every giveaway in dollars per SF. This one costs only what the spaces could really earn, so it costs nothing if they would sit empty.

### 7. Should the hotel rent out its restaurant?

- [ ] Approve
- `lease-econ` · hotel · intermediate · role `assetManagement` · id `hotel-restaurant-lease-vs-operate`

A hotel runs its own restaurant and makes $90,000 a year after all costs, including $45,000 of utilities. An outside operator offers to take it over and pay $10,000 a month in rent. The hotel would still pay the utilities. How does the hotel's yearly profit change?

- A. It rises by $30,000. *Compares the rent with today's profit and forgets the utilities.*
- B. It rises by $75,000. *That is the new income after utilities, before subtracting the $90,000 you give up.*
- C. It falls by $45,000. *Counts only the utilities and leaves out both the rent and today's profit.*
- **D. It falls by $15,000.** *$120,000 of rent − $45,000 of utilities = $75,000, compared with $90,000 today.*

**Takeaway:** Check which bills stay with you before comparing rent with profit. A steady rent check may still be worth a small drop if the restaurant's profit swings from year to year.

### 8. How many months of rent go to the broker?

- [ ] Approve
- `lease-econ` · industrial · beginner · roles `assetManagement`, `acquisitions` · id `leasing-commission-months-of-rent`

A tenant signs a five-year warehouse lease at a flat $500,000 a year. You owe the broker 6% of all the rent due over the lease. How many months of rent does it take to cover the fee?

- **A. 3.6 months.** *6% × $2.5 million = $150,000. One month of rent is about $41,667.*
- B. 0.7 months. *Takes 6% of one year of rent instead of all five.*
- C. 6 months. *Reads 6% as six months of rent.*
- D. 18 months. *Charges 6% for each of the five years, then applies the 30% total to all five years of rent.*

**Takeaway:** A percentage fee on a long lease adds up. The broker is often paid near the start, so plan for that cash before the rent arrives.

### 9. The price went up, but the loan didn't

- [ ] Approve
- `sensitivity` · retail · beginner · roles `acquisitions`, `mortgageUw` · id `price-increase-fixed-loan-equity`

You plan to buy a shopping center for $20 million with a $13 million loan. To win the deal, you raise your price by 5%. The lender will not lend any more. How much more of your own money do you need, compared with your original plan?

- A. 5% more. *That is the change in price. The loan does not grow with it.*
- B. 1.75% more. *Takes your 35% share of the increase, but you pay for all of it.*
- **C. About 14% more.** *You go from $7 million to $8 million. $1 million ÷ $7 million.*
- D. About 8% more. *Divides the extra $1 million by the loan instead of your own cash.*

**Takeaway:** When the loan is capped, you pay for every extra dollar of price. A small raise in the bid can be a large raise in the check you write.

### 10. Steel prices jump 25%

- [ ] Approve
- `sensitivity` · hotel · intermediate · roles `development`, `mortgageUw` · id `steel-price-total-cost-impact`

A new hotel is budgeted at $20 million in total, including $15 million of construction. Steel is 12% of the construction cost. If steel prices rise 25% and nothing else changes, how much does the total budget rise?

- A. 25%. *Treats the whole budget as if it were steel.*
- **B. 2.25%.** *Steel is $1.8 million. A 25% rise adds $450,000, and $450,000 ÷ $20 million = 2.25%.*
- C. 3%. *That is the rise in construction cost, not in the total budget.*
- D. 9%. *That is steel's share of the total budget, not the increase.*

**Takeaway:** Multiply a price jump by that item's share of the total. Even so, $450,000 could use up much of a small contingency fund.
