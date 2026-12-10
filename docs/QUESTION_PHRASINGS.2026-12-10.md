# Question phrasings — 2026-12-10

Daily question-generator run. These are **candidate phrasings** for review, not shipped content.

## Coverage gap analysis

The live `learncre` Supabase project is paused, so `question_submissions` approval counts couldn't be read. Coverage was measured from the approved, shipped situational bank instead (`src/quiz/situational/`, 71 cases).

| Dimension | Thinnest areas (count) | Best-covered (count) |
|---|---|---|
| Category | absorption (1), comp-selection (2), lease-econ (2), sensitivity (2) | deal-process (21), document-literacy (13) |
| Asset class | hotel (1), retail (2), industrial (3) | multifamily (11), office (9) |

Each candidate below hits one thin **category** and one thin **asset class**. Mix: absorption ×3, comp-selection ×2, lease-econ ×2, sensitivity ×3 · hotel ×3, retail ×4, industrial ×3.

Before writing these, I checked the existing cases and templates (`absorptionTiming`, `compSetVetting`, `compVintageAdjustment`, `leaseStructureNnnVsGross`, `tiVsRentGiveBack`, `retailPercentageRentClause`, `percentageRentBreakpoint`, `renewalProbabilityWeightedRent`, `hotelRevparDivergence`, `industrialTruckCourtBid`) to avoid overlap.

---

### 1. How tight does the box market get?
*Situational · absorption · intermediate · industrial · acquisitions/development*

You're underwriting a 500,000 SF spec bulk-distribution building that delivers in 12 months. The submarket is 60M SF at 7.0% vacancy. Another 3.0M SF of spec product (including yours) delivers over the same 12 months. Trailing 12-month net absorption has been 4.8M SF.

- **Inventory:** 60M SF · **Vacancy:** 7.0%
- **Pipeline (next 12 mo):** 3.0M SF
- **Net absorption (T12):** 4.8M SF/yr

**Q: If absorption holds, what is submarket vacancy in 12 months?**

- ✅ **A.** ~3.8%: (4.2M vacant + 3.0M new − 4.8M absorbed) ÷ 63M SF.
- ◻️ **B.** ~4.0%: 2.4M SF vacant ÷ 60M SF. *(Uses the old inventory as the denominator.)*
- ◻️ **C.** ~11.4%: (4.2M + 3.0M) ÷ 63M SF. *(Ignores absorption.)*
- ◻️ **D.** ~0%: absorption (4.8M) exceeds existing vacancy (4.2M). *(Ignores the pipeline.)*

**Takeaway:** Add the deliveries to both the vacant SF and the inventory before applying absorption. The follow-up question: how much of that 4.8M was pre-leased build-to-suit that won't repeat?

---

### 2. When does the shop space stabilize?
*Situational · absorption · beginner · retail · assetManagement*

You own a 120,000 SF grocery-anchored center. The anchor is 100% leased; the 40,000 SF of shop space is 70% leased. Over the last three years, the center has signed about 6 shop deals a year averaging 1,500 SF, and about 3,000 SF a year has moved out.

- **Shop GLA:** 40,000 SF · **Shop occupancy:** 70%
- **Gross leasing:** ~9,000 SF/yr · **Move-outs:** ~3,000 SF/yr
- **Business-plan target:** 95% shop occupancy

**Q: About how long until the shop space hits 95%?**

- ✅ **A.** ~20 months: you need 10,000 SF (38,000 − 28,000) at 6,000 SF/yr *net* absorption.
- ◻️ **B.** ~13 months: 10,000 SF ÷ 9,000 SF/yr. *(Uses gross leasing and ignores move-outs.)*
- ◻️ **C.** ~24 months: 12,000 SF vacant ÷ 6,000 SF/yr. *(Targets 100%, not 95%.)*
- ◻️ **D.** ~7 months: the anchor's traffic leases shop space on its own. *(No basis for the pace.)*

**Takeaway:** Stabilization runs on **net** absorption. A leasing team's "deals signed" number overstates progress whenever tenants are also leaving.

---

### 3. A new hotel opens across the street
*Situational · absorption · intermediate · hotel · acquisitions/assetManagement*

You're evaluating a hotel in a 1,500-key competitive set running 72% occupancy. A new 150-key hotel opens next year (+10% supply). Room-night demand has grown about 4% a year and you expect that to hold.

- **Comp-set keys:** 1,500 → 1,650
- **Current occupancy:** 72%
- **Demand growth:** +4%/yr

**Q: What's the comp set's occupancy next year?**

