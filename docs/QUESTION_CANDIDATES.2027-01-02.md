# Question candidates: 2027-01-02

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

Also thin: hotel (1), retail (2), industrial (3), beginner level (4) and the development role (9). This batch has two hotel, four retail and two industrial drafts, three at beginner level, and four for development.

These counts have not changed since yesterday, and will not change until drafts are approved and added to the app. I keyword-searched the earlier unmerged draft files for each topic below and found no draft asking the same question.

## Drafts

### 1. The hotel keeps turning guests away

- [ ] Approve
- `absorption` · hotel · intermediate · roles `development`, `acquisitions` · id `hotel-turnaway-new-wing`

Your hotel sells out every Tuesday, Wednesday and Thursday, and turns away enough guests to fill 30 more rooms on each of those nights. It has empty rooms the other four nights. You are thinking of adding a 40-room wing. If the wing fills only with guests you now turn away, how full will it be over a week?

- A. 75%. *That is 30 of 40 rooms, but only on the three busy nights.*
- B. 43%. *Three nights out of seven, as if the wing were full on each one. Ten rooms would still be empty.*
- **C. About 32%.** *30 rooms × 3 nights = 90 room-nights sold. The wing has 40 × 7 = 280 to sell.*
- D. 11%. *Counts one busy night instead of three.*

**Takeaway:** Selling out on some nights does not prove you need more rooms. Measure the extra demand across every night the new rooms will exist.

### 2. An empty office building becomes apartments

- [ ] Approve
- `absorption` · office · intermediate · roles `portfolioMgmt`, `acquisitions` · id `office-conversion-vacancy-effect`

An office market has 10 million SF, and 2 million SF is empty. One 1 million SF building is 60% empty. Its owner turns it into apartments, and its office tenants all move into the same amount of empty space elsewhere in the market. Nothing else changes. What is the office vacancy rate now?

- A. 20%. *The same as before, but both the empty space and the market shrank.*
- **B. About 11%.** *Of the 2 million SF, 600,000 left with the building and 400,000 was filled by its tenants. That leaves 1 million empty out of 9 million.*
- C. About 16%. *Removes the building's 600,000 empty SF but forgets that its tenants filled 400,000 SF elsewhere.*
- D. 10%. *Has the right empty space but divides by the old market size.*

**Takeaway:** Vacancy can fall with no new demand. Here, tenants use exactly as much office space as before, and there is simply less of it.

### 3. Restaurants want the space, but where will everyone park?

- [ ] Approve
- `absorption` · retail · intermediate · roles `development`, `assetManagement` · id `parking-limits-restaurant-leasing`

Your shopping center has 12,000 SF to lease and 60 parking spaces left for it. The city requires 10 spaces per 1,000 SF of restaurant and 4 per 1,000 SF of shops. Restaurants would happily take all of it. If you want every foot leased, what is the most you can lease to restaurants?

- **A. 2,000 SF.** *Restaurants use 20 spaces, and the other 10,000 SF of shops uses 40. That is all 60.*
- B. 6,000 SF. *Uses all 60 spaces on restaurants, so the other 6,000 SF can't be leased.*
- C. 12,000 SF. *Restaurants want it, but it would take 120 spaces.*
- D. 1,200 SF. *All shops would leave 12 spare spaces, but each 1,000 SF switched to a restaurant needs only 6 more, not 10.*

**Takeaway:** Demand is not the only limit on leasing. Check what the site and the city allow before you count on a tenant type.

### 4. The comp comes with a tax break

- [ ] Approve
- `comp-selection` · multifamily · intermediate · roles `acquisitions`, `mortgageUw` · id `tax-break-comp-adjustment`

A 100-unit apartment building sold for $20 million. A city tax break saves its owner $300,000 a year and has five years left. The buyer paid full value for those savings. Your building is almost identical but has no tax break. Ignoring the timing of the savings, what price per unit does the comp support for your building?

- A. $200,000. *Uses the sale price as is, so you would pay for a tax break you don't get.*
- B. $197,000. *Takes out one year of savings instead of five.*
- C. $215,000. *Adds the value of the tax break instead of taking it out.*
- **D. $185,000.** *The savings are worth $300,000 × 5 = $1.5 million. That leaves $18.5 million for 100 units.*

**Takeaway:** Take out anything the comp's buyer got that you won't. Discounting the future savings would make this adjustment somewhat smaller.

### 5. The comp is on the corner

- [ ] Approve
- `comp-selection` · retail · beginner · roles `assetManagement`, `acquisitions` · id `corner-shop-rent-adjustment`

You are setting the rent for a shop in the middle of a row. The best comp is a corner shop next door, which rents for $49.50/SF. At two similar centers nearby, corner shops rent for $44 and $55, while the middle shops beside them rent for $40 and $50. What rent does the corner comp support for your shop?

- A. $49.50/SF. *Ignores the extra that tenants pay for a corner.*
- **B. $45.00/SF.** *At both centers, corners rent for 10% more than middle shops. $49.50 ÷ 1.10 = $45.*
- C. $44.55/SF. *Takes 10% off the corner rent. The 10% was measured from the middle rent, so divide by 1.10.*
- D. $54.45/SF. *Adds 10%, but your shop is the one without the corner.*

