# Question bank — gap fill, 2026-12-08

Ten draft phrasings aimed at the thinnest parts of the shipped situational bank
(`src/quiz/situational/`, 71 cases). These are drafts to review, not yet code.

## Where the bank is thin

| Dimension | Thin spots (count of shipped cases) | Compare to |
|---|---|---|
| Category | absorption **1** · comp-selection **2** · lease-econ **2** · sensitivity **2** | deal-process 21, document-literacy 13 |
| Difficulty | beginner **4** | intermediate 33, advanced 34 |
| Asset class | hotel **1** · retail **2** · industrial **3** | multifamily 11, office 9 |
| Role tag | development **9** | acquisitions 40, assetManagement 31 |
| Doc type (doc-literacy) | psa **1** | loan 4, lpa 4 |

Each draft below targets at least two of these gaps. All math has been checked.

| # | Title | Category | Asset | Difficulty | Gaps hit |
|---|---|---|---|---|---|
| 1 | What does the spec delivery do to vacancy? | absorption | industrial | beginner | absorption, industrial, beginner, development |
| 2 | Direct vacancy fell. Is the market healing? | absorption | office | intermediate | absorption |
| 3 | Which retail comp is worth the most weight? | comp-selection | retail | intermediate | comp-selection, retail |
| 4 | Is the comp really cheaper per key? | comp-selection | hotel | advanced | comp-selection, hotel |
| 5 | What is this lease actually worth per foot? | lease-econ | industrial | beginner | lease-econ, industrial, beginner |
| 6 | Free month or lower rent? | lease-econ | multifamily | intermediate | lease-econ |
| 7 | Where should the diligence hours go? | sensitivity | multifamily | intermediate | sensitivity |
| 8 | How far can occupancy fall? | sensitivity | office | advanced | sensitivity |
| 9 | What cap rate are you really paying for the hotel? | pricing | hotel | intermediate | hotel |
| 10 | The lender walked on Day 31. Is the deposit gone? | document-literacy (psa) | mixed | beginner | psa, beginner |

---

### 1. What does the spec delivery do to vacancy?
*absorption · industrial · beginner · roles: development, acquisitions*

An industrial submarket has 20.0M SF of inventory and 6.0% vacancy. A 1.5M SF speculative building delivers this quarter with no pre-leasing. Net absorption has run about 250,000 SF per quarter and you expect the same this quarter.

- **Inventory (before delivery):** 20.0M SF
- **Vacancy:** 6.0%
- **Spec delivery:** 1.5M SF, 0% pre-leased
- **Net absorption:** 250K SF / quarter

**Q: What is submarket vacancy at the end of the delivery quarter?**

- ✅ **About 11.4%.** Vacant SF = 1.2M + 1.5M − 0.25M = 2.45M, on a new base of 21.5M SF.
- ◻️ **About 13.5%.** Divides 2.7M by the old 20.0M base and skips the quarter's absorption.
- ◻️ **About 12.6%.** Right base, but forgets the 250K SF absorbed during the quarter.
- ◻️ **About 6.0%.** Assumes the new building leases up right away, so the vacancy rate doesn't change.

**Takeaway:** New supply changes both the vacant SF and the denominator. Update both before you quote a vacancy rate.

---

### 2. Direct vacancy fell. Is the market healing?
*absorption · office · intermediate · roles: assetManagement, acquisitions*

A broker's quarterly report on a CBD office submarket leads with "direct vacancy down 50 bps." Further down the page, sublease availability rose from 4.0% to 6.0% of inventory, and reported net absorption was negative for the quarter.

- **Direct vacancy:** 14.5% → 14.0%
- **Sublease availability:** 4.0% → 6.0%
- **Total availability:** 18.5% → 20.0%
- **Net absorption:** −180K SF

**Q: How should you read this quarter?**

- ✅ **The market weakened.** Tenants are putting space they no longer need on the sublease market. That space is "shadow vacancy" and usually becomes direct vacancy when those leases expire.
- ◻️ **The market is healing.** Direct vacancy is the headline number, and it improved.
- ◻️ **Flat quarter.** Sublease space is still leased and paying rent, so it doesn't matter to landlords.
- ◻️ **Can't tell without rent data.** (Rent data helps, but availability and absorption already show the direction.)

**Takeaway:** Read total availability and net absorption, not only direct vacancy. A rise in sublease space is an early warning.

---

### 3. Which retail comp is worth the most weight?
*comp-selection · retail · intermediate · roles: acquisitions*

You are pricing a 95,000 SF grocery-anchored center. The grocer is on the landlord's lease with 12 years remaining and reports strong sales. The broker sent four recent trades.

- **Comp A:** 2 miles away; the grocer owns its own pad (shadow-anchored), 6.25% cap
- **Comp B:** 3 miles away; the grocer went dark last year but is still paying rent, 7.75% cap
- **Comp C:** 12 miles away, similar demographics; landlord-owned grocer with 11 years remaining, 6.75% cap
- **Comp D:** 1 mile away; grocer has 2 years remaining and no renewal notice, 7.25% cap