- ✅ **A.** ~68%: demand rises to ~410k room nights (394k × 1.04) against ~602k available (1,650 × 365).
- ◻️ **B.** ~72%: a new hotel brings its own demand, so occupancy holds. *(Assumes induced demand without evidence.)*
- ◻️ **C.** ~65.5%: the same 394k room nights spread over 1,650 keys. *(Ignores demand growth.)*
- ◻️ **D.** ~66%: occupancy drops by the 10% supply increase less the 4% demand growth, i.e. 72% − 6 pts. *(Subtracts percentage changes from a level.)*

**Takeaway:** Hotel absorption is a supply-vs-demand growth race measured in room nights. A 10% supply shock against 4% demand growth costs about 4 points of occupancy, before any rate pressure.

---

### 4. Which comp doesn't belong for a select-service hotel?
*Situational · comp-selection · intermediate · hotel · acquisitions*

You're valuing a 200-key select-service hotel (limited F&B, 1,500 SF of meeting space). The broker's comp set:

- **Comp A:** 180-key select-service, same brand family, sold 8 months ago, $165k/key
- **Comp B:** 220-key full-service with 15,000 SF of meeting space and two restaurants, $240k/key
- **Comp C:** 190-key select-service sold unencumbered (no management agreement); the subject has a 15-year agreement in place, $175k/key
- **Comp D:** 205-key select-service sold 14 months ago, when RevPAR in the market was ~4% lower, $158k/key

**Q: Which comp should come out of the set rather than be adjusted?**

