# Question candidates — 2026-12-06

Ten candidate situational questions aimed at the thinnest parts of the bank. Nothing here is wired into the app: mark each `[x]` approve / `[r]` reject / leave `[ ]` and the approved ones can be converted to `src/quiz/situational/<id>.ts` and registered.

## Where the bank is thin

Counted from the 71 situational cases in `src/quiz/situational/` (the shipped bank). The `question_submissions` table could not be read — the `learncre` Supabase project is paused — so community-submission approval counts are not included.

| Dimension | Well covered | Thin |
| --- | --- | --- |
| Category | deal-process 21, document-literacy 13, investment-thesis 9 | **absorption 1**, **comp-selection 2**, **lease-econ 2**, **sensitivity 2** |
| Difficulty | advanced 34, intermediate 33 | **beginner 4** |
| Asset class | multifamily 11, office 9, mixed 8 | **hotel 1**, **retail 2**, **industrial 3** |
| Role | acquisitions 40, assetManagement 31, portfolioMgmt 25 | **development 9** (mortgageUw 19) |
| Doc type (document-literacy) | loan 4, lpa 4, lease 3, construction 3 | **psa 1**, **om 0** |

What this batch adds: absorption +2, comp-selection +2, lease-econ +2, sensitivity +2, document-literacy +2 (one OM, one PSA); beginner +4; hotel +1, retail +2, industrial +2; development-tagged +2.

**These are new angles, not rewordings.** The bank counts above have not moved since late September, so earlier batches kept returning to the same handful of ideas (gross vs. net absorption, net effective rent, "50 bps of cap vs. 5% of NOI", hotel comp sets, percentage-rent breakpoints). Each topic below was checked against the roughly 500 earlier drafts and against the shipped bank and does not appear in either.

---

### 1. [ ] 70% leased — but which 70%?
*absorption · beginner · multifamily · development/assetManagement* — proposed id `leaseup-unit-mix-stall`

Your 240-unit development is eight months into lease-up and 70% leased, averaging 21 leases a month. The weekly report shows the total. You ask for the split by unit type. Stabilization is 93% (224 units).

- **Studios:** 57 of 60 leased (about 7 a month)
- **One-bedrooms:** 99 of 120 leased (about 12 a month)
- **Two-bedrooms:** 12 of 60 leased (1.5 a month)
- **Total:** 168 of 240 leased; 56 more needed to stabilize

**Q: At current trends, how far away is stabilization?**

- ✅ **About 21 months — only 24 studios and one-beds are left, so at least 32 of the remaining leases have to be two-bedrooms.** Even if every studio and one-bed leases, you reach 192. The other 32 must come from two-beds, which lease at 1.5 a month: 32 ÷ 1.5 ≈ 21 months. The building-wide pace is about to collapse to the two-bedroom pace unless that product is repriced or repositioned.
- ◻️ **Under 3 months — 56 units at 21 a month.** Treats units as interchangeable. Most of the 21-a-month pace came from unit types that are nearly sold out.
- ◻️ **About 5 months — cut the pace in half to be conservative.** A haircut on the wrong number is still the wrong number. The constraint is a specific unit type, not general slowing.
- ◻️ **It is effectively stabilized — studios and one-beds are 87% leased and they are the core product.** Two-bedrooms are a quarter of the units and a larger share of the rent. The lender's and the pro forma's test is on the whole building.

**Takeaway:** A lease-up pace is an average across products. Always split it by unit type — the slowest type that you still need sets the stabilization date.

### 2. [ ] The new park is 80% pre-leased — good news for the submarket?
*absorption · intermediate · industrial · acquisitions/development* — proposed id `preleasing-from-within-submarket`

A 1.0M SF spec industrial park is delivering 80% pre-leased, and the broker calls it proof of deep demand. You own older buildings nearby. Reading the tenant list, 600K SF of the pre-leasing is tenants moving out of 500K SF in existing buildings in the same submarket; the other 200K SF is tenants new to the submarket.

