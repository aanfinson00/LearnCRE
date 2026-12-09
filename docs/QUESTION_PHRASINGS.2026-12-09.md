# Question bank — gap fill, 2026-12-09

Ten draft phrasings for the thinnest parts of the shipped situational bank
(`src/quiz/situational/`, 72 cases). These are drafts to review, not code yet.

The ~600 titles drafted on earlier `claude/upbeat-meitner-*` branches were
checked so these don't repeat them. Topics not covered before: hotel
management-contract termination, OM footnotes about self-managed NOI,
absorption scaled to inventory, industrial outdoor storage (IOS) comps, CAM
caps, rate-cap strikes, early-termination options, retail closures in
bankruptcy, and portfolio-allocated hotel comps.

## Where the bank is thin (unchanged since 2026-12-08: earlier drafts are not merged)

| Dimension | Thin spots (count of shipped cases) | Compare to |
|---|---|---|
| Category | absorption **1** · comp-selection **2** · lease-econ **2** · sensitivity **2** | deal-process 21, document-literacy 13 |
| Difficulty | beginner **4** | intermediate 33, advanced 34 |
| Asset class | hotel **1** · retail **2** · industrial **3** | multifamily 11, office 9 |
| Role tag | development **9** | acquisitions 40, assetManagement 31 |
| Doc type (doc-literacy) | om **0** · psa **1** | loan 4, lpa 4 |

| # | Title | Category | Asset | Difficulty | Gaps hit |
|---|---|---|---|---|---|
| 1 | The manager comes with the hotel. What does it cost to fire them? | pricing | hotel | advanced | hotel |
| 2 | The OM's NOI is missing something | document-literacy (om) | retail | beginner | om, retail, beginner |
| 3 | Which market is actually tightening? | absorption | industrial | beginner | absorption, industrial, beginner, development |
| 4 | How do you price a yard? | comp-selection | industrial | intermediate | comp-selection, industrial |
| 5 | How much CAM does the cap leave on the table? | lease-econ | retail | intermediate | lease-econ, retail |
| 6 | SOFR blew through the strike. What's DSCR? | sensitivity | multifamily | intermediate | sensitivity |
| 7 | What do five points of vacancy cost? | sensitivity | retail | beginner | sensitivity, retail, beginner, development |
| 8 | Does the termination fee make you whole? | lease-econ | office | advanced | lease-econ |
| 9 | Two chains go bankrupt. Where does vacancy land? | absorption | retail | beginner | absorption, retail, beginner, development |
| 10 | The comp's price came from a portfolio deal | comp-selection | hotel | intermediate | comp-selection, hotel |

All math below has been checked.

---

### 1. The manager comes with the hotel. What does it cost to fire them?
*pricing · hotel · advanced · roles: acquisitions, assetManagement*

You're bidding on a 180-key full-service hotel. It is operated under a third-party management agreement with 8 years left. The agreement binds a buyer. You plan to bring in your own operator. The agreement lets the owner terminate without cause by paying 3× the trailing-12-month management fees.

- **Asking price:** $36.0M ($200K/key)
- **Total revenue (T-12):** $18.0M
- **Base fee:** 3% of revenue = $540K
- **Incentive fee (T-12):** $260K
- **Termination fee:** 3× T-12 fees

**Q: How should the termination right change your bid?**