- ✅ **B.** The full-service hotel has a different revenue mix (F&B, banquets), different margins and different capex. A per-key price doesn't carry over.
- ◻️ **A.** Same brand family invites double-counting brand value. *(Brand overlap makes it the best comp.)*
- ◻️ **C.** Unencumbered sales are never comparable. *(They are; you adjust down for the subject's encumbrance.)*
- ◻️ **D.** 14 months is too stale. *(A time and RevPAR adjustment fixes it.)*

**Takeaway:** In hotels, product type (full-service vs select-service) changes what you're buying, so remove that comp. Encumbrance and timing are adjustments you make, not reasons to exclude.

---

### 5. The broker's cap-rate average includes a dark anchor
*Situational · comp-selection · intermediate · retail · acquisitions*

You're bidding on a grocery-anchored center. The grocer has 8 years of term left and reports sales of $650/SF. The broker's five comps average a 7.4% cap. One of them traded at 9.5% because its anchor had gone dark, and most of its shop leases carry co-tenancy clauses tied to that anchor. The other four traded between 6.6% and 7.2%.

**Q: What's the right read on the 7.4% average?**

- ✅ **A.** Drop the dark-anchor comp. Its 9.5% prices co-tenancy and re-anchoring risk the subject doesn't have. The relevant range is ~6.6–7.2% (average ~6.9%).
- ◻️ **B.** Keep it; averaging all five comps is the most objective approach. *(Averaging an outlier with a different risk profile isn't objective.)*
- ◻️ **C.** Keep it but weight it lower. *(No weight fixes a comp that isn't comparable.)*
- ◻️ **D.** Use 9.5% as a conservative floor. *(This would make you lose the bid for the wrong reason.)*

**Takeaway:** In retail, anchor status (open with strong sales, dark, or shadow-anchored) is a comp-selection variable on par with location. A dark anchor drags the whole income stream through co-tenancy clauses.

---

### 6. Bumps or a higher flat rent, if you sell in year 3?
*Situational · lease-econ · intermediate · industrial · acquisitions/assetManagement*

A tenant is choosing between two 5-year offers on your warehouse:

- **Option A:** $8.00/SF NNN with 3% annual bumps
- **Option B:** $8.50/SF NNN flat

Your business plan is to sell at the end of year 3, at a 6.0% cap on forward NOI.

**Q: Which do you prefer, and why?**

- ✅ **A.** The bumps. You collect ~$0.77/SF less over 3 years, but the year-4 rent is $8.74 vs $8.50. Capitalized at 6%, that $0.24/SF is worth ~$4.00/SF of exit value.
- ◻️ **B.** Flat. More cash sooner, and the two options' 5-year totals are nearly identical ($42.47 vs $42.50). *(Ignores what the buyer capitalizes.)*
- ◻️ **C.** Indifferent, because the totals match. *(Timing and exit valuation make them different.)*
- ◻️ **D.** Flat, because bumps add credit risk. *(Bumps of 3% on an $8 rent don't change credit risk.)*

**Takeaway:** Rent structure should match the hold. When the exit is mid-lease, the rent in force at sale is worth roughly 1/cap × itself, and that can swamp small differences in interim cash flow.

---

### 7. The anchor goes dark: what do co-tenancy clauses cost?
*Situational · lease-econ · advanced · retail · assetManagement/mortgageUw*

Your center's 50,000 SF junior anchor just closed. 30,000 SF of shop leases at $30/SF NNN have co-tenancy clauses: if the junior anchor stays dark for 6 months, those tenants can pay alternative rent of 50% of base for up to 12 months, then terminate if it hasn't been re-tenanted. The center trades at a 7.0% cap.

**Q: What's the NOI exposure, and how should you underwrite it?**

- ✅ **A.** ~$450k/yr of NOI (30,000 SF × $30 × 50%) once alternative rent kicks in, or ~$6.4M of value at 7%. If re-tenanting isn't credible inside 18 months, underwrite move-outs on top.
- ◻️ **B.** Only the junior anchor's own rent is at risk. *(Misses the co-tenancy contagion.)*
- ◻️ **C.** ~$900k/yr, because every co-tenancy tenant leaves immediately. *(Alternative rent comes before any termination right.)*
- ◻️ **D.** Nothing, because NNN means tenants still pay. *(NNN shifts expenses, not co-tenancy rights.)*

**Takeaway:** In retail, a single vacancy can trigger rent cuts across the center. Read the co-tenancy clauses before you price an anchor's renewal risk.

---

### 8. Revenue down 10%. What happens to GOP?
*Situational · sensitivity · intermediate · hotel · assetManagement*

Your hotel does $20M of revenue at a 35% GOP margin ($7.0M GOP). Of the $13M of operating expenses, about 60% is fixed (management, maintenance, base staffing) and 40% varies with revenue. Next year's budget assumes a 10% revenue decline.

**Q: Roughly how much does GOP fall?**

- ✅ **A.** ~21%. Revenue falls $2.0M while variable costs fall only $0.52M (26% × $2M). GOP goes to ~$5.5M, a ~31% margin.
- ◻️ **B.** 10%, in line with revenue. *(Ignores operating leverage.)*
- ◻️ **C.** ~29%, because the whole $2M drops through. *(Treats all costs as fixed.)*
- ◻️ **D.** ~5%, because management cuts costs to protect margin. *(Fixed costs can't be cut that fast.)*

**Takeaway:** Hotels carry high operating leverage. Know the fixed share of costs before you size debt, because a modest revenue drop becomes a much bigger GOP drop.

---

### 9. Exit cap or rent growth: which assumption matters more?
*Situational · sensitivity · intermediate · industrial · acquisitions*

You're underwriting a 200,000 SF warehouse at $1.6M NOI ($8/SF). The base case assumes 4% annual rent growth and a 5.5% exit cap on year-6 NOI (a 5-year hold). IC asks which downside matters more:

- **Downside 1:** exit cap widens 50 bps to 6.0%
- **Downside 2:** rent growth comes in at 2% instead of 4%

**Q: Which hurts exit value more?**

- ✅ **A.** Slower rent growth, but only slightly: ~-$3.3M (to ~$32.1M) vs ~-$2.9M (to ~$32.4M) for the cap move, from a ~$35.4M base.
- ◻️ **B.** The exit cap, by a wide margin, because cap rates always dominate. *(Not at these magnitudes.)*
- ◻️ **C.** Rent growth, by a wide margin, because it compounds for 5 years. *(It compounds, but the gaps end up close.)*
- ◻️ **D.** They cancel out. *(Both move value the same direction.)*

**Takeaway:** A 2-point cut in rent growth over 5 years is worth about as much as a 50 bps exit-cap move. Stress both, and stress them together.

---

### 10. Which tenant loss breaks the loan?
*Situational · sensitivity · intermediate · retail · mortgageUw*

A neighborhood center does $3.0M of rent revenue and $2.0M of NOI against $1.5M of annual debt service (1.33x DSCR). The anchor pays $1.2M of the rent; shop tenants pay $0.9M. For this exercise, assume lost rent drops straight to NOI (no recovery offset).

**Q: Which scenario pushes DSCR below 1.0x?**

- ✅ **A.** The anchor leaving. NOI drops to $0.8M (0.53x). The $0.5M cushion covers only ~17% of revenue, and the anchor alone is 40%.
- ◻️ **B.** 20% shop vacancy. *(Only -$0.18M, to ~1.21x.)*
- ◻️ **C.** A 5% rent cut across the center. *(-$0.15M, to 1.23x.)*
- ◻️ **D.** Any of them, because 1.33x has no cushion. *(Only the anchor loss breaks 1.0x.)*

**Takeaway:** DSCR cushion is a dollar figure. Compare it with your largest single-tenant exposure. That tells you more than the ratio alone.