- **Submarket before delivery:** 20.0M SF, 6.0% vacant (1.2M SF)
- **New park:** 1.0M SF, 800K SF pre-leased
- **Pre-leased to relocating local tenants:** 600K SF (vacating 500K SF)
- **Pre-leased to tenants new to the submarket:** 200K SF

**Q: Where does submarket vacancy land once the tenants have moved?**

- ✅ **About 9.0% — net absorption is only 300K SF against 1.0M SF delivered.** Occupied space grows by 800K − 500K = 300K SF. Vacant space = 1.2M + 1.0M − 0.3M = 1.9M SF on 21.0M SF = 9.0%. Check: 200K empty in the new park + 1.2M existing + 500K of backfill space = 1.9M. The new park is healthy; the vacancy shows up in buildings like yours.
- ◻️ **About 6.7% — only the park's 200K SF of unleased space is added.** Counts the new vacancy and forgets the 500K SF the relocating tenants leave behind.
- ◻️ **About 2.0% — 800K SF of leasing comes off 1.2M SF of vacancy.** Treats pre-leasing as net absorption and ignores that the park itself adds 1.0M SF of inventory.
- ◻️ **About 10.5% — all 1.0M SF of new supply is added to vacancy.** Ignores the real growth: 200K SF of new tenants and 100K SF of expansion by the relocating ones.

**Takeaway:** Pre-leasing tells you about the new building. Net absorption tells you about the market. Ask where the tenants are coming from before reading pre-leasing as demand.

### 3. [ ] $210K a door looks cheaper — is it?
*comp-selection · beginner · multifamily · acquisitions* — proposed id `price-per-unit-vs-per-sf`

You're pricing a 100-unit apartment community of mostly two- and three-bedroom units, offered at $24.0M. A colleague says it is overpriced because the newest sale in the submarket traded at only $210K per unit.

- **Subject:** 100 units, 1,050 SF average, $24.0M = $240K/unit, $229/SF
- **Comp A:** 150 units, 620 SF average (studios and one-beds), $31.5M = $210K/unit, $339/SF
- **Comp B:** 90 units, 1,000 SF average, $21.6M = $240K/unit, $240/SF

**Q: What do the comps say about the asking price?**

- ✅ **It is in line with Comp B, the only comp with similar units — $240K/unit on both, and slightly lower per SF ($229 vs. $240).** Price per unit only compares across similar unit sizes, and price per SF only compares across similar unit mixes. Comp A is a different product on both measures.
- ◻️ **Overpriced by about 14% — $240K against Comp A's $210K per door.** A 620 SF unit earns less rent than a 1,050 SF unit. A lower price per door for smaller doors is not a discount.
- ◻️ **Overpriced by about 7% — the comps average $225K per unit.** Averaging a like comp with an unlike one just imports half of the error.
- ◻️ **Underpriced by about a third — Comp A's $339/SF implies $35.6M.** Small units rent for more per SF, so they sell for more per SF. Applying a studio's price per SF to family-size units overstates value.

**Takeaway:** Per-unit and per-SF prices are both shortcuts for rent. They only work when the comp's units look like yours — check average unit size before quoting either one.

### 4. [ ] The best comp sold free of management
*comp-selection · advanced · hotel · acquisitions/portfolioMgmt* — proposed id `hotel-encumbered-vs-unencumbered-comp`

You're bidding on a 220-key full-service hotel. It is operated by the brand under a management agreement with 17 years remaining and no right to terminate on a sale. The seller's broker guides to $310K per key, "in line with the most recent trade."

- **Comp A:** 240 keys, $310K/key — franchised, sold unencumbered by management; buyer installed its own operator
- **Comp B:** 200 keys, $262K/key — brand-managed, 15 years remaining, no termination on sale
- **Comp C:** 260 keys, $255K/key — brand-managed, 20+ years remaining
- **Guidance:** $310K/key = $68.2M

