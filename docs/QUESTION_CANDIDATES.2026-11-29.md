# Question candidates — 2026-11-29

Ten candidate situational questions aimed at the thinnest parts of the bank. Nothing here is wired into the app: these are phrasings for review. Mark each `[x]` accept · `[r]` reject · `[e]` accept with edits, and the accepted ones can be turned into `src/quiz/situational/<id>.ts` files as-is (each already has the full `SituationalCase` shape: scenario, data, question, 4 options with one best, takeaway, 3 tips).

## Where the bank is thin

Counted from the 71 shipped situational cases in `src/quiz/situational/`. The Supabase `question_submissions` table (community submissions with an approved status) could not be read — the `learncre` project is paused — so this is the in-repo bank only.

| Category | Cases | | Role tag | Cases | | Asset class | Cases | | Difficulty | Cases |
|---|---|---|---|---|---|---|---|---|---|---|
| **absorption** | **1** | | **development** | **9** | | **hotel** | **1** | | **beginner** | **4** |
| **comp-selection** | **2** | | mortgageUw | 19 | | **retail** | **2** | | intermediate | 33 |
| **lease-econ** | **2** | | portfolioMgmt | 25 | | **industrial** | **3** | | advanced | 34 |
| **sensitivity** | **2** | | assetManagement | 31 | | mixed | 8 | | | |
| pricing | 7 | | acquisitions | 40 | | office | 9 | | | |
| diagnostic | 7 | | | | | multifamily | 11 | | | |
| risk | 7 | | | | | (untagged) | 37 | | | |
| investment-thesis | 9 | | | | | | | | | |
| document-literacy | 13 | | | | | | | | | |
| deal-process | 21 | | | | | | | | | |

Four categories hold 7 of 71 cases between them. This batch puts all ten there, and uses the secondary gaps (development role, hotel / retail / industrial, beginner level) to pick the angle within each.

| # | Candidate | Category | Difficulty | Asset | Roles |
|---|---|---|---|---|---|
| 1 | Leasing is up — so why did vacancy rise? | absorption | beginner | office | acquisitions, assetManagement |
| 2 | Can a spec warehouse lease up in 12 months? | absorption | intermediate | industrial | development, acquisitions |
| 3 | The new hotel opens at stabilized occupancy? | absorption | intermediate | hotel | development, mortgageUw |
| 4 | Five retail comps, one cap rate | comp-selection | intermediate | retail | acquisitions |
| 5 | Which rent comp is actually stronger? | comp-selection | intermediate | office | assetManagement, acquisitions |
| 6 | Flat rent or annual bumps? | lease-econ | beginner | industrial | assetManagement, acquisitions |
| 7 | Renew at a discount or chase market rent? | lease-econ | intermediate | office | assetManagement |
| 8 | 25 bps of cap rate or 3% of NOI — which hurts more? | sensitivity | beginner | multifamily | acquisitions |
| 9 | Three small misses on a development pencil | sensitivity | advanced | multifamily | development |
| 10 | What does 100 bps of rate do to your equity check? | sensitivity | intermediate | multifamily | mortgageUw, acquisitions |

---

### 1. Leasing is up — so why did vacancy rise?
- [ ] `net-vs-gross-absorption` · absorption · beginner · office · acquisitions, assetManagement

A broker's market report leads with "600,000 SF of leasing activity this year — demand is strong." The submarket started the year with 10.0M SF of inventory at 12.0% vacancy. Over the year, tenants moved into 600,000 SF and moved out of 500,000 SF. One 300,000 SF speculative building delivered fully vacant.

- **Starting inventory / vacancy:** 10.0M SF / 12.0%
- **Move-ins (gross leasing):** 600,000 SF
- **Move-outs:** 500,000 SF
- **New deliveries:** 300,000 SF, vacant

**Q: What is the right read on demand and year-end vacancy?**

