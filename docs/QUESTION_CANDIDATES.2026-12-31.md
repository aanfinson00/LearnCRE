# Question candidates: 2026-12-31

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

Also thin: hotel (1), retail (2), industrial (3), beginner level (4) and the development role (9). This batch has two hotel, two retail and three industrial drafts, four at beginner level, and four for development.

These counts will not move until drafts are approved: more than 100 earlier draft files sit on unmerged branches. I keyword-searched those files for each topic and dropped three ideas that repeated earlier drafts.

## Drafts

### 1. How many tours does it take?

- [ ] Approve
- `absorption` · multifamily · beginner · roles `development`, `assetManagement` · id `tours-needed-for-move-ins`

Your new apartment building needs 24 move-ins a month to stay on schedule. Of the people who tour, 30% apply. Of those who apply, 80% are approved and move in. How many tours do you need each month?

- A. 80. *Counts applications only. One in five applicants never moves in.*
- B. 30. *That is how many applications you need, not how many tours.*
- **C. 100.** *100 tours × 30% = 30 applications. 30 × 80% = 24 move-ins.*
- D. 22. *Adds the two rates to get 110%. They have to be multiplied.*

**Takeaway:** Work backward from move-ins to tours. If the building gets only 60 tours a month, the schedule is already in trouble.

### 2. The market has 1.2 million SF of demand. Or does it?

- [ ] Approve
- `absorption` · industrial · intermediate · roles `development`, `acquisitions` · id `tenant-demand-double-counted`

Brokers say companies are looking for 1.2 million SF of warehouse space in your market. One 300,000 SF search is on the list twice, because two brokers reported it. Another 500,000 SF is from local companies that would move out of the same amount of space nearby. If every company on the list signs a lease, how much does occupied space in the market grow?

- A. 1,200,000 SF. *Takes the list at face value.*
- **B. 400,000 SF.** *1,200,000 − 300,000 counted twice − 500,000 that only changes buildings.*
- C. 900,000 SF. *Removes the duplicate but still counts local moves as growth.*
- D. 700,000 SF. *Removes the local moves but still counts one search twice.*

**Takeaway:** Ask who is on the list and what space they would leave behind. Local movers can still fill your building, but they empty someone else's.

### 3. A new convention center is opening

- [ ] Approve
- `absorption` · hotel · intermediate · roles `development`, `acquisitions` · id `convention-center-fair-share`

A new convention center should bring 36,500 more hotel room-nights a year to a city with 2,000 hotel rooms. One room-night is one room sold for one night. Your hotel has 200 of those rooms and wins its proportional share. By how many percentage points does your yearly occupancy rise?

- A. 50 points. *Gives your hotel every new room-night in the city.*
- B. 10 points. *That is your share of the city's rooms, not your gain in occupancy.*
- C. 0.5 points. *Divides your share by the whole city's rooms instead of your own.*
- **D. 5 points.** *10% of 36,500 is 3,650 room-nights. Your hotel has 200 × 365 = 73,000 to sell.*

**Takeaway:** Turn a demand headline into your own share before you underwrite it. Then check the calendar, because events on nights you already sell out add no occupancy.

### 4. The comp was empty when it sold

- [ ] Approve
- `comp-selection` · industrial · intermediate · roles `acquisitions`, `mortgageUw` · id `comp-sold-vacant-leased-equivalent`

You are valuing a fully leased warehouse. A nearly identical one sold for $90/SF, but it was empty. Its buyer expected to spend $9/SF on commissions and build-out, and to lose $8/SF in rent and running costs before a tenant started paying. What price for a leased building does that sale point to?

- **A. About $107/SF.** *$90 + $9 + $8. That is the buyer's full cost to reach a leased building.*
- B. $90/SF. *Compares an empty building with a leased one as if they were the same.*
- C. $99/SF. *Adds the leasing costs but leaves out the months without rent.*
- D. $73/SF. *Adjusts the wrong way. Your building is worth more because it is already leased.*

**Takeaway:** Bring an empty comp up to leased condition before you compare it. Treat the result as a low estimate, since buyers usually want a profit for taking the leasing risk.

### 5. Three rents, three ways to quote them

- [ ] Approve
- `comp-selection` · retail · beginner · roles `acquisitions`, `assetManagement` · id `rent-comps-monthly-vs-annual`

You collect rents for three similar shops. Shop 1 pays $2.50/SF a month. Shop 2 pays $27/SF a year. Shop 3 is 1,000 SF and pays $2,400 a month in total. In all three, tenants pay the same share of property costs. Which shop pays the highest rent per SF?

