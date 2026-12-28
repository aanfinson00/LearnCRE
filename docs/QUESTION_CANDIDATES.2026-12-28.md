# Question candidates: 2026-12-28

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

Also thin: hotel (1), retail (2), industrial (3) and beginner level (4). This batch has two drafts per property type and four at beginner level.

I keyword-searched the earlier unmerged batches for each topic and dropped ideas they already covered.

## Drafts

### 1. Vacancy fell, but nobody signed a lease

- [ ] Approve
- `absorption` · office · intermediate · roles `acquisitions`, `portfolioMgmt` · id `office-conversion-vacancy-drop`

An office market has 10.0 million SF, and 2.0 million SF of it is vacant. An owner takes a completely empty 500,000 SF building off the office market to turn it into apartments. No office tenant moves in or out. What is the new vacancy rate?

- A. 20.0%. *That was the rate before the empty building left the count.*
- B. 15.0%. *Takes the building out of the vacant space but not out of the total.*
- **C. 15.8%.** *1.5 million vacant ÷ 9.5 million total.*
- D. 21.1%. *Takes the building out of the total but still counts it as vacant.*

**Takeaway:** Vacancy can fall because supply shrank. Occupied space stayed at 8.0 million SF here, so demand did not improve.

### 2. Some guests never show up

- [ ] Approve
- `absorption` · hotel · beginner · role `assetManagement` · id `hotel-no-show-overbooking`

Your 200-room hotel could book every room on busy nights, but on average 5% of bookings don't show up. About how many bookings should you accept to fill the hotel on an average busy night?

- **A. 210.** *210 × 95% is about 200 guests who arrive.*
- B. 200. *Only about 190 would arrive, leaving 10 rooms empty.*
- C. 190. *Subtracts the no-shows from the rooms. You need to add bookings to cover them.*
- D. 220. *About 209 would arrive, so you would have to turn some away.*

**Takeaway:** Booked is not the same as occupied. Accepting extra bookings fills rooms, but on some nights more guests will arrive than you can house, so weigh that cost too.

### 3. Not every empty apartment can be rented

- [ ] Approve
- `absorption` · multifamily · beginner · roles `assetManagement`, `acquisitions` · id `apartment-units-not-rentable`

A 200-unit building has 180 units occupied. Of the 20 empty units, 4 are used as model apartments and staff offices, and 6 are closed for water damage. If those 10 stay unavailable, what is the highest occupancy the building can reach, measured on all 200 units?

- A. 100%. *Counts all 20 empty units as ready to rent.*
- B. 97%. *Leaves out the 6 damaged units but forgets the 4 models and offices.*
- C. 90%. *That is occupancy today. Ten units can still be leased.*
- **D. 95%.** *180 occupied + 10 rentable = 190 of 200.*

**Takeaway:** Ask why each empty unit is empty. A plan that assumes 97% occupancy can't work here until some of those units come back.

### 4. One store is carrying the mall's sales

- [ ] Approve
- `comp-selection` · retail · intermediate · roles `acquisitions`, `assetManagement` · id `mall-sales-star-tenant`

You are comparing your mall with one that reports average store sales of $900/SF across 100,000 SF. One electronics store there takes up 10,000 SF and sells $45 million a year. Your mall has no store like it. Which sales figure for the other mall is the fairer comparison?

- A. $900/SF. *The electronics store makes up half of the $90 million behind that average.*
- **B. $500/SF.** *$45 million of remaining sales ÷ 90,000 SF.*
- C. $450/SF. *Removes the store's sales but still counts its space.*
- D. $4,500/SF. *That is the electronics store alone.*

**Takeaway:** One star store can double an average. Remove both its sales and its space before comparing two malls.

### 5. The comp has a billboard on the roof

- [ ] Approve
- `comp-selection` · industrial · advanced · roles `acquisitions`, `mortgageUw` · id `warehouse-comp-billboard-income`

A warehouse sold for $10.0 million with NOI of $600,000. Of that NOI, $120,000 comes from a rooftop billboard, and buyers in this market value billboard income at an 8% cap rate. Your warehouse has no billboard. What cap rate does the sale show for the warehouse alone?

- A. 6.0%. *Blends the warehouse with the billboard.*
- B. 4.8%. *Removes the billboard's income but leaves its value in the price.*
- C. 7.1%. *Removes the billboard's value but leaves its income in NOI.*
- **D. About 5.6%.** *The billboard is worth $1.5 million. That leaves $480,000 ÷ $8.5 million.*

**Takeaway:** When a comp has a side income yours lacks, take out both its income and its value. Removing only one skews the cap rate.

