# Question candidates — 2026-12-05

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

What this batch adds: absorption +2, comp-selection +2, lease-econ +2, sensitivity +2, document-literacy +2 (one PSA, one OM); beginner +5; hotel +1, retail +3, industrial +2; development-tagged +3.

---

### 1. [ ] Leasing was strong — so why did vacancy go up?
*absorption · beginner · industrial · acquisitions/development* — proposed id `net-vs-gross-absorption`

A broker's market report leads with "1.1M SF of leasing activity this year" in an industrial submarket you're evaluating for a spec development. The same report shows 800K SF of tenant move-outs and 500K SF of new spec deliveries, all of which delivered vacant. The submarket started the year with 20.0M SF of inventory at 6.0% vacancy.

- **Starting inventory:** 20.0M SF
- **Starting vacancy:** 6.0% (1.2M SF)
- **Gross leasing:** 1.1M SF
- **Move-outs:** 800K SF
- **New deliveries (vacant):** 500K SF

**Q: Where does vacancy end the year?**

- ✅ **About 6.8% — net absorption was only 300K SF, less than the 500K SF delivered.** Net absorption = 1.1M − 0.8M = 300K SF. Vacant space = 1.2M + 0.5M − 0.3M = 1.4M SF on a 20.5M SF base = 6.8%. Supply outran net demand, so vacancy rose despite the headline.
- ◻️ **About 2.9% — 1.1M SF of leasing absorbed most of the vacancy and the new supply.** Uses gross leasing as if it were absorption: (1.2M + 0.5M − 1.1M) ÷ 20.5M. Ignores that 800K SF went dark in the same period.
- ◻️ **About 4.5% — net absorption of 300K SF came off the 1.2M SF of vacancy.** Right absorption number, but it forgets the deliveries: 0.9M ÷ 20.0M. New vacant supply goes in both the numerator and the denominator.
- ◻️ **Unchanged at 6.0% — leasing and move-outs roughly offset.** They don't offset (net is +300K SF), and it also ignores deliveries.

**Takeaway:** Gross leasing is activity; net absorption is change in occupied space. Vacancy moves on net absorption versus deliveries — nothing else.

### 2. [ ] Lease-up is behind — hold rents or offer a month free?
*absorption · intermediate · multifamily · development/assetManagement* — proposed id `leaseup-pace-vs-concession`

Your 300-unit development is five months into lease-up with 60 units leased — 12 a month against a budget of 20. Pro forma rent is $2,000/month and you've held it with no concessions. The two competing lease-ups nearby are offering one month free. Your leasing team believes matching that concession gets you back to 20 a month. Stabilization is 93% (279 units).

- **Leased to date:** 60 of 300 units (12/mo)
- **Budgeted pace:** 20/mo
- **Units remaining to stabilization:** 219
- **Pro forma rent:** $2,000/mo
- **Competitor concession:** 1 month free on a 12-month lease

**Q: What's the right way to frame the decision?**

- ✅ **Compare the one-time concession cost to the rent lost by leasing slowly — here the concession is roughly a quarter of the cost of waiting.** One month free on 219 units ≈ $438K. At 12/mo the remaining lease-up takes ~18 months; at 20/mo ~11 months. Vacant unit-months fall from ~2,000 to ~1,200 (219 × months ÷ 2), so slow leasing costs ~800 unit-months × $2,000 ≈ $1.6M of rent, before the extra interest carry. A one-time concession also preserves face rent for renewals and valuation.
- ◻️ **Hold rents — a month free is an 8.3% rent cut and permanently impairs NOI.** The 8.3% is real for year one only. A concession burns off; a face-rent cut resets the rent roll. Treating the two as the same overstates the cost.
- ◻️ **Cut face rent to $1,850 instead — it's cleaner than a concession.** A $150 cut is 7.5% forever on every unit leased from here, and it re-bases renewals and the exit valuation. That's the expensive way to buy pace.
- ◻️ **Wait a quarter — competitors' concessions will burn off once they stabilize.** Possible, but each month at 12 instead of 20 costs roughly the rent on a growing gap of vacant units plus carry. Waiting needs a number attached, not a hope.

**Takeaway:** In lease-up, time is the expensive variable. Price a concession against vacant unit-months and carry, and prefer one-time concessions over face-rent cuts.

### 3. [ ] Which rent comps belong in a small-shop underwrite?
*comp-selection · beginner · retail · acquisitions/assetManagement* — proposed id `retail-inline-vs-anchor-comps`

You're setting market rent for 1,800 SF of vacant inline shop space in a grocery-anchored center. The broker sends four "rent comps" from the trade area.