- ✅ **A.** Net absorption was only +100,000 SF, and with 300,000 SF delivered, vacancy rose to about 13.6%.
  - Net absorption = 600K − 500K = +100K. Vacant space: 1.2M − 0.1M + 0.3M = 1.4M on a 10.3M SF base = 13.6%. Demand was positive but supply outran it three to one.
- ◻️ **B.** Demand absorbed 600,000 SF, so vacancy fell to about 6%.
  - Treats gross leasing as net. Move-ins that are offset by move-outs do not reduce vacancy; only the net does.
- ◻️ **C.** Net absorption was +100,000 SF, so vacancy fell to 11.0%.
  - Right absorption number, wrong inventory. The 300K SF delivery adds to both vacant space and the denominator.
- ◻️ **D.** Vacancy cannot be estimated without rent data.
  - Vacancy is a space count. Everything needed is in the prompt.

**Takeaway:** Gross leasing measures activity; net absorption measures demand. Vacancy moves on net absorption minus new supply, and a headline leasing number says nothing about either.

**Tips:**
- Net absorption = move-ins − move-outs.
- Add deliveries to the inventory base before computing the vacancy rate.
- When a report quotes only gross leasing, ask for the move-outs.

---

### 2. Can a spec warehouse lease up in 12 months?
- [ ] `spec-leaseup-fair-share` · absorption · intermediate · industrial · development, acquisitions

Your 400,000 SF speculative warehouse delivers this month, fully vacant. The pro forma assumes it is fully leased within 12 months. The competitive set shows 2.0M SF of vacant new space today (including yours) and another 1.0M SF delivering within the year. Trailing 12-month net absorption for this product is 1.2M SF.

- **Subject:** 400,000 SF, vacant
- **Competing vacant space (incl. subject):** 2.0M SF
- **Delivering within 12 months:** 1.0M SF
- **Trailing net absorption:** 1.2M SF/yr (100,000 SF/mo)
- **Pro forma lease-up:** 12 months

**Q: Is the 12-month lease-up defensible?**

- ✅ **A.** Not as a base case — it needs 33% of submarket absorption with 13% of the available supply, about 2.5× fair share. At fair share, lease-up runs closer to 30 months.
  - Supply = 3.0M SF; subject share = 400K ÷ 3.0M = 13.3%. Fair-share capture = 13.3K SF/mo, so 400K takes ~30 months. A 12-month lease-up requires 400K of the 1.2M absorbed. Only a specific edge (location, clear height, a tenant in hand) justifies underwriting above fair share.
- ◻️ **B.** Yes — the submarket absorbs 1.2M SF a year and the building is only 400,000 SF.
  - Ignores the other 2.6M SF competing for the same tenants.
- ◻️ **C.** Yes — new product always leases ahead of older vacant space.
  - The entire competitive set here is new product. There is no older stock to out-compete.
- ◻️ **D.** No — with 30 months of supply the building will sit vacant for 30 months and then lease all at once.
  - Months of supply describes the market clearing gradually, not a waiting period. The building leases in pieces over that window.

**Takeaway:** Lease-up pace is a market-share question. Divide your space by the total competitive supply, apply that share to absorption, and make the pro forma justify any capture rate above it.

**Tips:**
- Months of supply = available + delivering space ÷ monthly net absorption.
- Fair share = your SF ÷ competitive supply SF.
- Each extra month of lease-up costs carry: interest, taxes, insurance and opex with no rent.

---

### 3. The new hotel opens at stabilized occupancy?
- [ ] `hotel-ramp-up` · absorption · intermediate · hotel · development, mortgageUw

A developer's pro forma for a new 150-key select-service hotel shows Year 1 occupancy of 72% at a $160 ADR. The competitive set runs 70% occupancy. New hotels in this market have typically opened in the mid-50s and reached their competitive-set share in Year 3.

- **Keys:** 150
- **Pro forma Year 1:** 72% occupancy, $160 ADR
- **Competitive set occupancy:** 70%
- **Typical ramp for new supply:** ~55% → ~65% → stabilized in Year 3

