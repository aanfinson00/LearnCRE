# Question candidates — 2026-12-12

Daily question-generator run. Drafts only; nothing here is wired into the app yet.

## Where the bank is thin

The live `question_submissions` table couldn't be read because the `learncre` Supabase project is paused. These counts come from the shipped situational bank in `src/quiz/situational/` (71 cases):

| Category | Cases | | Asset class | Cases |
|---|---|---|---|---|
| deal-process | 21 | | multifamily | 11 |
| document-literacy | 13 | | office | 9 |
| investment-thesis | 9 | | mixed | 8 |
| pricing / risk / diagnostic | 7 each | | industrial | 3 |
| lease-econ | 2 | | retail | 2 |
| comp-selection | 2 | | hotel | 1 |
| sensitivity | 2 | | | |
| **absorption** | **1** | | | |

Also thin: `beginner` difficulty (4 of 71), the `development` role (9 tags), and the `psa` (1) and `om` (0) doc types.

The 10 drafts below cover the four thinnest categories. Each one is set in an under-represented asset class. The correct answer is marked ✅ and all the math has been checked.

---

### 1. How many months of supply is in the pipeline?
*absorption · industrial · intermediate · roles: development, acquisitions*

You're underwriting a 500,000 SF spec industrial development. The submarket has 50M SF of inventory at 4% vacancy. Net absorption has averaged 2.0M SF/yr over the last three years. Another 6.0M SF is under construction and will deliver within 12 months, none of it pre-leased.

**Q: How should you frame the lease-up risk on your building?**

- ✅ A. The pipeline equals ~36 months of demand (6.0M ÷ 167K SF/mo). On top of the existing 2.0M SF vacant, that's ~4 years of supply, so lengthen lease-up and add free rent.
- B. 4% vacancy is tight, so the building should lease within 6–9 months like recent deliveries.
- C. Your building is only 8% of the pipeline, so its share of absorption is ~160K SF/yr and lease-up is ~3 years. Underwrite exactly that.
- D. Absorption will rise to match new supply, so the pipeline doesn't matter.

**Takeaway:** Today's vacancy describes the past. Months of supply (pipeline ÷ monthly absorption) is the forward-looking number for lease-up. C is a trap: fair share is a sanity check, not a forecast.

---

### 2. Is 12% vacancy really 12%?
*absorption · office · advanced · roles: acquisitions, assetManagement*

A CBD office submarket reports 12% direct vacancy. Another 6% of inventory is listed for sublease, mostly by tech tenants with 4–6 years of term left, at asking rents 25–35% below direct. The sponsor's model assumes 12 months to lease your 80,000 SF vacant block.

**Q: What's wrong with the 12-month assumption?**

- ✅ A. Effective availability is ~18%, and discounted sublease space will absorb before direct space. Lengthen lease-up and stress the rent.
- B. Nothing. Sublease space is temporary and doesn't count toward vacancy.
- C. Sublease space only competes with Class B, so a Class A block is unaffected.
- D. The problem is the TI budget, not the timeline.

**Takeaway:** Shadow vacancy competes directly on price. Always look at total availability (direct + sublease), not headline vacancy.

---

### 3. What happens to comp-set occupancy when 200 keys open?
*absorption · hotel · beginner · roles: acquisitions, assetManagement*

Your hotel's competitive set has 1,200 rooms running at 72% occupancy. A new 200-key hotel opens next quarter. Demand (room-nights sold) is expected to stay flat for the next 12 months.

**Q: What's the comp set's occupancy in year 1, all else equal?**

- ✅ A. About 62%. Demand is 1,200 × 72% = 864 rooms/night, spread over 1,400 rooms.
- B. 72%. Occupancy is a market rate and supply doesn't change it.
- C. About 58%. 200 keys is ~14% of the base, so subtract 14 points.
- D. About 84%. The new hotel brings its own demand.

**Takeaway:** With flat demand, new supply dilutes occupancy in proportion to the larger room count. RevPAR index (fair share) then decides who absorbs the hit.

---

### 4. Which retail comps need an asterisk?
*comp-selection · retail · intermediate · roles: acquisitions, mortgageUw*

You're pricing a fee-simple, grocery-anchored center where the grocer leases its box. The broker's comp set:

- Comp 1: grocery-anchored, fee simple, grocer leases its box — 6.50% cap
- Comp 2: shadow-anchored; the grocer owns its pad and isn't in the sale — 7.25% cap
- Comp 3: grocery-anchored, but the anchor has gone dark and is still paying rent — 6.00% cap
- Comp 4: grocery-anchored, sold as a leasehold on a ground lease — 7.00% cap

**Q: Which comps can be used without adjustment?**

- ✅ A. Only Comp 1. Comp 2 has no anchor income and less control. Comp 3's cap is on rent that will likely end along with co-tenancy exposure. Comp 4 is a leasehold, so its cap isn't comparable to fee simple.
- B. All four. Averaging them washes out the differences.
- C. Comps 1 and 3. Both have a grocer paying rent.
- D. Comps 1, 2 and 4. Comp 3 is distressed so drop it, and the others are close enough.

**Takeaway:** In retail, the anchor's ownership, operating status and the interest being sold (fee vs. leasehold) can each move the cap by more than the submarket does.

---

### 5. $/unit or $/SF?
*comp-selection · multifamily · beginner · roles: acquisitions*

Your subject has 200 units averaging 1,050 SF. The best sales comp traded at $300,000/unit, and its units average 650 SF. The seller says, "Comps support $300K a door."