- **Comp A:** 45,000 SF grocery anchor, $14/SF NNN, 20-year term
- **Comp B:** 1,600 SF inline shop in a grocery-anchored center two miles away, $33/SF NNN
- **Comp C:** 2,200 SF inline shop in the subject center, signed 8 months ago, $31/SF NNN
- **Comp D:** Outparcel pad ground-leased to a drive-thru, $125,000/year

**Q: Which comps should drive your market rent?**

- ✅ **B and C — similar-size inline space in comparable anchored centers; A and D are different products.** Small-shop rent is set by small-shop deals. Anchors pay a fraction of inline rent because they generate the traffic, and a pad ground lease is priced per pad on land, not per SF of building. Market rent is roughly $31–33/SF.
- ◻️ **Average all four — a broader set is more defensible.** Averaging different products gives a number that describes none of them. Comp quality beats comp count.
- ◻️ **Use A — the anchor is the most creditworthy and longest-term lease, so it's the most reliable evidence.** Reliable evidence of anchor rent. It tells you nothing about what an 1,800 SF tenant will pay.
- ◻️ **Use only C — the subject center is the only true comp.** C is the best single comp, but one eight-month-old data point is thin. B corroborates it from a like-kind center.

**Takeaway:** Match comps on space type and size first, location second. Anchor, inline and pad rents are three separate markets inside one shopping center.

### 4. [ ] Three hotel sale comps, three different prices per key
*comp-selection · intermediate · hotel · acquisitions* — proposed id `hotel-per-key-comp-adjustment`

You're pricing a 120-key select-service hotel that was renovated two years ago. Three sales in the market over the last year are on your comp sheet.

- **Comp A:** Select-service, renovated, sold at $150K/key
- **Comp B:** Select-service, same brand family, sold at $95K/key with a $30K/key brand-mandated PIP assumed by the buyer
- **Comp C:** Full-service with restaurant and 15,000 SF of meeting space, sold at $260K/key
- **Subject:** 120 keys, select-service, renovated 2 years ago

**Q: What per-key range do the comps support for the subject?**

- ✅ **About $125–150K/key — add the PIP to Comp B, drop Comp C, and place the renovated subject toward the top.** B's all-in basis was $95K + $30K = $125K/key; the buyer paid less because they owed the renovation. C is a different business with F&B and group revenue. A renovated subject sits near A: roughly $15–18M.
- ◻️ **About $95–150K/key — the two select-service comps as reported.** Takes B's price at face value. A sale with a large PIP owed is a low price for an unrenovated asset, not a low price for the product.
- ◻️ **About $168K/key — the average of all three.** Blends a full-service hotel into a select-service valuation and ignores the PIP.
- ◻️ **About $95K/key — the lowest comp is the conservative answer.** Conservative isn't the same as right. That comp is a pre-renovation price; the subject is post-renovation.

**Takeaway:** Hotel per-key comps need two adjustments before anything else: service level, and capital the buyer still owed at closing.

### 5. [ ] Higher face rent with free rent, or a lower flat rent?
*lease-econ · beginner · office · assetManagement/acquisitions* — proposed id `face-rent-vs-free-rent`

A tenant is choosing between two proposals you've put out for the same 5-year office lease. Neither has escalations, and TI and commissions are identical.

- **Proposal 1:** $30.00/SF with 5 months free up front
- **Proposal 2:** $28.00/SF with no free rent
- **Term:** 60 months
- **TI and commissions:** Same in both

**Q: Which proposal is worth more to you as the landlord, and what's the catch?**

- ✅ **Proposal 2 is worth more ($28.00 vs $27.50 effective), though Proposal 1 puts a higher face rent on the rent roll.** Proposal 1 collects 55 of 60 months: $30 × 55 ÷ 60 = $27.50/SF. Proposal 2 also pays from day one, so it's ahead before any discounting. The catch is that once the free rent burns off, Proposal 1 shows $30 in-place rent — which reads better to a buyer or lender and sets a higher base for renewal.
- ◻️ **Proposal 1 — $30 is higher than $28.** Compares face rents and ignores five months of zero.
- ◻️ **They're equivalent — the free rent roughly offsets the $2 difference.** Close, but not equal: $27.50 against $28.00, and the free rent is front-loaded, which makes it worse on a present-value basis.
- ◻️ **Proposal 2, and there is no catch.** Right on effective rent, but face rent matters when the building is sold or refinanced inside the term.

**Takeaway:** Compare leases on net effective rent, then ask which number — effective or face — the next buyer or lender will be looking at.

### 6. [ ] Blend-and-extend now, or wait for the mark-to-market?
*lease-econ · intermediate · industrial · assetManagement/portfolioMgmt* — proposed id `blend-and-extend-vs-wait`