**Q: What is the main problem with the Year 1 underwriting?**

- ✅ **A.** There is no ramp-up. At 55% instead of 72%, Year 1 rooms revenue is about $1.5M lower, and the capital stack needs a reserve to cover the shortfall.
  - 150 keys × 365 = 54,750 room-nights. 17 points of occupancy = 9,308 room-nights × $160 = ~$1.49M. A hotel has no leases, so it builds its base of business night by night; the early-year shortfall must be funded, and debt service coverage tested on ramp-year NOI.
- ◻️ **B.** 72% is too high because the competitive set is at 70%.
  - A new hotel can out-penetrate an older set once stabilized. The 2-point premium is debatable; the missing ramp is the bigger error.
- ◻️ **C.** The ADR is the problem — new hotels must open well below market rate.
  - Opening-rate discounts are common but not universal, and nothing in the prompt says $160 is off-market. The timing of occupancy is the documented miss.
- ◻️ **D.** Nothing — hotels have no lease-up because rooms re-price every night.
  - Daily pricing is why hotels ramp. With no contractual income on day one, demand has to be built.

**Takeaway:** Hotels stabilize by ramping, not leasing. Underwrite two to three years to reach competitive-set share and size a reserve for the gap.

**Tips:**
- Room-nights available = keys × 365.
- Each point of occupancy on 150 keys at $160 is about $88K of rooms revenue.
- Test loan covenants against ramp-year NOI, not stabilized NOI.

---

### 4. Five retail comps, one cap rate
- [ ] `retail-comp-time-and-anchor` · comp-selection · intermediate · retail · acquisitions

You are pricing a 120,000 SF grocery-anchored neighborhood center with $2.6M of NOI. The grocer has 12 years of term left and strong sales. The broker's comp sheet has five sales. Cap rates for grocery-anchored product in this market have moved out roughly 75 bps over the past two and a half years.

- **Comp A:** grocery-anchored center, same trade area, 5 months ago — 6.50%
- **Comp B:** unanchored strip, 2 months ago — 8.25%
- **Comp C:** power center, 3 months ago — 7.75%
- **Comp D:** grocery-anchored center, 30 months ago — 5.75%
- **Comp E:** single-tenant NNN grocery store, 4 months ago — 5.50%

**Q: Which comps should drive the cap rate, and what value does that imply?**

- ✅ **A.** Anchor on A, use D only after a time adjustment (5.75% + ~75 bps ≈ 6.50%), and set B, C and E aside. About 6.5%, or roughly $40M.
  - A is the same product, trade area and market window. D is the same product at stale pricing; adjusted for market movement it corroborates A. B and C carry different tenancy risk, and E is a single-credit net-lease trade with a different buyer pool. $2.6M ÷ 6.5% = $40.0M.
- ◻️ **B.** Average all five — about 6.75%, or roughly $38.5M.
  - Averaging blends four different products and two different market periods. A number that lands near the right answer by arithmetic is not support.
- ◻️ **C.** Use B and C, the two most recent — about 8.0%, or roughly $32.5M.
  - Recency does not fix a product mismatch. Unanchored and power-center cap rates price different rollover and credit risk.
- ◻️ **D.** Use D and E, the two grocery trades with the lowest caps — about 5.6%, or roughly $46M.
  - D is unadjusted for 30 months of cap-rate expansion and E is a different asset type. This is picking the comps that support the price.

**Takeaway:** A comp earns its weight on product type, location and timing. Fix the timing with an explicit market-conditions adjustment; when the product type is wrong, drop the comp.

**Tips:**
- Adjust stale comps for market movement before comparing them.
- Single-tenant net lease and multi-tenant centers trade to different buyers.
- One clean comp with a corroborating second beats an average of five.

---

### 5. Which rent comp is actually stronger?
- [ ] `rent-comp-net-effective` · comp-selection · intermediate · office · assetManagement, acquisitions

A leasing broker supports a $42/SF asking rent with a recent lease in the building next door. You pull the terms on that lease and one other. Both are 10-year full-service leases with flat rent.

