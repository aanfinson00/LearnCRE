# Question candidates — 2026-12-21

Ten draft situational questions aimed at the thinnest parts of the approved bank. These are **candidates for review**: nothing here is wired into `src/quiz/situational/` yet. Each draft follows the `SituationalCase` shape (title, category, difficulty, roles, assetClass, scenario, data, question, options, takeaway) so an approved one can be ported straight across. All math has been checked.

## Where the bank is thin (71 approved situational cases)

| Dimension | Thin spots (count) | Well-covered (count) |
|---|---|---|
| Category | absorption (1), comp-selection (2), lease-econ (2), sensitivity (2) | deal-process (21), document-literacy (13) |
| Asset class* | hotel (1), retail (2), industrial (3) | multifamily (11), office (9) |
| Role | development (9) | acquisitions (40), assetManagement (31) |
| Difficulty | beginner (4) | advanced (34), intermediate (33) |

*Only 34 of the 71 cases set `assetClass`, so the asset-class counts cover just those 34.

## Coverage of this batch

| # | Title | Category | Asset | Role | Difficulty |
|---|---|---|---|---|---|
| 1 | Is a 6-month spec lease-up defensible? | absorption | industrial | development | intermediate |
| 2 | Positive absorption, rising vacancy — how? | absorption | office | acquisitions | beginner |
| 3 | Which comp should anchor your cap rate? | comp-selection | retail | acquisitions | intermediate |
| 4 | Per-key comps across a PIP and a RevPAR reset | comp-selection | hotel | acquisitions | advanced |
| 5 | Which rent comp needs a concession adjustment? | comp-selection | multifamily | mortgageUw | beginner |
| 6 | Fixed bumps or a capped CPI escalator? | lease-econ | industrial | assetManagement | intermediate |
| 7 | Higher face rent with free rent, or a lower flat rent? | lease-econ | retail | assetManagement | beginner |
| 8 | Rates jump 75 bps before lock — what's the loan now? | sensitivity | multifamily | mortgageUw | intermediate |
| 9 | Which shock compresses the development spread most? | sensitivity | industrial | development | advanced |
| 10 | RevPAR falls 10% — how much does NOI fall? | sensitivity | hotel | assetManagement | beginner |

---

### 1. Is a 6-month spec lease-up defensible?
*absorption · industrial · development · intermediate*

You're delivering a 400,000 SF speculative bulk distribution building. The submarket has 20M SF of inventory at 6% vacancy, and 1.5M SF of new supply (including yours) delivers over the next 12 months. Trailing four-quarter net absorption is 2.4M SF, about 200,000 SF a month. Your pro forma assumes the building is fully leased 6 months after delivery.

- **Existing vacant space:** 1.2M SF
- **New deliveries (incl. subject):** 1.5M SF
- **Net absorption:** ~200,000 SF/month
- **Subject size:** 400,000 SF
- **Pro forma lease-up:** 6 months

**Q: Is the 6-month lease-up assumption defensible?**

- ✅ **A.** Not without a clear competitive edge. About 2.7M SF will be competing for 200k SF a month, so the market needs ~13.5 months to clear. Leasing up in 6 months means capturing ~2.25× your fair share (66.7k vs 29.6k SF/month). Underwrite 12–15 months of downtime and carry, unless clear height, location or power justify outsized capture.
- ◻️ **B.** Yes. 400k SF ÷ 200k SF a month is 2 months, so 6 months is already conservative. *(Ignores the 2.3M SF of competing availability.)*
- ◻️ **C.** Yes. 6% vacancy is near equilibrium for industrial, so well-located space leases almost immediately. *(The headline vacancy rate leaves out the 1.5M SF pipeline.)*
- ◻️ **D.** Yes. Annual absorption (2.4M) exceeds annual deliveries (1.5M), so new supply is absorbed within the year. *(Forgets the 1.2M SF already vacant.)*

**Takeaway:** Lease-up time comes from total competing availability (existing vacancy plus pipeline) divided by absorption, not from your building's size divided by absorption. Bulk leasing is also lumpy: one tenant takes the whole building or nobody does, so model a downtime range, not a smooth curve.

