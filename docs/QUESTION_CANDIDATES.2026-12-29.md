# Question candidates: 2026-12-29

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

Also thin: hotel (1), retail (2), industrial (3), beginner level (4) and the development role (9). This batch has two hotel, three retail and three industrial drafts, four at beginner level, and three for development.

I keyword-searched the earlier unmerged batches for each topic and found no draft asking the same question.

## Drafts

### 1. How many guests have to check in each day?

- [ ] Approve
- `absorption` · hotel · beginner · roles `assetManagement`, `acquisitions` · id `hotel-length-of-stay-checkins`

A 120-room extended-stay hotel wants 90% of its rooms filled every night. Its average guest stays 4.5 nights. About how many new check-ins does it need per day?

- A. 108. *That is the number of rooms filled. Most of those guests arrived on an earlier day.*
- **B. 24.** *108 filled rooms ÷ 4.5 nights per stay.*
- C. 27. *Divides all 120 rooms by 4.5, which would fill the hotel completely.*
- D. 20. *Divides the 90% by 4.5 and never uses the room count.*

**Takeaway:** Longer stays mean fewer new guests to find. If the average stay fell to 3 nights, this hotel would need 36 check-ins a day to stay just as full.

### 2. How long will the land last?

- [ ] Approve
- `absorption` · industrial · intermediate · roles `development`, `acquisitions` · id `industrial-park-land-absorption`

You own 150 buildable acres in an industrial park. Tenants there take 871,200 SF of new one-story buildings a year, and you expect to win all of that demand. Each building covers 40% of its lot. An acre is 43,560 SF. How many years until the land is used up?

- A. 7.5 years. *Assumes buildings cover the whole lot, leaving no room for trucks, parking or drainage.*
- B. 4.5 years. *Uses the 60% of the lot that stays open instead of the 40% that is built on.*
- **C. 3 years.** *Each acre holds 17,424 SF of building. 871,200 ÷ 17,424 = 50 acres a year.*
- D. 18.75 years. *Multiplies the land needed by 40% when it should divide.*

**Takeaway:** Convert building demand into land demand before estimating a sellout. At 40% coverage, every SF of building uses 2.5 SF of land.

### 3. A full building still has empty units

- [ ] Approve
- `absorption` · multifamily · intermediate · roles `assetManagement`, `mortgageUw` · id `apartment-turn-days-vacancy`

A 240-unit building re-rents every unit that comes open. Half of its units change tenants each year, and each one sits empty for 36 days in between. What average vacancy does that turnover cause by itself?

- **A. About 5%.** *120 move-outs × 36 days = 4,320 empty days, out of 87,600 unit-days a year.*
- B. About 10%. *36 ÷ 365, which assumes every unit turns over each year.*
- C. About 12%. *About 12 units are empty on an average day, but that is a count, not a percentage.*
- D. 0%, because every unit gets re-rented. *Each unit still earns nothing for 36 days.*

**Takeaway:** Vacancy comes from how often units turn over and how long each one sits empty. Cutting the gap to 18 days would halve this vacancy without signing one extra lease.

### 4. The comp counts its mezzanine as floor space

- [ ] Approve
- `comp-selection` · industrial · intermediate · roles `acquisitions`, `mortgageUw` · id `warehouse-comp-mezzanine-area`

A warehouse sold for $15.0 million and is listed at 150,000 SF, or $100/SF. But 30,000 SF of that is a storage mezzanine, a raised platform above the main floor. Buyers here pay about $20/SF for mezzanine space. Your warehouse is 120,000 SF, all on the ground floor. What price per SF should you take from this sale?

- A. $100/SF. *Treats mezzanine space as if it were worth the same as the main floor.*
- B. $125/SF. *Removes the mezzanine's area but leaves its value in the price.*
- C. $96/SF. *Removes the mezzanine's value but leaves its area in the total.*
- **D. $120/SF.** *The mezzanine is worth $600,000. That leaves $14.4 million ÷ 120,000 SF.*

**Takeaway:** Check what a comp counts as square feet. Two buildings can both be "150,000 SF" and hold very different amounts of main-floor space.

### 5. The buyer paid the seller's tax

- [ ] Approve
- `comp-selection` · retail · intermediate · roles `acquisitions`, `mortgageUw` · id `comp-buyer-paid-transfer-tax`

A strip center sold for a recorded price of $10.0 million with NOI of $612,000. In this market the seller normally pays the 2% transfer tax, but here the buyer agreed to pay it. What cap rate should you compare with other local sales?

- A. 6.12%. *Uses the recorded price and misses the extra $200,000 the buyer paid.*
- **B. 6.0%.** *The buyer's real price was $10.2 million. $612,000 ÷ $10.2 million.*
- C. 6.24%. *Subtracts the tax from the price instead of adding it.*
- D. 8.12%. *Adds the 2% tax to the cap rate. The tax changes the price, not the yield directly.*