- **Comp 1:** $42.00/SF face, 10 months free, $90/SF TI
- **Comp 2:** $38.00/SF face, 2 months free, $40/SF TI
- **Term (both):** 10 years, flat

**Q: Which comp shows the stronger rent, and what does that mean for the $42 asking rent?**

- ✅ **A.** Comp 2. Its net effective rent is about $33.40/SF against $29.50 for Comp 1, so $42 is only supportable with a similar concession package.
  - Comp 1: $420 − $35 free − $90 TI = $295 over 10 years = $29.50. Comp 2: $380 − $6.33 − $40 = $333.67 = $33.37. The higher face rent was bought with concessions.
- ◻️ **B.** Comp 1 — $42 is $4 higher than $38, and concessions are a one-time cost.
  - One-time costs are paid in cash. Comp 1's package is $125/SF, almost three years of rent.
- ◻️ **C.** They are equivalent — concessions and face rent always offset.
  - They do not offset here: the gap is nearly $4/SF per year in Comp 2's favor.
- ◻️ **D.** Neither can be used unless concessions are identical.
  - Converting to net effective rent is how comps with different packages are made comparable.

**Takeaway:** Compare rent comps on net effective rent. Face rent is the number that gets quoted; free rent and TI determine what the landlord keeps.

**Tips:**
- NER ≈ (total rent − free rent − TI) ÷ term, before discounting.
- Ask for free rent and TI on every rent comp.
- A face rent well above the set usually signals a heavy concession package.

---

### 6. Flat rent or annual bumps?
- [ ] `flat-vs-escalating-rent` · lease-econ · beginner · industrial · assetManagement, acquisitions

A tenant for a 50,000 SF warehouse offers two structures for a 10-year NNN lease: $32.00/SF flat, or $30.00/SF with 3% annual increases. You plan to sell at the end of Year 5, and buyers are paying about a 6% cap on forward NOI.

- **Option 1:** $32.00/SF flat
- **Option 2:** $30.00/SF, 3% annual bumps
- **Size / term:** 50,000 SF / 10 years
- **Planned sale:** end of Year 5 at ~6% cap on Year 6 NOI

**Q: Which structure is worth more to you?**

- ✅ **A.** The bumps. Rent collected over five years is about the same, but Year 6 rent is $34.78 against $32.00, worth roughly $2.3M more at sale.
  - Five-year rent: $160.00 flat vs $159.27 escalating. Year 6: $30 × 1.03⁵ = $34.78. The $2.78 difference × 50,000 SF = ~$139K of NOI, ÷ 6% = ~$2.3M of value.
- ◻️ **B.** Flat — $32 is higher than $30, and cash today beats cash later.
  - True in Year 1 only. The escalating rent passes $32 in Year 4, and the sale price is set by the rent a buyer inherits.
- ◻️ **C.** Flat — it gives a buyer certainty.
  - Contractual bumps are just as certain as flat rent, and buyers pay for built-in growth.
- ◻️ **D.** They are equivalent because five-year rent is nearly identical.
  - Equal cash during the hold ignores the exit, which is where the two structures diverge.

**Takeaway:** Rent structure sets the NOI a buyer capitalizes. Escalations that look modest per year compound into a materially higher exit value.

**Tips:**
- Compare lease structures on both hold-period cash and exit-year NOI.
- Each $1/SF of NOI on 50,000 SF is about $833K of value at a 6% cap.
- Find the crossover year when one option starts lower and grows.

---

### 7. Renew at a discount or chase market rent?
- [ ] `renewal-vs-new-tenant` · lease-econ · intermediate · office · assetManagement

A 20,000 SF office tenant's lease expires in six months. They will renew for five years at $34/SF with $10/SF of TI. Market rent for the space is $38/SF, but a new deal would likely mean 9 months of downtime, 6 months of free rent, $60/SF of TI and about $9/SF of leasing commissions. The renewal commission is 2% of rent.

