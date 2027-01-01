# Question candidates: 2027-01-01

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

Also thin: hotel (1), retail (2), industrial (3), beginner level (4) and the development role (9). This batch has two hotel, three retail and three industrial drafts, five at beginner level, and two for development.

These counts will not move until drafts are approved: more than 100 earlier draft files sit on unmerged branches. I keyword-searched those files for each topic and dropped one idea that repeated an earlier draft.

## Drafts

### 1. Next month is half booked. Is that bad?

- [ ] Approve
- `absorption` · hotel · beginner · roles `assetManagement`, `acquisitions` · id `hotel-booking-pace`

Your 100-room hotel has 3,000 room-nights to sell next month. One room-night is one room sold for one night. So far 1,500 are booked. At this point, the hotel usually has 60% of the bookings it will end up with. If that holds, how full will the hotel be next month?

- A. 50%. *Counts only today's bookings. More guests will book before the month is over.*
- B. 70%. *Adds 40% of today's bookings. The missing 40% is a share of the final total.*
- **C. About 83%.** *1,500 ÷ 60% = 2,500 room-nights. 2,500 ÷ 3,000 = 83%.*
- D. 90%. *Adds 40% of all the hotel's room-nights, as if it always sold out.*

**Takeaway:** Judge bookings against what is normal for the same point in time, not against a full hotel.

### 2. The small shops are waiting for the grocer

- [ ] Approve
- `absorption` · retail · beginner · roles `development`, `acquisitions` · id `shop-leasing-after-grocer-opens`

Your new shopping center has 24 empty small shops. You expect to lease 2 a month until the grocery store opens, then 4 a month afterward. The grocer opens in exactly 6 months. How long until all 24 shops are leased?

- A. 6 months. *Uses the faster pace from the first day.*
- B. 8 months. *Averages the two paces to 3 a month, but the slow pace lasts longer.*
- **C. 9 months.** *12 shops in the first 6 months, then the other 12 in 3 months.*
- D. 12 months. *Uses the slower pace the whole way.*

**Takeaway:** When leasing speeds up after an event, work out each period separately. Then ask what happens if the event is late.

### 3. Online shopping is growing. Will it fill the new warehouses?

- [ ] Approve
- `absorption` · industrial · intermediate · roles `development`, `acquisitions` · id `online-sales-warehouse-demand`

National online sales are expected to grow by $60 billion. Suppose each extra $1 billion needs 1 million SF of warehouse space, and your market usually gets 5% of that demand. Builders there are about to finish 4 million SF, with no tenants signed. If nothing else changes, what happens to empty warehouse space in your market?

- A. It falls by 56 million SF. *Gives your market all of the national demand.*
- B. It falls by 3 million SF. *Counts the new demand but not the new buildings.*
- C. It rises by 4 million SF. *Counts the new buildings but not the new demand.*
- **D. It rises by 1 million SF.** *Demand is 60 million × 5% = 3 million SF, against 4 million SF of new space.*

**Takeaway:** A strong national trend can still leave a local market with too much space. Scale the demand to your market, then subtract it from what is being built.

### 4. What does an old sale say about today's price?

- [ ] Approve
- `comp-selection` · industrial · intermediate · roles `acquisitions`, `mortgageUw` · id `repeat-sale-time-adjustment`

Your best comp is a warehouse that sold for $100/SF two years ago. To update it, you look at another warehouse nearby. That one sold for $8.0 million two years ago and for $9.2 million this month. In between, its owner spent $400,000 on upgrades that added exactly that much value. What is your comp's price in today's market?

- A. $100/SF. *Ignores two years of price growth.*
- **B. $110/SF.** *Without the upgrades, the second warehouse went from $8.0 million to $8.8 million. That is 10% growth.*
- C. $115/SF. *Uses the full 15% increase, but part of it came from the upgrades.*
- D. $120/SF. *Adds the upgrades to the new price instead of taking them out.*

**Takeaway:** A building that sold twice shows how far the market moved, once you remove what the owner added. One pair of sales is thin evidence, so look for more.

### 5. The comp shop is half as deep as yours

- [ ] Approve
- `comp-selection` · retail · beginner · roles `acquisitions`, `assetManagement` · id `shop-depth-rent-adjustment`

A nearby shop is 20 feet wide and 30 feet deep, and it rents for $60/SF. Your shop is also 20 feet wide but is 60 feet deep. In this market, tenants pay full rent for the first 30 feet from the street and half as much per SF for space behind that. What average rent should you expect for your shop?

- A. $60/SF. *Prices the back of the shop like the front.*
- **B. $45/SF.** *Half the space earns $60/SF and half earns $30/SF.*
- C. $30/SF. *Prices the whole shop like the back.*
- D. $90/SF. *Adds the two rents together instead of averaging them.*