- ✅ **Cut about $2.4M from what you'd pay for the hotel without the contract (roughly $33.6M, or about $187K/key).** T-12 fees are $800K, so termination costs $2.4M in cash at or after closing. That is part of your basis.
- ◻️ **No change. The fees are already deducted in NOI.** (The ongoing fees are, and your new operator will charge fees too. The one-time termination payment is a separate cost on top.)
- ◻️ **Cut $800K, one year of fees.** (That's the annual fee load, not the 3× termination payment.)
- ◻️ **No change. It's the seller's contract, so the seller pays to exit.** (The agreement binds a buyer. Unless the PSA requires the seller to deliver the hotel free of the contract, the cost becomes yours.)

**Takeaway:** In hotels, a management or franchise agreement that binds a buyer is a liability that transfers with the hotel. Price the hotel as delivered, including the cost of getting out of the agreement.

---

### 2. The OM's NOI is missing something
*document-literacy (docType: om) · retail · beginner · roles: acquisitions, mortgageUw*

> **Offering Memorandum — Financial Summary, footnote 4**
> "NOI is presented on an owner-operated basis. The current owner self-manages
> the Property; accordingly, no management fee is reflected. Capital reserves
> are excluded."

A 100,000 SF neighborhood center is marketed at $20.0M, described as a "6.0% cap on in-place NOI of $1.20M." Effective gross income is $2.0M. Institutional buyers in this market underwrite a 3% management fee and $0.15/SF in reserves.

- **Asking price:** $20.0M
- **OM NOI:** $1.20M
- **EGI:** $2.0M
- **Market management fee:** 3% of EGI
- **Market reserves:** $0.15/SF

**Q: What cap rate are you actually buying at?**

- ✅ **About 5.6%.** Subtract the $60K management fee and $15K in reserves. Normalized NOI is $1.125M, and $1.125M ÷ $20.0M = 5.63%.
- ◻️ **6.0%, as marketed.** (Takes the OM's NOI at face value. Footnote 4 says it leaves out two normal costs.)
- ◻️ **About 5.7%.** (Deducts the management fee but forgets the reserves.)
- ◻️ **About 6.4%.** (Adds the $75K instead of subtracting it.)

**Takeaway:** Read the OM's footnotes before the cap rate. "Owner-operated" and "excludes reserves" mean NOI is overstated compared with how any buyer or lender will underwrite it.

---

### 3. Which market is actually tightening?
*absorption · industrial · beginner · roles: acquisitions, development, portfolioMgmt*

You're choosing between two industrial markets for a spec development. The broker leads with Market A's "2 million SF of absorption, nearly triple Market B."

- **Market A:** 200M SF inventory · 2.0M SF net absorption · 3.0M SF delivered
- **Market B:** 40M SF inventory · 0.8M SF net absorption · 0.4M SF delivered
- Both markets started the year at 6% vacancy

**Q: Which market tightened this year?**

- ✅ **Market B.** It absorbed 2% of its stock against 1% new supply, so vacancy fell about 1 point. Market A absorbed 1% of its stock against 1.5% new supply, so vacancy rose about half a point.
- ◻️ **Market A.** It absorbed more square feet. (Raw SF favors big markets. Compare absorption with supply and with the market's size.)
- ◻️ **Both.** Absorption was positive in each. (Positive absorption can still lose to deliveries.)
- ◻️ **Neither. You need rent growth to tell.** (Rents help confirm it, but absorption against supply already shows which way vacancy moved.)

**Takeaway:** Scale absorption to inventory and compare it with deliveries. A big absorption number in a big market can still mean vacancy is rising.

---

### 4. How do you price a yard?
*comp-selection · industrial · intermediate · roles: acquisitions*

You're underwriting an industrial outdoor storage (IOS) site. It's 8 acres, 85% paved and usable (6.8 usable acres), with a 12,000 SF maintenance shop. Tenants lease the yard for truck and trailer parking. The shop is incidental.

- **Comp 1:** 50,000 SF warehouse on 4 acres — $9.0M ($180/SF of building)
- **Comp 2:** IOS, 5 usable acres, 8,000 SF shop — $6.0M ($1.2M/usable acre)
- **Comp 3:** IOS, 10 gross acres, 6 usable — $7.2M ($720K/gross acre, $1.2M/usable acre)
- **Comp 4:** 10 acres of raw, unentitled land — $3.0M

**Q: What's the most defensible way to value the subject?**

- ✅ **$ per usable acre from Comps 2 and 3: about $1.2M × 6.8 ≈ $8.2M.** The income comes from usable yard, so that's the unit to compare.
- ◻️ **$ per building SF from Comp 2: $750 × 12,000 ≈ $9.0M.** (The shop is incidental. Dividing by building SF puts the land's value on the building.)
- ◻️ **$ per gross acre from Comp 3: $720K × 8 ≈ $5.8M.** (Gross acres ignore how much of each site can be used. Comp 3 is only 60% usable and the subject is 85%.)
- ◻️ **Comp 1 adjusted for size.** (A warehouse is a different product with a different income source.)

**Takeaway:** Pick the unit the income is earned on. For IOS that's usable acres, not building SF or gross land.

---

### 5. How much CAM does the cap leave on the table?
*lease-econ · retail · intermediate · roles: assetManagement, acquisitions*

Your in-line shop tenants (40,000 SF total) have leases that cap growth in controllable CAM at 5% per year, compounding, from a Year 1 base. Controllable CAM was $6.00/SF in Year 1. Snow removal, security, and landscaping contracts have been rising 8% per year.

- **In-line GLA:** 40,000 SF
- **Year 1 controllable CAM:** $6.00/SF
- **Lease cap:** 5%/yr, compounding
- **Actual growth:** 8%/yr

**Q: How much controllable CAM does the landlord fail to recover in Year 3?**

- ✅ **About $15K.** Actual cost is $6.00 × 1.08² = $7.00/SF. The cap allows $6.00 × 1.05² = $6.62/SF. The $0.38/SF gap × 40,000 SF ≈ $15.3K.
- ◻️ **$0. CAM is a pass-through.** (The cap limits what tenants pay. The landlord covers anything above it.)
- ◻️ **About $7K.** (Applies only one year of the 3-point gap. The gap compounds.)
- ◻️ **About $22K.** (That's Years 2 and 3 combined, not Year 3 alone.)

**Takeaway:** A CAM cap turns part of a "pass-through" into a fixed cost for the landlord. If costs grow faster than the cap, the leakage grows every year. Underwrite it.

---

### 6. SOFR blew through the strike. What's DSCR?
*sensitivity · multifamily · intermediate · roles: mortgageUw, assetManagement*

A $30M interest-only floating-rate loan on a multifamily property pays SOFR + 3.00%. The borrower bought a SOFR cap at a 5.00% strike. SOFR was 4.30% at closing and is now 5.50%. The cap expires in 10 months, and the loan matures in 24.

- **Loan:** $30.0M, interest-only
- **Spread:** SOFR + 3.00%
- **Cap strike:** 5.00% (10 months left)
- **SOFR today:** 5.50%
- **NOI:** $2.70M

**Q: What is DSCR today?**

- ✅ **About 1.13x.** The cap limits SOFR at 5.00%, so the all-in rate is 8.00%. Interest is $2.40M, and $2.70M ÷ $2.40M = 1.125x.
- ◻️ **About 1.06x.** (Uses 8.50%, ignoring the cap. That's the number to worry about when the cap expires in 10 months.)
- ◻️ **About 1.23x.** (Uses SOFR at closing, 4.30%.)
- ◻️ **About 1.80x.** (Uses the 5.00% strike and forgets the spread.)

**Takeaway:** A rate cap limits the index, not the spread. A cap that expires before the loan does is a scheduled shock. Run DSCR with and without the cap.

---

### 7. What do five points of vacancy cost?
*sensitivity · retail · beginner · roles: acquisitions, development*

You're valuing a strip center. Gross potential rent is $2.0M. Operating expenses are $700K, and they mostly don't change with occupancy. Your model assumes 5% vacancy. Your partner thinks 10% is more realistic. You apply a 6.0% cap either way.

- **GPR:** $2.0M
- **Opex (fixed):** $700K
- **Cap rate:** 6.0%
- **Vacancy:** 5% vs. 10%

**Q: How much value does the extra 5 points of vacancy take off?**

- ✅ **About $1.67M (≈8%).** NOI goes from $1.20M to $1.10M. Value goes from $20.0M to $18.3M. Fixed expenses mean a 5% revenue cut becomes an 8% NOI cut.
- ◻️ **About $1.0M (5%).** (Assumes value moves one-for-one with vacancy. Fixed costs make the NOI change bigger.)
- ◻️ **$100K.** (That's the NOI change, not the value change. Divide by the cap.)
- ◻️ **About $2.0M (10%).** (Confuses the 10% vacancy level with the 5-point change.)

**Takeaway:** When expenses are fixed, NOI moves more than revenue does, and value moves with NOI. A small change to the vacancy assumption can move value a lot.

---

### 8. Does the termination fee make you whole?
*lease-econ · office · advanced · roles: assetManagement, acquisitions*

A tenant signs a 10-year, 20,000 SF office lease at $40/SF. You fund $60/SF in TI and $15/SF in leasing commissions. The tenant can terminate at the end of Year 5 by paying unamortized TI and LC (straight-line, no interest) plus 4 months of rent. If they leave, you expect 12 months of downtime and the same TI and LC for a new tenant.

- **Rent:** $40/SF
- **TI + LC at signing:** $75/SF
- **Termination fee:** unamortized TI/LC + 4 months' rent
- **Re-leasing:** 12 months downtime, $60 TI, $15 LC

**Q: If the tenant exercises, does the fee cover your cost?**

- ✅ **No. It covers less than half.** The fee is $37.50 + $13.33 ≈ $51/SF (about $1.0M). Re-leasing costs $40 + $60 + $15 = $115/SF (about $2.3M). You're short about $64/SF, roughly $1.3M.
- ◻️ **Yes. It repays every dollar you haven't recovered.** (It repays the old deal's sunk costs. It doesn't pay for downtime or the new tenant's TI and LC.)
- ◻️ **Roughly. The new tenant's rent offsets the gap.** (New rent replaces old rent. It doesn't refund the downtime or the new capital.)
- ◻️ **It doesn't matter. Tenants rarely exercise.** (They exercise when it's cheap for them, which is usually when the market is weak and re-leasing is hardest.)

**Takeaway:** Price a termination option against the cost of replacing the tenant, not the cost of the original deal. Push for amortization with interest, more months of rent, and a long notice period.

---

### 9. Two chains go bankrupt. Where does vacancy land?
*absorption · retail · beginner · roles: assetManagement, development*

A 12.0M SF retail submarket is 6.0% vacant. Two national chains file for bankruptcy and reject their leases, returning 360,000 SF this year. Apart from that, demand is healthy: you expect +120,000 SF of net absorption from other tenants. No new retail is being built.

- **Inventory:** 12.0M SF
- **Vacancy today:** 6.0% (720K SF)
- **Space returned in bankruptcy:** 360K SF
- **Other net absorption:** +120K SF
- **Deliveries:** none

**Q: Where is vacancy at year-end?**

- ✅ **About 8.0%.** 720K + 360K − 120K = 960K vacant SF on 12.0M SF. Reported net absorption for the year will be −240K SF.
- ◻️ **About 9.0%.** (Adds the closures but forgets the 120K SF other tenants absorbed.)
- ◻️ **About 5.0%.** (Counts only the healthy absorption. Rejected leases come back as vacant space this year.)
- ◻️ **6.0%. The leases run until they expire.** (In bankruptcy the tenant can reject the lease and hand the space back early.)

**Takeaway:** Closures count as negative absorption. The rest of the market can look healthy while the total goes negative, so check what's driving the number.

---

### 10. The comp's price came from a portfolio deal
*comp-selection · hotel · intermediate · roles: acquisitions, mortgageUw*

You're pricing a 140-key select-service hotel. The seller is asking $23.8M ($170K/key). The seller's broker points to the closest comp: a 150-key hotel of the same brand down the street, recorded at $27.0M ($180K/key). That hotel sold as one of six in a $180M portfolio. The buyer and seller set each hotel's price in the deal documents.

- **Subject ask:** $170K/key
- **Comp recorded price:** $180K/key
- **Portfolio:** 6 hotels, $180M total
- **Price split:** set by the parties in the deal documents

**Q: How much weight should the comp carry?**

- ✅ **Low. Use it as a reference point and check it against single-hotel trades and an income approach.** In a portfolio deal, each hotel's price is set by the parties, often for transfer-tax, loan, or tax-basis reasons. It isn't what a buyer would pay for that hotel alone.
- ◻️ **Full weight. It's a recorded price.** (A recorded number isn't the same as a market price for that hotel.)
- ◻️ **Full weight after a standard 5–10% portfolio discount.** (No standard adjustment exists. You don't know which way the split was skewed.)
- ◻️ **Zero. Portfolio deals are never usable.** (Too extreme. The total portfolio price and the hotel's income still tell you something.)

**Takeaway:** Ask how each comp's price was set. A price split across a portfolio is a negotiated number, not a single-asset market price.