Your 200,000 SF warehouse is leased to a single tenant at $6.00/SF NNN with two years left. Market rent is $8.50/SF. The tenant proposes a blend-and-extend: tear up the current lease and sign a new 7-year lease today at $7.50/SF flat. If you wait and the tenant leaves, you estimate six months of downtime plus leasing costs.

- **In-place rent / remaining term:** $6.00/SF NNN, 2 years
- **Market rent:** $8.50/SF
- **Tenant's proposal:** 7 years at $7.50/SF, starting now
- **If tenant vacates at expiry:** ~6 months downtime plus TI and commissions

**Q: How should you evaluate the proposal?**

- ✅ **Waiting wins by about $2/SF over seven years only if the tenant renews at full market with no downtime — one vacancy flips it, so take the extension and negotiate escalators.** Wait: 2 × $6.00 + 5 × $8.50 = $54.50/SF. Extend: 7 × $7.50 = $52.50/SF. Six months dark costs $4.25/SF before TI and commissions, taking "wait" to about $50. The extension also turns a 2-year WALT into 7, which is worth more at sale or refinance. The real negotiation is annual bumps on the $7.50.
- ◻️ **Reject it — you're giving away $1.00/SF against market for seven years.** Ignores that you collect $1.50/SF more than in-place for the next two years, and prices rollover risk at zero.
- ◻️ **Accept as proposed — $7.50 is 25% above in-place.** Comparing to in-place rent is the wrong benchmark, and a flat 7-year rent in a market at $8.50 leaves escalators on the table.
- ◻️ **Wait — mark-to-market always beats blending.** True only with certainty of renewal at market. For a single-tenant building, vacancy is 100% vacancy.

**Takeaway:** A blend-and-extend trades some mark-to-market for certainty and term. Price both paths over the same horizon, then weight the wait path for rollover risk.

### 7. [ ] Which hurts more: a 5% NOI miss or a 50 bps cap move?
*sensitivity · beginner · multifamily · acquisitions* — proposed id `noi-miss-vs-cap-move`

You've underwritten an apartment building at $1,000,000 of NOI and a 5.0% cap rate. A colleague asks which downside you should worry about more: NOI coming in 5% light, or the cap rate widening 50 bps.

- **Underwritten NOI:** $1,000,000
- **Underwritten cap rate:** 5.0%
- **Downside 1:** NOI 5% lower
- **Downside 2:** Cap rate 50 bps wider

**Q: Which downside takes more off the value?**

- ✅ **The cap move — about 9% of value versus 5%.** Base value is $1.0M ÷ 5.0% = $20.0M. A 5% NOI miss gives $950K ÷ 5.0% = $19.0M (−5.0%). A 50 bps cap move gives $1.0M ÷ 5.5% = $18.2M (−9.1%). At a 5 cap, 50 bps is a 10% change in the cap rate itself.
- ◻️ **The NOI miss — 5% is ten times bigger than 0.5%.** Compares a percentage to percentage points. 50 bps on a 5.0% cap is a 10% relative move, not 0.5%.
- ◻️ **They're about the same.** $19.0M versus $18.2M — the cap move costs nearly twice as much.
- ◻️ **Can't say without the purchase price.** Both downsides are being applied to the same value estimate; the comparison doesn't need price.

**Takeaway:** Value moves one-for-one with NOI but inversely with cap rate — and the lower the cap, the more each basis point matters.

### 8. [ ] Cost overrun or rent miss — which kills the development spread?
*sensitivity · intermediate · mixed · development* — proposed id `dev-spread-cost-vs-rent`

Your development budget is $50M. At stabilization you project $5.0M of revenue and $1.75M of operating expenses, which you treat as largely fixed. Market cap rate for the finished product is 5.25%. The investment committee asks which 10% miss does more damage: costs or rents.

- **Total cost:** $50.0M
- **Stabilized revenue / opex:** $5.0M / $1.75M
- **Stabilized NOI / yield on cost:** $3.25M / 6.50%
- **Market cap rate:** 5.25%
- **Base development spread:** 125 bps

**Q: Which 10% miss compresses the spread more?**

- ✅ **The rent miss — the spread falls to about 25 bps, versus about 66 bps for the cost overrun.** Costs +10%: $3.25M ÷ $55M = 5.91%, spread ≈ 66 bps. Revenue −10% with fixed opex: NOI = $4.5M − $1.75M = $2.75M, yield = 5.50%, spread = 25 bps. A 10% revenue miss is a 15% NOI miss because expenses don't shrink with rent.
- ◻️ **The cost overrun — it's $5M of real money, while rents can recover.** Rents may recover, but at stabilization the rent miss leaves less than half the spread the overrun does. The overrun is also a one-time number; the rent miss is capitalized.
- ◻️ **They're equivalent — 10% is 10%.** Only if opex scaled with revenue. With fixed expenses, operating leverage makes the revenue side bite harder.
- ◻️ **Neither matters while the spread stays positive.** A 25 bps spread doesn't pay for development risk; most sponsors want 100+ bps before putting a shovel in the ground.