**Q: Which comp should carry the most weight?**

- ✅ **Comp C.** It is the only comp whose income stream matches yours: a grocer in place, operating, on a long remaining term, inside the rent roll. Distance matters less than income quality.
- ◻️ **Comp D.** It is closest. (But a 2-year anchor term is a re-leasing bet, not a stabilized anchored center.)
- ◻️ **Comp A.** It has the tightest cap. (But the buyer didn't get the grocer's income, so the cap prices something different.)
- ◻️ **Average all four.** (Averaging mixes in a dark anchor and a near-term rollover, which aren't comparable risks.)

**Takeaway:** In retail, the anchor's status and term drive the cap rate more than distance does. Match the income before you match the map.

---

### 4. Is the comp really cheaper per key?
*comp-selection · hotel · advanced · roles: acquisitions*

You are bidding on a 150-key select-service hotel that just finished a brand-required renovation (PIP). The best comp, the same brand nearby, traded at $150,000/key, but the buyer took on a brand-required $25,000/key PIP. The seller of your subject is asking $170,000/key.

- **Subject ask:** $170,000/key, PIP complete
- **Comp price:** $150,000/key
- **Comp PIP the buyer must fund:** $25,000/key
- **Trailing RevPAR:** subject and comp within 3%

**Q: On a like-for-like basis, how does the subject's ask compare to the comp?**

- ✅ **About $5,000/key cheaper.** The comp's all-in basis is $150K + $25K = $175K/key. Your subject is $170K with the PIP done.
- ◻️ **$20,000/key more expensive.** Compares headline prices and ignores the PIP the comp buyer still has to pay for.
- ◻️ **Roughly the same.** (Ignores the PIP, and the PIP is about 17% of the comp's price.)
- ◻️ **Hotels don't trade on price per key, so the comp is irrelevant.** (Price per key is a standard hotel metric. It just has to be adjusted for capex.)

**Takeaway:** Hotel comps must be put on an all-in basis. A required PIP is part of the purchase price; it is just paid later.

---

### 5. What is this lease actually worth per foot?
*lease-econ · industrial · beginner · roles: assetManagement, acquisitions*

A tenant offers a 5-year NNN lease on your warehouse. The starting rent is $8.00/SF with 3% annual bumps. They ask for 4 months of free rent and a $3.00/SF TI allowance. Ignore the time value of money.

- **Starting rent:** $8.00/SF NNN
- **Annual escalations:** 3%
- **Free rent:** 4 months, at the start of the lease
- **TI allowance:** $3.00/SF
- **Term:** 5 years

**Q: What is the net effective rent per year?**

- ✅ **About $7.36/SF.** Five years of rent at 3% bumps = $42.47. Subtract free rent ($2.67) and TI ($3.00) to get $36.81, then divide by 5 years.
- ◻️ **About $8.49/SF.** The average face rent, before any concessions.
- ◻️ **About $7.96/SF.** Takes out the free rent but forgets the TI allowance.
- ◻️ **About $6.87/SF.** Takes out both concessions but ignores the 3% bumps.

**Takeaway:** Compare deals on net effective rent, not starting rent. Escalations add value, and free rent and TI take it away.

---

### 6. Free month or lower rent?
*lease-econ · multifamily · intermediate · roles: assetManagement*

Lease-up at your new 280-unit building is slow. The leasing team suggests either one month free on a 12-month lease, or cutting the asking rent from $2,400 to $2,200 for the same total cost over the year. You plan to refinance in 18 months.

- **Asking rent:** $2,400/month
- **Option 1:** 1 month free, $2,400 face rent
- **Option 2:** $2,200/month, no concession
- **Year-1 cash collected:** $26,400 either way

**Q: Which do you offer, and why?**

- ✅ **One month free.** It keeps face rent at $2,400, which sets next year's renewal increases and supports the rent roll the refi lender sees. Expect the appraiser to look through to effective rent, so don't rely on it for the full value.
- ◻️ **The rent cut.** It is simpler, and the cash is identical, so there is no reason to complicate it.
- ◻️ **It makes no difference.** Same cash in year 1 means the same value.
- ◻️ **The rent cut, because concessions are illegal to advertise.** (Concessions are common and allowed. The real issue is disclosure and how lenders underwrite them.)

**Takeaway:** Equal year-1 cash doesn't make equal deals. The face rent you sign becomes the base for renewals and the number the market sees.

---

### 7. Where should the diligence hours go?
*sensitivity · multifamily · intermediate · roles: acquisitions*

Your model on a value-add multifamily deal shows a 15.0% levered IRR. Before investment committee, you run one-at-a-time sensitivities. You have two weeks of diligence left.

- **Exit cap ±50 bps:** IRR ±2.1 pts
- **Rent growth ±1%/yr:** IRR ±1.7 pts
- **Stabilized vacancy ±2%:** IRR ±0.6 pts
- **Renovation budget ±10%:** IRR ±0.4 pts

**Q: Where should most of the remaining diligence time go?**

- ✅ **Rent growth.** It moves IRR almost as much as exit cap, and diligence can test it: renovated rent comps, trade-out on units already done, and the supply pipeline. Exit cap you mostly stress-test, not verify.
- ◻️ **Exit cap, because it has the largest impact.** (It's the largest, but no amount of diligence tells you the cap rate in 5 years. Handle it with a conservative assumption.)
- ◻️ **Renovation budget, because it's the easiest to check.** (Easy to check, but it barely moves the answer.)
- ◻️ **Split time evenly.** (That spreads effort across inputs that don't matter much.)

**Takeaway:** Put diligence time where the input both matters and can be tested with evidence. For big inputs you can't verify, use conservative assumptions instead.

---

### 8. How far can occupancy fall?
*sensitivity · office · advanced · roles: mortgageUw, assetManagement*

You're underwriting a loan on a multi-tenant office building. Operating expenses are mostly fixed. Assume revenue scales one-for-one with occupancy and expenses don't change.

- **Gross potential revenue (100% occupied):** $10.0M
- **Current occupancy:** 92%
- **Operating expenses (fixed):** $4.0M
- **Annual debt service:** $3.9M
- **Current DSCR:** 1.33x

**Q: At what occupancy does DSCR fall to 1.00x?**

- ✅ **About 79%.** Breakeven revenue = opex + debt service = $7.9M, which is 79% of $10.0M potential revenue.
- ◻️ **About 69%.** Divides 92% by 1.33. That only works if expenses move with occupancy, which they don't here.
- ◻️ **About 89%.** Solves for a 1.25x covenant (opex + 1.25 × debt service = $8.875M), not breakeven.
- ◻️ **About 39%.** Covers debt service only and forgets operating expenses.

**Takeaway:** With fixed expenses, operating leverage makes NOI fall faster than occupancy. Calculate breakeven occupancy directly; don't scale it from DSCR.

---

### 9. What cap rate are you really paying for the hotel?
*pricing · hotel · intermediate · roles: acquisitions, mortgageUw*

A broker markets a full-service hotel at $62.5M, an "8.0% cap rate." In the OM, NOI is shown before a 4% FF&E reserve. Total hotel revenue is $20.0M.

- **Asking price:** $62.5M
- **Broker NOI (before FF&E reserve):** $5.0M
- **FF&E reserve:** 4% of total revenue
- **Total revenue:** $20.0M

**Q: What is the cap rate on NOI after the FF&E reserve?**

- ✅ **About 6.7%.** Reserve = $0.8M, so NOI = $4.2M, and $4.2M ÷ $62.5M = 6.72%.
- ◻️ **8.0%.** Takes the broker's number as given.
- ◻️ **About 7.7%.** Applies the 4% reserve to NOI instead of total revenue.
- ◻️ **About 9.3%.** Adds the reserve back instead of subtracting it.

**Takeaway:** In hotels, always check whether NOI is before or after the FF&E reserve (and the management fee). The difference can be more than 100 bps of cap rate.

---

### 10. The lender walked on Day 31. Is the deposit gone?
*document-literacy (psa) · mixed · beginner · roles: acquisitions*

> **PSA §3.2 — Deposit.** Within two (2) business days after the Effective Date, Buyer shall deposit $1,000,000 (the "Deposit") with Escrow Agent. Upon expiration of the Inspection Period, the Deposit shall become non-refundable to Buyer except in the event of (i) a Seller default, or (ii) the failure of a Closing Condition set forth in Section 6.1.
>
> **PSA §6.1 — Closing Conditions.** (a) Seller's representations remain true in all material respects; (b) Title Company is irrevocably committed to issue the Title Policy; (c) Seller has delivered estoppels from tenants occupying at least 75% of leased area.

The Inspection Period ended on Day 30. On Day 31, your lender pulls its commitment. The seller has done nothing wrong, and all §6.1 conditions are on track.

**Q: Is the $1M deposit at risk if you can't close?**

- ✅ **Yes.** The deposit went hard on Day 30, and losing financing isn't a Seller default or a listed Closing Condition. The PSA has no financing contingency.
- ◻️ **No.** Losing your loan is outside your control, so the deposit is refunded.
- ◻️ **No.** The estoppel condition hasn't been satisfied yet, so the deposit isn't hard. (The estoppel condition protects you only if it actually fails.)
- ◻️ **Only half.** Deposits are usually split when neither party is at fault. (Nothing in the PSA says that.)

**Takeaway:** Before the inspection period ends, check which exits are left. If financing isn't a closing condition, you carry the financing risk from that day on.