- **Renewal:** $34/SF, 5 years, $10/SF TI, 2% commission
- **New lease:** $38/SF, $60/SF TI, ~$9/SF commission
- **Downtime / free rent on new lease:** 9 months / 6 months
- **Comparison window:** the five years after expiry

**Q: Which path is better for the owner?**

- ✅ **A.** Renew. Over the next five years the renewal nets about $157/SF against about $74/SF for a new tenant.
  - Renewal: $170 − $10 − $3.40 = $156.60. New: 45 paying months × $38 ÷ 12 = $142.50 − $60 − $9 = $73.50. The $4 rent premium is far smaller than 15 months without rent plus the capital.
- ◻️ **B.** Go to market — $38 is 12% above $34, and that flows straight to value.
  - Only after 15 months of no rent and $69/SF of capital. It takes many years of a $4 premium to earn that back.
- ◻️ **C.** Go to market — a new lease resets the term and helps the exit cap rate.
  - The renewal also adds five years of term. Longer term has value, but not $80/SF of it.
- ◻️ **D.** Indifferent — both get the space to roughly market rent.
  - They differ by more than 2× in net cash over the window.

**Takeaway:** Price a renewal against the full cost of replacing the tenant: downtime, free rent, TI and commissions. A below-market renewal often beats a market-rate new lease.

**Tips:**
- Count months without rent first; they usually decide it.
- Renewal TI and commissions typically run at a fraction of new-deal costs.
- Weight the comparison by renewal probability when the tenant has not committed.

---

### 8. 25 bps of cap rate or 3% of NOI — which hurts more?
- [ ] `cap-vs-noi-sensitivity` · sensitivity · beginner · multifamily · acquisitions

You are underwriting an apartment building with $2.0M of NOI at a 5.0% cap rate, or $40.0M. A colleague says the two risks to the valuation are about equal: the cap rate coming in 25 bps wider, or NOI coming in 3% light.

- **NOI:** $2,000,000
- **Cap rate:** 5.00%
- **Value:** $40.0M
- **Scenario 1:** cap rate +25 bps
- **Scenario 2:** NOI −3%

**Q: Which scenario takes more off the value?**

- ✅ **A.** The cap rate. +25 bps cuts value about 4.8% ($1.9M); −3% NOI cuts it 3.0% ($1.2M).
  - $2.0M ÷ 5.25% = $38.1M. $1.94M ÷ 5.0% = $38.8M. A 25 bp move on a 5% cap is a 5% change in the divisor.
- ◻️ **B.** NOI — 3% is a bigger number than 0.25%.
  - Compares a relative change with an absolute one. 25 bps is 5% of a 5% cap rate.
- ◻️ **C.** They are the same — both are small changes.
  - They differ by about $700K on a $40M asset.
- ◻️ **D.** It depends on leverage.
  - Leverage changes the equity impact, not the property value. The question is about value.

**Takeaway:** Value moves in proportion to NOI and in inverse proportion to cap rate. The lower the cap rate, the more each basis point costs.

**Tips:**
- Percent value change from a cap move ≈ −(bps change ÷ new cap rate).
- 25 bps is ~5% of value at a 5 cap and ~3% at an 8 cap.
- Convert both shocks to percent-of-value before ranking them.

---

### 9. Three small misses on a development pencil
- [ ] `dev-margin-combined-stress` · sensitivity · advanced · multifamily · development

A ground-up apartment deal budgets $60M of total cost and $3.9M of stabilized NOI ($6.0M revenue, $2.1M expenses), a 6.5% yield on cost against a 5.25% market cap. The sponsor's sensitivity table tests three downsides one at a time — costs +10%, revenue −5%, exit cap +50 bps — and notes that the deal "keeps a double-digit margin in every case."

- **Total cost:** $60.0M
- **Stabilized NOI:** $3.9M ($6.0M revenue − $2.1M expenses)
- **Yield on cost / market cap:** 6.50% / 5.25%
- **Base value / margin:** $74.3M / $14.3M (24% of cost)
- **Downsides tested:** cost +10%, revenue −5%, cap +50 bps