**Takeaway:** A recorded price shows only part of the deal. When a buyer covers a cost the seller usually pays, add it to the price before comparing.

### 6. The wedding party didn't fill its rooms

- [ ] Approve
- `lease-econ` · hotel · intermediate · role `assetManagement` · id `hotel-group-attrition-fee`

A wedding group reserves 100 rooms a night for 3 nights at $180. Its contract says it must pay for at least 80% of the total room-nights, used or not. Its guests use 210 room-nights. How much does the group owe for rooms it didn't use?

- A. Nothing. *Assumes a group can shrink its block for free. This contract sets a minimum.*
- B. $16,200. *Charges for all 90 unused room-nights and ignores the 20% allowance.*
- **C. $5,400.** *The minimum is 240 room-nights. 240 − 210 = 30, and 30 × $180 = $5,400.*
- D. $1,800. *Finds the average shortfall for one night and forgets there were three.*

**Takeaway:** A group block is only as firm as its minimum. When you forecast group revenue, count on the guaranteed share, not the full block.

### 7. A year of rent today, for a discount

- [ ] Approve
- `lease-econ` · office · intermediate · role `assetManagement` · id `prepaid-rent-discount`

An office tenant pays $10,000 at the start of each month. It offers to pay the whole year today if you take 5% off, so you would get $114,000 instead of $120,000. You would use the cash to pay down a credit line that costs 8%, drawing on the line again as the year goes on. Counting simple interest only, how do you come out?

- **A. About $2,100 behind.** *You save about $3,900 of interest but give up $6,000 of rent.*
- B. About $3,100 ahead. *Counts 8% on the full $114,000 for a year. Most of that rent was due within months anyway.*
- C. $6,000 behind. *Counts the discount but not the interest you save.*
- D. About $3,900 ahead. *Counts the interest saved but not the discount.*

**Takeaway:** Paying a year of monthly rent upfront speeds it up by only 5.5 months on average. At 8%, that is worth a discount of a little under 4%.

### 8. The store wasn't ready on time

- [ ] Approve
- `lease-econ` · retail · beginner · roles `development`, `assetManagement` · id `late-delivery-rent-credit`

A store's rent is $1,000 a day, starting the day you hand over the space. The lease says that for each day you are late, the tenant also gets two free days of rent once it takes over. You hand over the space 30 days late. In the 12 months after the promised date, how much less rent do you collect than if you had been on time?

- A. $30,000. *Counts the 30 late days but not the free days.*
- B. $60,000. *Counts the free days but not the 30 days before the tenant took over.*
- C. $120,000. *Counts the 30 late days twice.*
- **D. $90,000.** *30 days with no rent due, then 60 free days.*

**Takeaway:** Late-delivery penalties add to the rent you already lost. Here each day of delay costs three days of rent, so compare that with the cost of speeding up the work.

### 9. The city approved a smaller building

- [ ] Approve
- `sensitivity` · industrial · beginner · roles `development`, `acquisitions` · id `smaller-approval-cost-per-sf`

You paid $4.0 million for land and planned a 100,000 SF warehouse that costs $100/SF to build. That is $140/SF in total. The city approves only 80,000 SF. If the building cost per SF stays the same, what is your new total cost per SF?

- A. $140/SF. *Assumes the land cost shrinks along with the building.*
- B. $175/SF. *Divides the original $14.0 million by 80,000 SF, as if you still paid to build all 100,000.*
- **C. $150/SF.** *$4.0 million of land + $8.0 million of building = $12.0 million ÷ 80,000 SF.*
- D. $168/SF. *Raises the whole cost by 20%. Only the land cost per SF goes up.*

**Takeaway:** Fixed costs weigh more on a smaller project. Test a smaller approval before you buy the land, while you can still change the price.

### 10. One store leaves, and its share of the bills stays

- [ ] Approve
- `sensitivity` · retail · beginner · roles `acquisitions`, `assetManagement`, `mortgageUw` · id `empty-store-lost-reimbursement`

A full 100,000 SF shopping center collects $20/SF in rent. Tenants also pay back all of its $8/SF in shared costs, so NOI is $2.0 million. A 10,000 SF store closes. The center's costs stay the same, and the other tenants' payments don't change. How much does NOI fall?

- A. 10%. *Counts the lost rent but not the shared costs you now cover.*
- **B. 14%.** *You lose $200,000 of rent and $80,000 of cost payments. $280,000 ÷ $2.0 million.*
- C. 6%. *Treats the $80,000 as a saving, but those bills still arrive.*
- D. 4%. *Counts the unpaid shared costs but not the lost rent.*

**Takeaway:** Even when tenants cover all the costs, the owner covers them for empty space. Losing 10% of the tenants can cost more than 10% of NOI.