**Takeaway:** Yield on cost has cost in the denominator and NOI in the numerator, and NOI carries operating leverage. Stress rents harder than you stress the budget.

### 9. [ ] Is the estoppel condition satisfied?
*document-literacy (PSA) · intermediate · retail · acquisitions* — proposed id `psa-estoppel-closing-condition`

> **PSA — Section 8.2(c), Tenant Estoppels**
> As a condition to Purchaser's obligation to close, Seller shall deliver to Purchaser, not less than three (3) Business Days prior to Closing, estoppel certificates from (i) each Major Tenant and (ii) tenants occupying, in the aggregate with the Major Tenants, not less than seventy-five percent (75%) of the leased square footage of the Property (the "Estoppel Threshold"). Seller may, at its option, deliver a Seller's certificate in lieu of a tenant estoppel for tenants (other than Major Tenants) occupying up to ten percent (10%) of the leased square footage, which shall count toward the Estoppel Threshold. If the condition in this Section 8.2(c) is not satisfied, Purchaser may (x) waive the condition and proceed to Closing, or (y) terminate this Agreement and receive a return of the Deposit.

Three business days before closing on a shopping center, the seller has delivered tenant estoppels covering 68% of leased SF and Seller's certificates covering another 10%. The grocery anchor — defined as a Major Tenant — has not returned its estoppel. The seller's counsel writes: "78% delivered; the Estoppel Threshold is satisfied."

- **Tenant estoppels delivered:** 68% of leased SF
- **Seller's certificates delivered:** 10% of leased SF
- **Estoppel Threshold:** 75%
- **Major Tenant (grocery anchor) estoppel:** Not delivered

**Q: Is the closing condition satisfied, and what are your options?**

- ✅ **No — the 75% threshold is met, but the Major Tenant estoppel is a separate requirement that a Seller's certificate can't replace. You can waive, or terminate and get the deposit back.** The clause has two prongs joined by "and." The Seller's-certificate substitution is expressly limited to tenants "other than Major Tenants." In practice the leverage usually buys a short extension to chase the anchor rather than a termination.
- ◻️ **Yes — 68% plus 10% is 78%, above the threshold.** Reads prong (ii) and skips prong (i). The percentage test doesn't cure a missing Major Tenant.
- ◻️ **No — Seller's certificates never count, so only 68% was delivered.** The clause expressly counts them toward the threshold, up to 10%.
- ◻️ **No — and the seller is in default, so you can sue for damages.** A failed closing condition isn't a seller default. The stated remedies are waive or terminate with the deposit returned.

**Takeaway:** Estoppel conditions usually have a named-tenant prong and a percentage prong. Check each separately, and check who the seller is allowed to certify for.

### 10. [ ] The OM says 7.0% cap — what are you actually paying?
*document-literacy (OM) · beginner · retail · acquisitions* — proposed id `om-proforma-vs-inplace-cap`

> **Offering Memorandum — Financial Summary**
> Offering Price: $35,000,000
> Year 1 Pro Forma NOI: $2,450,000
> Cap Rate: 7.0%
> In-Place NOI (T-12): $1,980,000
> Year 1 Pro Forma assumes lease-up of 14,500 SF of current vacancy at market rents by month 6.

You're screening a retail center from the OM's first page. The headline says 7.0% cap rate and your target for this product is 6.5% or better.

- **Offering price:** $35.0M
- **Year 1 pro forma NOI:** $2.45M
- **T-12 in-place NOI:** $1.98M
- **Vacancy assumed leased in pro forma:** 14,500 SF

**Q: What cap rate are you paying on the income that exists today?**

- ✅ **About 5.7% — the 7.0% is on pro forma NOI that depends on leasing the vacancy.** $1.98M ÷ $35.0M = 5.66%. The 7.0% is $2.45M ÷ $35.0M, which needs 14,500 SF leased at market within six months, and the OM shows no TI, commissions or downtime against it. At your 6.5% target, in-place income supports roughly $30.5M.
- ◻️ **7.0% — that's the stated cap rate.** It's the stated cap on income the property doesn't yet earn. The seller is asking you to pay for lease-up you would be doing.
- ◻️ **About 6.3% — the midpoint of in-place and pro forma.** There's no basis for splitting the difference; you underwrite the lease-up explicitly with its own cost and timing.
- ◻️ **You can't tell without the rent roll.** You'll need the rent roll to underwrite, but the in-place cap is right there: T-12 NOI over price.

**Takeaway:** The first question on any OM cap rate is "on which NOI?" Recompute it on trailing income before comparing it to anything.
