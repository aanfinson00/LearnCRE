# Question candidates: 2026-12-24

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

### 1. The hotel is 70% full. Can it take a wedding group?

- [ ] Approve
- `absorption` · hotel · beginner · roles `assetManagement`, `acquisitions` · id `hotel-weekend-capacity`

A 200-room hotel averages 70% occupancy. It runs 60% full Sunday through Thursday and 95% full on Friday and Saturday. A wedding planner wants 40 rooms every Friday and Saturday. How many of those rooms can the hotel supply each night without turning away its usual guests?

- A. All 40, because about 60 rooms are empty on an average night. *The average hides the pattern. Those empty rooms are mostly midweek.*
- **B. 10.** *At 95% full, 190 of the 200 rooms are taken on weekend nights.*
- C. 28. *Applies the 70% average to the 40 rooms requested.*
- D. None, because the hotel is full on weekends. *Close, but 5% of 200 rooms is still 10 rooms.*

**Takeaway:** Demand only fills rooms on the nights it shows up. Look at occupancy by day of week before crediting a hotel with new business.

### 2. Employers are hiring. Will they need more offices?

- [ ] Approve
- `absorption` · office · intermediate · roles `acquisitions`, `portfolioMgmt` · id `office-headcount-vs-density`

A group of tenants employs 1,000 people and leases 200 SF per person. Over the next few years they plan to grow to 1,100 people and cut their space to 160 SF per person. What happens to the total space they lease?

- A. It grows by 20,000 SF. *Adds 100 people at the old 200 SF each and ignores the cut.*
- B. It grows by 16,000 SF. *Gives the new hires 160 SF each but leaves everyone else at 200 SF.*
- **C. It shrinks by 24,000 SF.** *Today: 1,000 × 200 = 200,000 SF. Later: 1,100 × 160 = 176,000 SF.*
- D. It shrinks by 40,000 SF. *Applies the cut to today's staff and forgets the 100 hires.*

**Takeaway:** Office demand is people times space per person. Hiring of 10% cannot offset a 20% cut in space per person.

### 3. Vacancy is 9%, but nothing fits

- [ ] Approve
- `absorption` · industrial · intermediate · roles `development`, `acquisitions` · id `vacancy-by-size-mismatch`

A 10 million SF warehouse market has 900,000 SF vacant: nine separate 100,000 SF buildings. Three tenants are each looking for 250,000 SF under one roof. No large buildings are under construction. You are considering building one 250,000 SF warehouse. What does the 9% vacancy rate tell you?

- A. Don't build: the vacant space already covers the 750,000 SF of demand. *The total is large enough, but no single building is.*
- B. Don't build: each tenant can lease three of the vacant buildings. *They want one roof. Splitting an operation adds trucking, staff and equipment.*
- **C. Very little: none of the vacant space suits these tenants, so study supply and demand in your size range.** *The empty buildings compete for 100,000 SF users, not 250,000 SF ones.*
- D. Build: with three tenants looking, the lease-up is guaranteed. *Three prospects is encouraging, but any of them could renew, choose another market or build their own.*

**Takeaway:** A market-wide vacancy rate mixes products that don't compete. Measure vacancy, demand and the pipeline for the size you plan to build.

### 4. The seller gave a credit for the roof

- [ ] Approve
- `comp-selection` · retail · intermediate · roles `acquisitions`, `mortgageUw` · id `comp-repair-credit-adjustment`

A shopping center sold for a contract price of $20.0M on $1.2M of NOI. It needed a new roof, so the seller credited the buyer $1.5M at closing, and the buyer spent exactly that on the roof. Your center is similar and has a sound roof. Which cap rate from this sale fits your center?

- **A. 6.0%.** *Net price of $18.5M plus $1.5M of roof work = $20.0M for a center with a sound roof. $1.2M ÷ $20.0M = 6.0%.*
- B. About 6.5%. *Uses the $18.5M net price, which bought a center with a bad roof.*
- C. About 5.6%. *Adds the roof cost to the contract price. The credit already paid for the roof.*
- D. None: a sale with a credit can't be a comp. *The credit has a known amount and purpose, so you can account for it.*

**Takeaway:** Ask what a credit paid for. Compare what the buyer spent in total to reach the same condition as your property.

### 5. The comp hotel makes money on events

- [ ] Approve
- `comp-selection` · hotel · advanced · role `acquisitions` · id `comp-hotel-event-income`

A 200-room hotel sold for $50.0M at an 8.0% cap rate. A quarter of its $4.0M NOI came from its event space. Your 150-room hotel has no event space but earns the same rooms NOI per room. At the same 8.0% cap rate, what is your hotel worth?

- A. $37.5M. *$250,000 a room × 150. That price per room includes event income your hotel doesn't have.*
- B. About $21.1M. *Removes the event income twice.*
- C. It can't be estimated, because the hotels are too different. *You know the event income, so you can take it out.*
- **D. About $28.1M.** *Rooms NOI is $3.0M ÷ 200 = $15,000 a room. $15,000 × 150 = $2.25M, and $2.25M ÷ 8.0% = $28.1M.*