**Takeaway:** Use nearby pairs to measure what a feature is worth, then remove it from the comp. Divide to undo a percentage increase.

### 6. Bought online, returned to the store

- [ ] Approve
- `lease-econ` · retail · intermediate · roles `assetManagement`, `acquisitions` · id `online-returns-percentage-rent`

On top of its base rent, a clothing store pays you 5% of its yearly sales above $2.0 million. It sold $2.6 million in the store this year. Shoppers also returned $200,000 of online orders there. Online orders were never counted as store sales, but the lease lets the store subtract every return it accepts. How much rent does that wording cost you this year?

- **A. $10,000.** *The returns cut counted sales from $2.6 million to $2.4 million. 5% × $200,000 = $10,000.*
- B. $20,000. *That is the extra rent you still collect: 5% of $400,000.*
- C. $0. *The online orders never counted as sales, but the lease still lets the store subtract the returns.*
- D. $200,000. *That is the drop in counted sales. You get only 5% of it.*

**Takeaway:** When rent depends on sales, the definition of sales matters as much as the percentage. Allow returns to be subtracted only if the original sale was counted.

### 7. You won a tax refund. Who gets it?

- [ ] Approve
- `lease-econ` · retail · beginner · roles `assetManagement` · id `property-tax-refund-sharing`

Your shopping center's tenants paid you back for 90% of last year's property tax. You covered the other 10%. You then challenge the tax and win a $60,000 refund, after paying a lawyer $12,000. The leases say the legal fee comes out first, and the rest is split the same way the tax was. How much do you keep?

- A. $60,000. *Keeps the whole refund, but tenants paid most of the tax.*
- B. $48,000. *Takes out the legal fee but forgets the tenants' share.*
- C. $6,000. *Takes 10% of the refund before the legal fee comes out.*
- **D. $4,800.** *$60,000 − $12,000 = $48,000, and your share is 10%.*

**Takeaway:** When tenants pay the tax, most of a refund goes to them. Check that the lease also makes them share the cost of winning it.

### 8. The rent is tied to what the building costs

- [ ] Approve
- `lease-econ` · industrial · intermediate · roles `development`, `acquisitions` · id `cost-based-rent-with-cap`

You are building a warehouse for a tenant. Its yearly rent will be 8% of what the project really costs, but any cost above $20.0 million doesn't count. You planned to spend $19.0 million and end up spending $21.5 million. The tenant pays all the building's expenses. What yearly return do you earn on your cost?

- A. 8.0%. *True only up to $20.0 million. You earn no rent on the last $1.5 million.*
- B. 7.1%. *Uses rent based on the $19.0 million plan, but rent rises with cost up to the limit.*
- **C. About 7.4%.** *Rent is 8% × $20.0 million = $1.6 million. Divide by the $21.5 million you spent.*
- D. 8.6%. *Charges rent on the full $21.5 million, then divides by only $20.0 million.*

**Takeaway:** Rent tied to cost protects you from overruns only up to the limit. Compare the limit with your budget before you sign.

### 9. Fewer guests are coming from abroad

- [ ] Approve
- `sensitivity` · hotel · intermediate · roles `assetManagement`, `portfolioMgmt` · id `overseas-guest-demand-drop`

A hotel sells 20,000 room-nights a year at $200 each and earns $2.0 million of NOI. Guests from abroad book 40% of those room-nights. A stronger dollar makes the trip cost more for them, and their bookings fall by 15%. Each unsold room-night saves the hotel $50 in costs. Nothing else changes. How much does NOI fall?

- A. 15%. *That is the drop in one group of guests, not in NOI.*
- B. 12%. *Counts the lost $200 but not the $50 saved on each empty room.*
- C. 6%. *That is the drop in room-nights. NOI falls faster because many costs stay the same.*
- **D. 9%.** *20,000 × 40% × 15% = 1,200 lost room-nights. 1,200 × $150 = $180,000.*

**Takeaway:** Work in steps: which guests are affected, how many room-nights that is, and how much profit each one carried.

### 10. The city wants a pond on your land

- [ ] Approve
- `sensitivity` · industrial · beginner · roles `development` · id `pond-shrinks-buildable-land`

You pay $6 million for 20 acres and plan to build 15,000 SF of warehouse on each acre. Then the city tells you to use 4 of the acres for a pond that collects rainwater. You still pay $6 million. What happens to your land cost per SF of building?

- **A. It rises from $20 to $25.** *You can build 16 × 15,000 = 240,000 SF instead of 300,000 SF. $6 million ÷ 240,000 = $25.*
- B. It rises from $20 to $24. *The building shrinks by 20%, but the cost per SF rises by 25%.*
- C. It falls from $20 to $16. *Cuts the land cost by 20%, but you still pay the full $6 million.*
- D. It stays at $20. *The price per acre is the same, but you can't build on every acre.*

**Takeaway:** Land is worth what you can build on it. Find out how many acres are usable before you agree on a price.