**Q: Which comps should anchor your price per key?**

- ✅ **B and C — about $255–262K per key, or roughly $56–58M. Comp A carries a premium for being unencumbered that the subject cannot deliver.** A buyer of A could choose the operator, renegotiate fees and change the business plan; that widens the buyer pool and raises the price. In this set the gap is about 20%. The subject comes with its manager attached for 17 years, like B and C.
- ◻️ **A — the most recent trade is the best evidence of today's market.** Recency does not fix a difference in what was sold. A is evidence for an unencumbered hotel.
- ◻️ **Average all three — about $276K per key, or $60.7M.** Blends two comparable sales with one that is not, and overpays by the share of A's premium you let in.
- ◻️ **Price above A — long-term brand management is a credit enhancement, like a long lease.** A management agreement is not a lease: the owner keeps the operating risk and pays the fees. Long, non-terminable agreements narrow the buyer pool.

**Takeaway:** For hotels, "what conveyed" includes the operator. Sort sale comps into encumbered and unencumbered before comparing price per key.

### 5. [ ] The tenant wants four more months
*lease-econ · intermediate · industrial · assetManagement* — proposed id `holdover-rent-as-leverage`

A 100,000 SF warehouse tenant's lease expires in two months. Its new building is running late and it asks to stay four extra months at the current rent. You have no replacement tenant yet; brokers expect about six months of downtime once the space is empty.

- **In-place rent:** $8.00/SF NNN ($66,667 a month)
- **Market rent:** $10.00/SF NNN
- **Holdover clause:** 150% of base rent, month-to-month
- **Request:** 4 months at current rent
- **Expected downtime after vacancy:** about 6 months

**Q: What is the best response?**

- ✅ **Sign a fixed four-month extension at or near the holdover rate, with a firm end date, and keep marketing the space.** At 150% the four months are worth $400K against $267K at the flat rate. The space would have been empty anyway, the clause sets the price, and a firm end date lets you promise delivery to the next tenant.
- ◻️ **Agree at the current rent — it is only four months and goodwill matters.** The tenant is leaving, so there is no relationship to protect, and the lease already prices this exact situation. You give up about $133K.
- ◻️ **Refuse and require the tenant out at expiry so marketing can start clean.** You can market during the extension. Refusing trades four months of premium rent for four more months of vacancy.
- ◻️ **Say nothing and let the tenant hold over month-to-month at 150%.** The rent is the same but you no longer control the exit date, so you cannot commit a delivery date to a replacement tenant.

**Takeaway:** A holdover clause is leverage for negotiating a short extension, not a goal in itself. Take the premium, fix the end date, keep leasing.

### 6. [ ] Ten-year lease, or eighteen months?
*lease-econ · intermediate · retail · acquisitions/assetManagement* — proposed id `sales-kickout-firm-term`

A lifestyle center you're underwriting has a 12,000 SF restaurant at the end of lease year 3 of a 10-year lease. The seller's model runs its rent through year 10. The lease lets the tenant terminate if year-4 gross sales are below $4.0M, by notice within 90 days after year 4, effective six months later.

- **Rent:** $30/SF NNN ($360,000 a year)
- **Sales threshold:** $4.0M ($333/SF)
- **Sales history:** $3.9M, $3.7M, $3.5M ($292/SF last year)
- **Your cap rate:** 6.5% — the rent is $5.5M of the price if capitalized

**Q: How should you underwrite this lease?**

- ✅ **As roughly 18 months of firm income, then a likely vacancy: downtime, re-tenanting costs and market rent.** Sales are 12.5% under the threshold and falling, so the tenant will almost certainly have the right, and a tenant with declining sales has reason to use it or to trade it for a rent cut. Capitalize only what is firm; model the rest as a rollover with a probability on it.
- ◻️ **For the full ten years — the option is the tenant's, and tenants rarely abandon built-out space.** That prices $360K a year as contractual when the tenant can walk. At a 6.5% cap it puts $5.5M of value on an option held by the other side.
- ◻️ **As vacant today — a lease with a kick-out is not a lease.** Too harsh. About 18 months of rent is contractual, and the tenant may stay at a renegotiated rent. Value the firm term and weight the rest.
- ◻️ **For the full term, with 50 bps added to the cap rate for the whole center.** Spreads one tenant's specific, datable risk across every other lease, and still gets this lease's cash flow wrong.