---

### 2. Positive absorption, rising vacancy — how?
*absorption · office · acquisitions · beginner*

A broker's market report shows a 30M SF suburban office submarket posted **+300,000 SF** of net absorption last year, yet vacancy rose from 15.0% to 16.5%. Your associate thinks the report has an error.

- **Starting inventory:** 30.0M SF
- **Starting vacancy:** 15.0%
- **Net absorption:** +300,000 SF
- **Ending vacancy:** 16.5%
- **Deliveries:** ~900,000 SF

**Q: What explains vacancy rising despite positive absorption?**

- ✅ **A.** Supply outpaced demand. Occupied space grew from 25.5M to 25.8M SF, but ~900k SF of deliveries grew inventory to ~30.9M SF, so the vacancy rate rose (25.8 ÷ 30.9 = 83.5% occupied).
- ◻️ **B.** The report must be counting gross absorption, not net. *(The numbers reconcile exactly with net absorption and deliveries.)*
- ◻️ **C.** Sublease space was left out of the absorption figure. *(Possible in real reports, but it isn't needed to explain these numbers.)*
- ◻️ **D.** Demolitions shrank the inventory. *(Demolitions would push vacancy down, not up.)*

**Takeaway:** Vacancy rate = 1 − occupied ÷ inventory. Absorption moves the numerator and deliveries move the denominator, so always read absorption next to the construction pipeline.

---

### 3. Which comp should anchor your cap rate?
*comp-selection · retail · acquisitions · intermediate*

You're pricing a 120,000 SF grocery-anchored neighborhood center. The national grocer owns its operating business but leases its box from the center, with 9 years of term left. Four recent trades are on your desk.

- **Comp A:** premium-grocer lifestyle center, 6.0% cap, sold 3 months ago
- **Comp B:** shadow-anchored strip (the grocer owns its own parcel), 7.25%, sold 5 months ago
- **Comp C:** grocery-anchored neighborhood center, 12 years of anchor term left, 6.5%, sold 4 months ago
- **Comp D:** center whose anchor has gone dark, 9.0%, sold 2 years ago

**Q: Which comp should anchor your cap-rate conclusion?**

- ✅ **A.** Comp C. It's the same format and anchor type with a recent date; adjust slightly wider for the subject's shorter anchor term (9 vs 12 years).
- ◻️ **B.** Comp A. It's the most recent trade. *(A lifestyle center with a premium grocer is a different product with different tenant demand.)*
- ◻️ **C.** Comp B. Strip centers are the closest physical match. *(The subject collects the anchor's rent; a shadow-anchored center doesn't, so the income streams differ.)*
- ◻️ **D.** Average all four for a 7.2% cap. *(Averaging blends in a stale, distressed dark-anchor trade.)*

**Takeaway:** Comp selection is about matching the income stream (who pays rent, for how long), not only the building type. Use the closest match as the anchor, adjust it for the differences, and drop comps whose risk profile doesn't match the subject.

---

### 4. Per-key comps across a PIP and a RevPAR reset
*comp-selection · hotel · acquisitions · advanced*

You're valuing a 150-key, upper-midscale select-service hotel built 6 years ago. The brand requires no PIP (property improvement plan) for 4 more years. Comps:

- **Comp A:** downtown full-service, $310k/key, last year
- **Comp B:** select-service, same submarket, 3 years old, $185k/key, sold 2 years ago when submarket RevPAR was ~15% higher than today
- **Comp C:** extended-stay, $160k/key, last quarter
- **Comp D:** select-service, 10 years old, $140k/key last quarter; the buyer also took on a $20k/key brand-required PIP

**Q: How do you build a per-key value range?**

- ✅ **A.** Bracket with B and D. D's effective all-in basis is ~$160k/key for a renovated asset. B needs a downward adjustment for the RevPAR reset and its newer age. Drop A and C: different chain scale and operating model.
- ◻️ **B.** Use Comp B unadjusted at $185k/key. It's the same submarket and product. *(Leaves in both the stale RevPAR and the age gap.)*
- ◻️ **C.** Use Comp D's $140k/key headline price. *(Ignores that the buyer is also spending $20k/key on the PIP.)*
- ◻️ **D.** Average all four for ~$199k/key. *(A full-service downtown hotel is a different business.)*

**Takeaway:** Per-key comps only work within the same chain scale and operating model, and only after adjusting for timing (RevPAR at the trade date) and required capex (a PIP is part of the price).

---

### 5. Which rent comp needs a concession adjustment?
*comp-selection · multifamily · mortgageUw · beginner*

You're checking a borrower's market-rent conclusion of $1,900 for the 2BR units at a 2015 garden-style property. The borrower's rent survey lists these 2BR comps:

- **Comp A:** 2019 garden, same submarket, $1,950, offering 1 month free on a 13-month lease
- **Comp B:** 1985 garden, same submarket, $1,450
- **Comp C:** 2016 mid-rise, urban core 3 miles away, $2,400
- **Comp D:** 2014 garden, 0.5 miles away, $1,875, no concessions

**Q: Which comp has to be adjusted before it can support the borrower's number, and to what?**

- ✅ **A.** Comp A. Its effective rent is $1,950 × 12 ÷ 13 = $1,800, which is below the borrower's $1,900. The comp actually argues against the conclusion.
- ◻️ **B.** Comp B, for vintage. *(It needs a vintage adjustment, but it's simply a weak comp; the question is about concessions.)*
- ◻️ **C.** Comp C, for location. *(It's a different product type and location, so exclude it rather than adjust it.)*
- ◻️ **D.** None. Asking rents are the market. *(Lenders underwrite effective rent.)*

**Takeaway:** Always convert asking rents to effective rents before comparing them. A concession-heavy comp quoted at face value can quietly inflate a market-rent conclusion.

---

### 6. Fixed bumps or a capped CPI escalator?
*lease-econ · industrial · assetManagement · intermediate*

A tenant is negotiating a 10-year renewal and offers you two structures:

- **Option 1:** $8.00/SF, with annual increases equal to CPI (floor 0%, cap 3%)
- **Option 2:** $7.75/SF with fixed 3.5% annual bumps
- **Your CPI forecast:** ~2.5% per year

**Q: Which structure should the landlord take?**

- ✅ **A.** Option 2. It averages ~$9.09/SF over the term with certainty. Option 1 averages ~$8.96 at 2.5% CPI, tops out at ~$9.17 even if CPI hits the 3% cap every year, and falls to a flat $8.00 if CPI goes to zero. The cap and floor leave you with the downside and very little of the upside.
- ◻️ **B.** Option 1. Higher starting rent is always better. *(Year-1 rent hides the escalator math.)*
- ◻️ **C.** Option 1. CPI protects against inflation. *(The 3% cap removes that protection exactly when inflation runs hot.)*
- ◻️ **D.** They're equivalent, because 3.5% bumps on a lower base offset the 25¢ head start. *(The averages differ, and so does the risk profile.)*

**Takeaway:** Compare escalation structures on term-average rent across scenarios, not on starting rent. A capped CPI clause is asymmetric against the landlord, and buyers and lenders pay for certainty.

---

### 7. Higher face rent with free rent, or a lower flat rent?
*lease-econ · retail · assetManagement · beginner*

A national tenant is choosing between two offers for a 5-year inline lease:

- **Offer A:** $30.00/SF with 6 months free rent
- **Offer B:** $28.00/SF with no free rent

**Q: Which offer gives the landlord more rent, and why might someone still prefer the other one?**

- ✅ **A.** Offer B. Offer A's net effective rent is $30 × 54 ÷ 60 = $27.00/SF, $1 below B. A only makes sense if a higher face rent matters for comps or valuation, and lenders and buyers increasingly see through that.
- ◻️ **B.** Offer A, because face rent sets value. *(Value follows cash flow, and A collects less of it.)*
- ◻️ **C.** They're the same over 5 years. *(Six free months on $30 costs $15/SF; the $2 discount on B costs $10/SF.)*
- ◻️ **D.** Offer A, because free rent is front-loaded and doesn't matter in later years. *(It's the most valuable rent in present-value terms.)*

**Takeaway:** Net effective rent (total rent ÷ term) is the apples-to-apples measure. Free rent dressed up as higher face rent is a cosmetic choice, not an economic one.

---

### 8. Rates jump 75 bps before lock — what's the loan now?
*sensitivity · multifamily · mortgageUw · intermediate*

You sized a loan on a stabilized multifamily asset as the minimum of 65% LTV, 1.25× DSCR and an 8.5% debt yield. Before the rate locks, the note rate moves from 6.50% to 7.25% (30-year amortization).

- **NOI:** $2.0M
- **Value:** $32.0M (6.25% cap)
- **Loan at 6.50%:** $20.8M (LTV binds; DSCR allows ~$21.1M; debt yield allows ~$23.5M)

**Q: What's the new maximum loan, and which test binds?**

- ✅ **A.** About $19.5M, and DSCR now binds. The loan constant rises from ~7.58% to ~8.19%, so maximum debt service of $1.6M supports only ~$19.55M.
- ◻️ **B.** Still $20.8M. LTV was the binding test and value hasn't changed. *(It misses that the DSCR test now produces a smaller loan.)*
- ◻️ **C.** About $23.5M on debt yield. *(Debt yield doesn't depend on the rate, and it was never the binding test.)*
- ◻️ **D.** About $18.6M, scaling the loan down by 6.50 ÷ 7.25. *(The loan constant includes amortization, so the loan doesn't scale with the rate ratio.)*

**Takeaway:** Re-run all three sizing tests whenever an input moves. Rate shocks hit DSCR and leave LTV and debt yield unchanged, so the binding test can switch without warning.

---

### 9. Which shock compresses the development spread most?
*sensitivity · industrial · development · advanced*

A ground-up industrial project costs $50M all-in ($35M of it hard costs) and stabilizes at $3.5M NOI on NNN leases, a 7.0% yield on cost. Market cap rates are 5.5%, a 150 bps development spread. Your hurdle is 125 bps.

**Q: Which single shock compresses the spread the most?**

- ✅ **A.** Exit cap rates widen 50 bps. The spread falls to 100 bps (7.0% − 6.0%), below the hurdle, and the developer can do nothing about it.
- ◻️ **B.** Hard costs come in 8% over budget. *(Cost rises to $52.8M and yield on cost falls to ~6.63%, a 113 bps spread: painful, but not the worst.)*
- ◻️ **C.** Achieved rents come in 5% below pro forma. *(Yield on cost falls to 6.65%, a 115 bps spread.)*
- ◻️ **D.** A 6-month delay adds $1.2M of carry. *(Yield on cost is ~6.84%, a 134 bps spread, still above the hurdle.)*

**Takeaway:** Developers obsess over the cost and rent they control, but the exit cap is often the biggest lever and the one they can't control. Stress the exit cap first.

---

### 10. RevPAR falls 10% — how much does NOI fall?
*sensitivity · hotel · assetManagement · beginner*

A select-service hotel does $20M of total revenue. It has $9M of fixed costs (labor minimums, insurance, taxes, management base fees), and its variable costs run about 30% of revenue. Assume total revenue moves one-for-one with RevPAR.

- **Revenue:** $20M
- **Fixed costs:** $9M
- **Variable costs:** 30% of revenue
- **Current NOI:** $5M

**Q: Ownership asks what a 10% RevPAR decline does to NOI. What do you tell them?**

- ✅ **A.** NOI falls about 28%, to $3.6M. Revenue drops $2M, but only $0.6M of costs flex, so $1.4M comes straight off a $5M base.
- ◻️ **B.** NOI falls 10%, proportionally with revenue. *(Ignores the fixed cost base.)*
- ◻️ **C.** NOI falls 7%, because the variable costs absorb part of the drop. *(Gets the direction of operating leverage backwards.)*
- ◻️ **D.** NOI is unchanged if management cuts costs to match. *(Fixed costs can't be cut in the short run.)*

**Takeaway:** Hotels carry heavy operating leverage. A high fixed-cost base turns modest revenue swings into large NOI swings, which is why hotel cap rates and debt terms are wider than those for leased asset classes.