- A. Shop 2. *It has the biggest per-SF number, but that number covers a whole year.*
- B. Shop 3. *Its rent is $2,400 × 12 ÷ 1,000 SF = $28.80/SF a year, which is second.*
- **C. Shop 1.** *$2.50 × 12 = $30/SF a year.*
- D. They all pay about the same. *The gap from lowest to highest is $3/SF, or about 11%.*

**Takeaway:** Put every rent on the same basis before you compare. Some markets quote rent by the month and others by the year.

### 6. The tenant wants the right to buy your building

- [ ] Approve
- `lease-econ` · industrial · intermediate · roles `assetManagement`, `portfolioMgmt` · id `tenant-fixed-price-purchase-option`

A tenant offers $200,000 a year of extra rent for three years. In return, it can buy your building at the end for a fixed $10.0 million. Suppose the building is worth $11.5 million by then and the tenant buys it. Ignoring the timing of the payments, how did you do compared with no deal?

- A. $600,000 ahead. *Counts the extra rent but not the discount on the sale.*
- **B. $900,000 behind.** *You collected $600,000 extra and sold for $1.5 million less than the building was worth.*
- C. $1,500,000 behind. *Counts the discount but not the extra rent.*
- D. $1,300,000 behind. *Counts only one year of extra rent.*

**Takeaway:** A fixed-price option gives the tenant the gains and leaves you the losses. If the value falls, the tenant simply won't buy. Ask for a price set by appraisal at the time of sale.

### 7. Should you let a pop-up shop in?

- [ ] Approve
- `lease-econ` · retail · intermediate · role `assetManagement` · id `pop-up-shop-net-income`

A pop-up shop will pay $4,000 a month for an empty store for three months. You would pay $800 a month in extra utilities and $2,000 for cleanup afterward. It would also delay your next long-term tenant by one month, and that tenant pays $7,000 a month. How much better off are you by the time the long-term tenant moves in?

- A. $12,000. *That is the rent before any costs.*
- B. $7,600. *Subtracts the utilities and cleanup but not the lost month of long-term rent.*
- C. $2,600. *Leaves out the cleanup.*
- **D. $600.** *$12,000 − $2,400 of utilities − $2,000 of cleanup − $7,000 of lost rent.*

**Takeaway:** Short-term rent is only a win if it does not slow down the long-term lease. Ask for the right to end the pop-up early when a permanent tenant signs.

### 8. The tenant didn't spend its whole allowance

- [ ] Approve
- `lease-econ` · office · beginner · roles `assetManagement`, `acquisitions` · id `unspent-build-out-allowance`

You agree to pay up to $50/SF to build out a 10,000 SF office. The work costs only $38/SF. The lease lets the tenant take half of any unspent money as free rent. What does the deal cost you in total?

- **A. $440,000.** *$380,000 of work, plus half of the $120,000 left over.*
- B. $380,000. *Counts the work but forgets the free rent.*
- C. $500,000. *That is the most you could pay. You keep half of the savings.*
- D. $320,000. *Subtracts the free rent. It is a cost to you, not a saving.*

**Takeaway:** Read what happens to unspent allowance money. If the lease says nothing about it, settle the point before you sign.

### 9. The beach hotel opens three months late

- [ ] Approve
- `sensitivity` · hotel · intermediate · roles `development`, `mortgageUw` · id `seasonal-hotel-late-opening`

A new beach hotel is expected to earn $3.0 million a year of NOI, with 60% of it in June, July and August. It was due to open on June 1 but opens on September 1. Assume it would have earned its normal NOI from the first day. How much NOI does the delay cost?

- A. $750,000. *Spreads the year's NOI evenly over 12 months.*
- B. $450,000. *Takes 60% of an average three months instead of 60% of the year.*
- **C. $1,800,000.** *60% × $3.0 million. The hotel misses its entire summer.*
- D. $3,000,000. *The hotel still earns the other 40% from September through May.*

**Takeaway:** For a seasonal property, when the delay falls matters as much as how long it lasts. Test a late opening against the actual calendar.

### 10. More residents stop paying

- [ ] Approve
- `sensitivity` · multifamily · beginner · roles `assetManagement`, `mortgageUw` · id `unpaid-rent-noi-impact`

An apartment building bills $4.0 million of rent a year. Today 1% goes unpaid, and NOI is $2.0 million after that loss. If unpaid rent rises to 4% and costs stay the same, how much does NOI fall?

- A. 3%. *That is the drop as a share of rent billed. NOI is only half as big.*
- **B. 6%.** *Unpaid rent goes from $40,000 to $160,000. The extra $120,000 ÷ $2.0 million = 6%.*
- C. 8%. *Uses the full $160,000, but $40,000 of it is already in today's NOI.*
- D. 2%. *Uses today's $40,000 loss instead of the increase.*

**Takeaway:** Costs do not shrink when residents stop paying, so every lost dollar comes straight out of NOI. Check rent collected, not just how many units are full.