**Takeaway:** A lease is only as long as its earliest termination right. Read for sales kick-outs, compare the threshold with actual sales, and underwrite to the firm term.

### 7. [ ] Nothing changed at the property — why is the loan in a cash trap?
*sensitivity · intermediate · multifamily · mortgageUw/assetManagement* — proposed id `io-burnoff-dscr`

A $30.0M loan at a fixed 6.0% is interest-only for three years, then amortizes on a 30-year schedule. NOI is $2.52M and is flat. The loan agreement traps cash if DSCR falls below 1.20x, tested on actual debt service.

- **Loan:** $30.0M at 6.0%
- **Interest-only debt service:** $1.80M a year
- **Amortizing debt service:** about $2.16M a year (7.19% constant)
- **NOI:** $2.52M, flat
- **Cash trap trigger:** DSCR below 1.20x

**Q: What happens the month the interest-only period ends?**

- ✅ **DSCR drops from 1.40x to about 1.17x, the cash trap trips, and cash flow after debt service roughly halves.** $2.52M ÷ $2.16M = 1.17x. Cash after debt service falls from $720K to about $360K. NOI needed only about 3% growth over three years to stay above 1.20x — flat was not enough.
- ◻️ **Nothing — DSCR stays at 1.40x because coverage is measured on interest.** Some tests are written that way, but this one says actual debt service. Read the definition; it decides the answer.
- ◻️ **DSCR falls to about 0.90x — principal adds $1.0M a year ($30M over 30 years).** Level-payment amortization is back-loaded. First-year principal is about $370K, not $1.0M.
- ◻️ **DSCR falls to 1.17x, but it does not matter — principal paydown builds equity, it is not a cost.** True for returns over the whole hold, irrelevant to the covenant and to distributable cash. The trap is triggered by the payment, whatever it is made of.

**Takeaway:** The end of interest-only is a scheduled shock. Run every DSCR covenant on the amortizing payment on day one and know how much NOI growth the business plan needs just to stand still.

### 8. [ ] Same deal, shorter hold — what happens to the return?
*sensitivity · beginner · mixed · acquisitions/portfolioMgmt* — proposed id `round-trip-costs-vs-hold-period`

You're buying a stabilized asset for $20.0M with no debt. It yields 6.0% on price and both NOI and value grow 3% a year. Closing costs are 1.5% going in and selling costs are 2.5% going out. The plan was a five-year hold; a partner suggests selling after two years instead "since the return is the same every year."

- **Price:** $20.0M, 6.0% yield, 3% annual growth
- **Acquisition costs:** 1.5% ($300K)
- **Selling costs:** 2.5% of sale price
- **Unlevered IRR before any costs:** 9.0% for any hold period

**Q: After transaction costs, how do the two holds compare?**

- ✅ **About 8.2% over five years against about 6.9% over two — the same 4% of round-trip costs is spread over fewer years.** A quick check: 4% ÷ 5 years ≈ 0.8 points of drag; 4% ÷ 2 years ≈ 2 points. The property performs identically; the short hold just pays the toll over less time.
- ◻️ **The same, about 9% — yield plus growth does not depend on the hold period.** True before costs. Costs are a fixed amount per round trip, so their annual drag depends entirely on the hold.
- ◻️ **The two-year hold is higher — getting capital back sooner always raises IRR.** Sooner helps only if there is a gain to bring forward. Here the gain per year is constant and the costs are not.
- ◻️ **Both fall to about 5% — 9% less 4% of costs.** The 4% is paid once per round trip, not every year.