### 6. Should you put a coffee kiosk in the parking lot?

- [ ] Approve
- `lease-econ` · retail · intermediate · roles `assetManagement`, `acquisitions` · id `parking-lot-kiosk-anchor-consent`

A coffee company offers $48,000 a year to put a kiosk in your shopping center's parking lot. Your grocer pays $400,000 a year. Its lease says that if you build in the lot without its consent, its rent drops 15% for as long as the kiosk stays. The grocer has refused consent. If you build anyway, how does your yearly rent change?

- **A. It falls by $12,000.** *$48,000 gained − $60,000 lost from the grocer.*
- B. It rises by $48,000. *Ignores the grocer's rent cut.*
- C. It rises by $40,800. *Applies the 15% cut to the kiosk's rent instead of the grocer's.*
- D. It falls by $60,000. *Counts the grocer's cut but not the kiosk's rent.*

**Takeaway:** Read the anchor's lease before adding income to the parking lot. A small new rent can trigger a larger loss on an old one.

### 7. Do washers and dryers pay for themselves?

- [ ] Approve
- `lease-econ` · multifamily · beginner · roles `assetManagement`, `acquisitions` · id `in-unit-laundry-payback`

Putting a washer and dryer in an apartment costs $1,620 and lets you charge $60 more a month. That apartment now brings in $15 a month from the shared laundry room, which you would lose. Ignoring upkeep, how long until the new machines pay for themselves?

- A. 2.25 years. *Uses the full $60 and forgets the lost laundry income.*
- B. 36 years. *$1,620 ÷ $45 is 36 months, not years.*
- **C. 3 years.** *You gain $45 a month, or $540 a year. $1,620 ÷ $540 = 3.*
- D. 1.8 years. *Adds the $15 instead of subtracting it.*

**Takeaway:** Count the income an upgrade replaces as well as the income it adds.

### 8. The tenant wants you to save the space next door

- [ ] Approve
- `lease-econ` · office · intermediate · roles `assetManagement`, `acquisitions` · id `cost-of-holding-expansion-space`

A tenant asks you to keep the empty 10,000 SF next door available for two years in case it grows. It will pay $6/SF a year to reserve it. Another company would rent the space now at $30/SF a year, and serving that company would cost you $8/SF a year. Ignoring the cost of signing the new lease, what does saying yes cost you over the two years?

- A. $480,000. *Forgets that you would spend $8/SF serving the other company.*
- **B. $320,000.** *You give up $22/SF net and collect $6/SF. $16 × 10,000 SF × 2 years.*
- C. Nothing. You gain $120,000. *Counts the fee but not the rent you turn away.*
- D. $440,000. *Forgets the reservation fee.*

**Takeaway:** Space you hold for one tenant is space you can't lease to another. Price the promise against the income you turn away.

### 9. What if you stop serving free breakfast?

- [ ] Approve
- `sensitivity` · hotel · advanced · roles `assetManagement`, `acquisitions` · id `hotel-free-breakfast-breakeven`

A hotel sells 33,000 room-nights a year at $140. Each one costs $30 to serve, plus $10 for free breakfast. You are thinking of ending the breakfast and keeping the rate the same. How many room-nights a year could you lose before profit falls below today's level?

- A. About 2,360. *Divides the $330,000 saved by the $140 rate, but a lost guest also saves you $30.*
- B. 3,300. *Divides the savings by today's $100 profit per night. Without breakfast it is $110.*
- C. None, because any lost guest lowers profit. *Every remaining night earns $10 more, which covers some losses.*
- **D. 3,000.** *Today's profit is 33,000 × $100 = $3.3 million. At $110 a night, 30,000 nights match it.*

**Takeaway:** Before cutting a perk, find the break-even loss. Then ask whether you would really lose more guests than that.

### 10. The power bill jumps at a refrigerated warehouse

- [ ] Approve
- `sensitivity` · industrial · beginner · roles `acquisitions`, `mortgageUw` · id `cold-storage-power-cost`

A refrigerated warehouse earns $2.0 million of NOI after paying its costs. Electricity costs $1.0 million a year, and tenants pay back 60% of whatever the bill is. If the electricity bill rises 20%, how much does NOI fall?

- **A. 4%.** *The bill rises $200,000. You bear 40%, or $80,000, which is 4% of $2.0 million.*
- B. 10%. *Charges you the full $200,000 and ignores what tenants pay back.*
- C. 6%. *Uses the tenants' 60% share instead of yours.*
- D. 20%. *Assumes NOI moves as much as the power bill does.*

**Takeaway:** To test a cost increase, find the dollars and then your share of them. The lease decides how much of the increase reaches you.