**Takeaway:** Shop space near the street is usually worth more than space at the back. Compare the shape of a shop as well as its size.

### 6. Your building just got bigger on paper

- [ ] Approve
- `lease-econ` · office · beginner · roles `assetManagement`, `acquisitions` · id `remeasured-space-lease-timing`

An office tenant pays $30/SF a year on 20,000 SF. You remeasure the space under a newer standard and get 20,600 SF. The lease fixes the size at 20,000 SF until it ends in two years. Suppose the tenant then renews at $30/SF on the new size. How much extra rent do you collect over the next five years?

- A. $18,000. *That is one year of extra rent.*
- B. $90,000. *Starts charging now, but the lease fixes the size for two more years.*
- C. $0. *The lease protects the tenant only until it ends.*
- **D. $54,000.** *600 SF × $30 = $18,000 a year, for the three years after renewal.*

**Takeaway:** A new measurement does not change a signed lease that fixes the size. Check when each lease ends before you count the extra rent.

### 7. The café wants to be the only one

- [ ] Approve
- `lease-econ` · retail · intermediate · roles `assetManagement`, `acquisitions` · id `exclusive-use-clause-cost`

A café leasing 1,500 SF offers an extra $2/SF a year if you promise not to rent to another coffee seller. You have a 1,200 SF shop empty next door. A bakery that sells coffee would pay $34/SF for it. The best tenant that doesn't sell coffee would pay $30/SF. Either could start on the same day with the same lease terms. What does the promise do to your yearly rent?

- **A. It falls by $1,800.** *You gain 1,500 × $2 = $3,000 and give up 1,200 × $4 = $4,800.*
- B. It rises by $3,000. *Counts the café's extra rent but not the cheaper tenant next door.*
- C. It falls by $4,800. *Counts the loss next door but not the café's extra rent.*
- D. It rises by $7,800. *Adds the two amounts, but one is a gain and the other is a loss.*

**Takeaway:** A promise to one tenant limits who can rent the rest of the center. Price it by the tenants you would have to turn away.

### 8. You buy the lights, the tenant saves on power

- [ ] Approve
- `lease-econ` · industrial · intermediate · roles `assetManagement`, `portfolioMgmt` · id `efficient-lighting-shared-savings`

Your warehouse tenant pays its own power bill. New lighting would cost you $90,000 and cut that bill by $30,000 a year. The tenant agrees to pay you 80% of the savings as extra rent for the five years left on its lease. Ignoring the timing of the payments, how do you come out after five years?

- A. $90,000 behind. *That would be true if the tenant kept all the savings.*
- B. $60,000 ahead. *Gives you all of the savings. The tenant keeps 20%.*
- **C. $30,000 ahead.** *$24,000 × 5 years = $120,000, less the $90,000 cost.*
- D. $120,000 ahead. *Leaves out what you paid for the lights.*

**Takeaway:** When the tenant pays the power bill, you get nothing back from an upgrade unless the lease shares the savings. Agree on the split before you spend the money.

### 9. The hotel is just as full, but guests leave sooner

- [ ] Approve
- `sensitivity` · hotel · intermediate · roles `assetManagement`, `acquisitions` · id `shorter-hotel-stays-cleaning-cost`

A hotel sells 30,000 room-nights a year and earns $1.5 million of NOI. It cleans a room only when a guest checks out, at $30 each time. The average stay drops from 3 nights to 2. Room-nights, room rates and all other costs stay the same. How much does NOI fall?

- A. 0%. *The rooms are just as full, but they are cleaned more often.*
- **B. 10%.** *Checkouts go from 10,000 to 15,000. The extra 5,000 × $30 = $150,000.*
- C. 30%. *Uses the cost of all 15,000 cleanings, but 10,000 are already in today's NOI.*
- D. 33%. *That is the drop in the length of a stay, not in NOI.*

**Takeaway:** Two hotels can be equally full and earn different profits. Ask how long guests stay, not just how many rooms are sold.

### 10. A cold winter and a higher gas price

- [ ] Approve
- `sensitivity` · multifamily · beginner · roles `assetManagement`, `mortgageUw` · id `heating-price-and-usage-together`

Your apartment building spent $200,000 on gas heat last year, and you can't bill residents for it. This year, gas costs 20% more per unit, and a cold winter means you use 10% more of it. How much more do you spend than last year?

- A. $60,000. *Adds 20% and 10%. The extra gas also costs the higher price.*
- B. $40,000. *Counts the higher price but not the extra gas.*
- C. $20,000. *Counts the extra gas but not the higher price.*
- **D. $64,000.** *$200,000 × 1.20 × 1.10 = $264,000.*

**Takeaway:** When price and usage both rise, multiply the two changes. Adding them makes the increase look smaller than it is.