**Takeaway:** Transaction costs are a fixed toll. Divide the round-trip cost by the hold period for a quick read on annual drag — short holds need a real value-creation event to pay for it.

### 9. [ ] "100% leased" — to whom?
*document-literacy (OM) · beginner · retail · acquisitions* — proposed id `om-seller-master-lease`

An offering memorandum for a 60,000 SF strip center says "100% leased" and shows NOI of $1,500,000. The asking price is $23.1M, a 6.5% cap rate. A footnote to the rent roll reads:

> *Suites 110, 115 and 140 (9,000 SF) are leased to an affiliate of Seller under a master lease at $28.00/SF NNN for a term of twelve (12) months commencing on the Closing Date.*

- **Master-lease rent:** 9,000 SF × $28 = $252,000 (17% of NOI)
- **Average rent on the other shop space:** $24/SF NNN
- **Asking price:** $23.1M at 6.5%

**Q: How should the master lease be treated?**

- ✅ **As vacant space with a one-year, $252K rent credit from the seller — do not capitalize it.** Real in-place NOI is $1,248,000, which is $19.2M at a 6.5% cap. Capitalizing the master lease puts about $3.9M of price on $252K of cash. You will also carry the lease-up cost, and the market evidence is $24, not $28.
- ◻️ **Like any other lease — it is signed and the rent is due.** It is signed by the party selling you the building, for 12 months, on space no tenant has taken. That is seller financing of the price, not tenancy.
- ◻️ **Keep it in NOI but mark the rent down to $24.** Fixes the rate and misses the point: a 12-month income stream is still being capitalized as if it were permanent.
- ◻️ **Fine, so long as the seller escrows the 12 months of rent at closing.** An escrow solves the credit risk on $252K. It does nothing about the $3.9M of value attributed to it.

**Takeaway:** "Leased" in an OM is not the same as "occupied by a tenant". Read the rent roll footnotes for master leases and seller guarantees, and price them as a credit, not as income.

### 10. [ ] The rep was false — what can you recover?
*document-literacy (PSA) · advanced · office · acquisitions* — proposed id `psa-rep-survival-basket-cap`

You closed on a $40.0M office building. In month 4 you find an open code violation the seller had notice of ($35,000 to cure). In month 5 you find an undisclosed lease amendment granting a tenant free rent worth $820,000. Both contradict seller representations, and you give notice of both in month 5. The PSA says:

> *Seller's representations shall survive Closing for six (6) months. Seller shall have no liability for any breach unless Purchaser's aggregate damages exceed $50,000 (the "Basket"), in which event Seller shall be liable from the first dollar; provided that Seller's aggregate liability shall in no event exceed $600,000 (the "Cap").*

- **Damages:** $35,000 + $820,000 = $855,000
- **Survival period:** 6 months (notice given in month 5)
- **Basket:** $50,000, first-dollar once exceeded
- **Cap:** $600,000 (1.5% of price)

**Q: What is the most the buyer can recover from the seller?**

- ✅ **$600,000 — the claims are timely and clear the basket together, so recovery runs from the first dollar up to the cap.** Damages are measured in aggregate: $855K is over $50K, so the full amount counts, and the cap then limits it to $600K. The other $255K is the buyer's loss.
- ◻️ **$855,000 — the seller is liable from the first dollar.** "First dollar" describes how the basket works once it is exceeded. The cap still applies.
- ◻️ **$550,000 — the cap less the basket.** This basket is a threshold, not a deductible. Once passed, nothing is subtracted.
- ◻️ **Nothing — representations merge into the deed at closing.** That is the default rule the survival clause exists to override, here for six months. A claim noticed in month 7 would have been lost.

**Takeaway:** Three terms decide what a seller's reps are worth: how long they survive, the basket, and the cap. Diligence has to find anything larger than the cap before closing — and check that the selling entity will still have money to pay a claim.