**Q: What is the right conclusion from the stress test?**

- ✅ **A.** Each shock alone leaves a 12–14% margin, but all three together turn the margin negative: about $62.6M of value on $66M of cost. They tend to arrive together, so the combined case is the one to underwrite.
  - Cost only: $74.3M − $66M = $8.3M. Revenue only: NOI $3.6M ÷ 5.25% = $68.6M, margin $8.6M. Cap only: $3.9M ÷ 5.75% = $67.8M, margin $7.8M. Combined: $3.6M ÷ 5.75% = $62.6M vs $66M = −$3.4M. Cost inflation, soft rents and wider caps share causes.
- ◻️ **B.** The sponsor is right — no single miss breaks the deal, so it is resilient.
  - One-at-a-time tables assume the other inputs hold. In a downturn they do not.
- ◻️ **C.** Revenue is the only real risk, because a 5% revenue miss cuts NOI 7.7%.
  - Operating leverage is real, but the cap rate shock costs slightly more margin on its own.
- ◻️ **D.** The 125 bps spread is the cushion, so the deal survives any cap move under 125 bps.
  - The spread protects against cap movement only if cost and NOI hold. With all three moving, yield on cost falls to 5.45%, below the stressed 5.75% cap.

**Takeaway:** Single-variable sensitivities understate development risk because the downsides are correlated. Run a combined scenario and compare stressed yield on cost with the stressed exit cap.

**Tips:**
- Development margin = stabilized value − total cost.
- Fixed expenses turn a 5% revenue miss into a larger NOI miss.
- If stressed yield on cost falls below the stressed cap rate, the margin is gone.

---

### 10. What does 100 bps of rate do to your equity check?
- [ ] `rate-move-loan-proceeds` · sensitivity · intermediate · multifamily · mortgageUw, acquisitions

You have a $24.0M acquisition under contract with $1.5M of NOI. The lender sizes to a 1.25× DSCR on a 30-year amortization. Your model assumed a 6.0% rate. Between signing and rate lock, the quote moves to 7.0%.

- **Purchase price:** $24.0M
- **NOI:** $1,500,000
- **Sizing constraint:** 1.25× DSCR, 30-year amortization
- **Loan constant at 6.0% / 7.0%:** 7.19% / 7.98%

**Q: What happens to loan proceeds and required equity?**

- ✅ **A.** Proceeds fall about 10%, from $16.7M to $15.0M, and the equity check rises by about $1.65M, or more than 20%.
  - Maximum debt service = $1.5M ÷ 1.25 = $1.2M. At 6.0%: $1.2M ÷ 7.19% = $16.7M. At 7.0%: $1.2M ÷ 7.98% = $15.0M. Equity goes from $7.3M to $9.0M. The loan shrinks by a tenth; the equity grows by more than a fifth.
- ◻️ **B.** Proceeds are unchanged — the lender sizes to LTV, and the price has not moved.
  - The prompt says DSCR is the constraint. At 6.0% the loan is already under 70% LTV.
- ◻️ **C.** Proceeds fall about 17%, in line with the rate rising from 6% to 7%.
  - Proceeds follow the loan constant, which includes amortization. The constant rises about 11%, so proceeds fall about 10%.
- ◻️ **D.** Proceeds fall about 1%, matching the 1-point rate change.
  - Confuses percentage points of rate with percent of proceeds.

**Takeaway:** When DSCR sets the loan, proceeds equal allowable debt service divided by the loan constant. A rate move hits proceeds about in proportion to the constant, and the equity check absorbs the entire dollar change.

**Tips:**
- Max loan = (NOI ÷ DSCR) ÷ loan constant.
- Work out which constraint binds — DSCR, LTV or debt yield — before stressing rates.
- Express a proceeds shortfall as a percent of equity, since equity has to fund it.