**Q: What's the problem with that statement?**

- ✅ A. The comp traded at ~$462/SF, and $300K/unit on your subject is only ~$286/SF. When unit sizes differ this much, $/unit is misleading, so adjust for size or use $/SF alongside it.
- B. None. $/unit is the standard multifamily metric.
- C. Bigger units always rent for less per unit, so the subject should trade below $300K/unit.
- D. Use $/SF only and ignore $/unit entirely.

**Takeaway:** $/unit only works when unit mix and size are similar. Cross-check with $/SF and rent per unit before accepting a "price per door" comp.

---

### 6. Higher face rent, worse deal?
*lease-econ · office · intermediate · roles: assetManagement, acquisitions*

Two 10-year proposals for the same 20,000 SF space (ignore escalations and discounting):

- Offer A: $40.00/SF, 12 months free rent, $80/SF TI
- Offer B: $36.00/SF, 3 months free rent, $40/SF TI

**Q: Which offer has the higher net effective rent?**

- ✅ A. Offer B, at ~$31.10/SF vs ~$28.00/SF. A: ($400 − $40 free − $80 TI) ÷ 10. B: ($360 − $9 free − $40 TI) ÷ 10.
- B. Offer A. $4/SF more face rent over 10 years is worth $40/SF.
- C. They're about equal. The extra concessions in A offset its higher rent.
- D. Offer A, because the higher face rent supports a higher appraised value.

**Takeaway:** Compare deals on net effective rent, not face rent. D is a real reason landlords sometimes accept A, but it doesn't change the NER math.

---

### 7. How do you underwrite a below-market renewal option?
*lease-econ · industrial · intermediate · roles: acquisitions, mortgageUw*

A 250,000 SF warehouse is 100% leased to one tenant until month 18. The tenant has one 5-year renewal option at a fixed $8.00/SF NNN. Market rent is $11.00/SF NNN. The sponsor's model rolls the space to market at expiry.

**Q: How should the renewal be underwritten?**

- ✅ A. Assume the tenant exercises at $8.00/SF. The option is the tenant's and it's $3/SF in the money, so mark-to-market is pushed out ~6.5 years.
- B. Roll to $11.00/SF. The landlord can refuse a below-market renewal.
- C. Probability-weight it 50/50 between renewal and vacancy.
- D. Roll to market, but add downtime in case the tenant leaves.

**Takeaway:** Renewal options are one-way and get exercised when they're in the money. A fixed-rate option below market is a liability to the landlord, not upside.

---

### 8. The anchor goes dark — how much inline NOI is at risk?
*lease-econ · retail · advanced · roles: assetManagement, mortgageUw · docType candidate: lease*

The anchor at a community center has gone dark. Inline tenants produce $1.2M of base rent NOI, and 60% of it comes from leases with this co-tenancy clause:

> "If the Anchor ceases operating for more than 12 consecutive months, Tenant may pay Alternative Rent equal to 50% of Base Rent until the Anchor premises are re-opened by a comparable retailer. If the failure continues for 24 months, Tenant may terminate this Lease on 90 days' notice."

**Q: What's the run-rate NOI exposure if the box isn't re-tenanted within 12 months?**

- ✅ A. About $360K/yr ($1.2M × 60% × 50%), plus the risk of losing those tenants entirely after month 24. The re-anchoring timeline is the key variable.
- B. About $720K/yr. All 60% of covered rent is lost.
- C. Nothing until month 24. Co-tenancy only matters at termination.
- D. About $600K/yr. Half of all inline rent drops to alternative rent.

**Takeaway:** Co-tenancy turns one vacancy into a cascade. Map which leases carry the clause, the cure periods, and how fast you can realistically re-anchor.

---

### 9. How far can NOI fall before the covenant trips?
*sensitivity · multifamily · beginner · roles: mortgageUw, assetManagement*

The property's NOI is $2.00M and annual debt service is $1.45M. The loan has a 1.20× DSCR covenant.

**Q: How much cushion does NOI have before breaching the covenant?**

- ✅ A. About 13%. Breakeven NOI is 1.20 × $1.45M = $1.74M, which is $260K (13%) below today's NOI.
- B. About 27%. NOI can fall to $1.45M before debt service isn't covered.
- C. About 20%. The covenant is 1.20×.
- D. About 38%. Today's DSCR is 1.38× and the covenant floor is 1.0×.

**Takeaway:** Covenant cushion = 1 − (covenant DSCR × debt service ÷ NOI). The covenant trips well before cash flow goes negative. B confuses breakeven with breach.

---

### 10. RevPAR is down 10% — what happens to NOI?
*sensitivity · hotel · advanced · roles: assetManagement, acquisitions, mortgageUw*

A select-service hotel does $10.0M of revenue and $3.0M of NOI (30% margin). Of its $7.0M in operating expenses, 65% is fixed (base labor, insurance, taxes, franchise minimums). The rest varies with revenue.

**Q: If RevPAR falls 10%, roughly how much does NOI fall?**

- ✅ A. About 25%. Revenue drops to $9.0M. Fixed costs stay at $4.55M and variable costs fall 10% to ~$2.21M, so NOI is ~$2.25M.
- B. About 10%. NOI moves with revenue.
- C. About 33%. The full $1.0M revenue loss hits NOI.
- D. About 15%. Cost cuts absorb most of the hit.

**Takeaway:** High fixed costs give hotels operating leverage: a 10% revenue drop becomes a ~25% NOI drop. That's why hotel caps and debt sizing are more conservative than for leased assets.