**Takeaway:** Price per room assumes the rooms earn the money. Remove income from events, restaurants or parking before applying it to a simpler hotel.

### 6. The tenant offers cash to leave its freezer behind

- [ ] Approve
- `lease-econ` · industrial · advanced · role `assetManagement` · id `restoration-buyout-breakeven`

Your warehouse tenant is moving out. Its lease requires it to remove a built-in freezer, which costs $300,000. It offers you $200,000 in cash to leave the freezer in place. If your next tenant wants the freezer, you keep the cash. If not, you pay the $300,000 to remove it. Ignoring timing and any rent difference, how likely must it be that the next tenant wants the freezer for the offer to break even?

- **A. About 33%.** *You break even when $300,000 × the chance of removal = $200,000. That is a 67% chance of removal, or 33% that it stays.*
- B. 50%. *Treats it as a coin flip. At 50%, your expected removal cost is $150,000, so you come out $50,000 ahead.*
- C. About 67%. *That is the break-even chance that you must remove it, not that it stays.*
- D. 100%, because the cash is less than the removal cost. *You only pay for removal if the next tenant doesn't want it.*

**Takeaway:** A cash offer to skip restoration is a bet on the next tenant. Find the break-even odds, then ask your leasing broker if they are realistic.

### 7. When does the store start paying rent?

- [ ] Approve
- `lease-econ` · retail · beginner · roles `assetManagement`, `development` · id `retail-rent-start-trigger`

Your draft lease starts rent on the day the store opens or four months after you hand over the space, whichever comes first. The tenant wants rent to start only when it opens. Rent is $20,000 a month. If the store opens six months after handover, how much does the tenant's wording cost you?

- A. $0, because the tenant pays from opening either way. *Under your wording, rent starts at month four, before the store opens.*
- **B. $40,000.** *Your version starts rent two months sooner: 2 × $20,000.*
- C. $80,000. *That is the four rent-free months both versions allow.*
- D. $120,000. *Counts all six months, but you had already agreed to the first four.*

**Takeaway:** Tie the start of rent to a fixed outside date. Otherwise a slow build-out by the tenant becomes your lost income.

### 8. The tenant wants the air conditioning on longer

- [ ] Approve
- `lease-econ` · office · beginner · role `assetManagement` · id `after-hours-hvac-cost`

A tenant leasing 10,000 SF asks you to run its heating and cooling two extra hours each workday at no charge. It costs you $50 an hour, and there are 250 workdays a year. The rent includes all utilities. How much annual rent per SF would cover the request?

- A. $1.25/SF. *Counts one extra hour a day instead of two.*
- B. $0.01/SF. *Spreads one day's $100 cost over the space. The cost repeats every workday.*
- **C. $2.50/SF.** *2 × $50 × 250 = $25,000 a year, spread over 10,000 SF.*
- D. $25.00/SF. *The $25,000 is right, but it was divided by 1,000 SF instead of 10,000.*

**Takeaway:** Convert every "small" service request into dollars per SF. Then you can compare it with the rent and concessions already on the table.

### 9. Would a bigger loan improve the return?

- [ ] Approve
- `sensitivity` · mixed · intermediate · roles `acquisitions`, `portfolioMgmt` · id `leverage-when-debt-costs-more`

You are buying a $20.0M property with $1.1M of NOI, a 5.5% cap rate. The loan is interest-only at 6.5%. With a 50% loan, the first-year cash return on your equity is 4.5%. What happens if you borrow 65% at the same rate?

- A. It rises to about 6.4%. *Spreads the old $450,000 of cash flow over less equity and forgets the added interest.*
- B. It stays at 4.5%, because the interest rate didn't change. *The rate is the same, but you now have more debt that costs more than the property earns.*
- C. It falls to about 2.6%. *Uses the new cash flow but the old $10.0M of equity.*
- **D. It falls to about 3.6%.** *Loan: $13.0M. Interest: $845,000. Cash flow: $255,000 on $7.0M of equity.*

**Takeaway:** Debt only lifts the first-year cash return when it costs less than the property yields. Here each added dollar borrowed costs 6.5% to buy income yielding 5.5%.

### 10. Is the cheaper insurance policy worth it?

- [ ] Approve
- `sensitivity` · multifamily · beginner · roles `assetManagement`, `acquisitions` · id `insurance-deductible-breakeven`

Your apartment building can cut its insurance premium by $50,000 a year if you raise the deductible from $100,000 to $350,000 per claim. Assume every claim is larger than $350,000. How often would a claim have to happen for the two policies to cost the same?

- A. Once every 2 years. *Divides the old $100,000 deductible by the savings.*
- **B. Once every 5 years.** *Each claim costs you $250,000 more. $250,000 ÷ $50,000 = 5 years of savings.*
- C. Once every 7 years. *Uses the full $350,000. You would have paid the first $100,000 under either policy.*
- D. Never: a lower premium always wins. *A claim every three years, for example, would cost more than the savings.*

**Takeaway:** Compare the extra cost per claim with the yearly savings. If claims are rarer than the break-even, the higher deductible wins, provided the lender allows it and you hold the cash.
