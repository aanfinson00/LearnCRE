# Question candidates — 2026-12-18

Daily question-generator run. Ten candidate situational cases aimed at the thinnest parts of the live bank. None are wired into the app yet. Review them, then port the keepers into `src/quiz/situational/` (each one maps to the `SituationalCase` fields: `title`, `category`, `difficulty`, `roles`, `assetClass`, `scenario`, `data`, `question`, `options`, `takeaway`, `tips`).

## Where the bank is thin (live `SITUATIONAL_CASES`, n = 71)

| Dimension | Thin spots | For comparison |
|---|---|---|
| Category | **absorption 1**, **comp-selection 2**, **lease-econ 2**, **sensitivity 2** | deal-process 21, document-literacy 13, investment-thesis 9 |
| Asset class | **hotel 1**, **retail 2**, **industrial 3** | multifamily 11, office 9 |
| Difficulty | **beginner 4** | intermediate 33, advanced 34 |
| Role | **development 9** | acquisitions 40, assetManagement 31 |

The Supabase `learncre` project is paused, so community submission status (pending/approved) wasn't checked. Counts are from the cases that ship in the repo.

## What this batch adds

| # | Title | Category | Asset | Difficulty | Roles |
|---|---|---|---|---|---|
| 1 | How long to fill the spec building? | absorption | industrial | intermediate | development, acquisitions |
| 2 | What occupancy does a new hotel open at? | absorption | hotel | beginner | development, acquisitions |
| 3 | Which retail comps actually price this center? | comp-selection | retail | intermediate | acquisitions |
| 4 | Is $/unit the right yardstick here? | comp-selection | multifamily | beginner | acquisitions, mortgageUw |
| 5 | Which industrial lease offer is actually better? | lease-econ | industrial | beginner | assetManagement |
| 6 | The anchor went dark but still pays rent — so what? | lease-econ | retail | intermediate | assetManagement, acquisitions |
| 7 | Cost overrun or rent miss — which hurts more? | sensitivity | multifamily | intermediate | development |
| 8 | How much NOI does a 10% RevPAR drop cost? | sensitivity | hotel | intermediate | assetManagement |
| 9 | Renew below market or roll the dice? | lease-econ | office | beginner | assetManagement |
| 10 | Is a 120 RevPAR index real? | comp-selection | hotel | intermediate | assetManagement |

---

### 1. How long to fill the spec building?
*absorption · industrial · intermediate · development, acquisitions*

You're underwriting a 400,000 SF speculative bulk industrial building that delivers next quarter. The submarket has 20M SF of existing inventory at 6% vacancy. 1.5M SF of new product (including yours) is delivering over the same period. Net absorption has averaged 250,000 SF per quarter.

- **Subject size:** 400,000 SF (vacant at delivery)
- **Existing inventory / vacancy:** 20M SF / 6%
- **New deliveries (incl. subject):** 1.5M SF
- **Net absorption:** 250,000 SF/quarter

**Q: If the building captures its fair share of absorption, roughly how long is lease-up?**

- ✅ **About 11 quarters.** Competing available space is 1.2M SF existing vacancy plus 1.5M SF of new supply, or 2.7M SF in total. The subject is 400k ÷ 2.7M ≈ 15% of it, so its fair share is ~37k SF/quarter, and 400k ÷ 37k ≈ 10.8 quarters.
- ◻️ **About 2 quarters.** 400k ÷ 250k assumes you capture all of the submarket's absorption. That only happens with a meaningful rent or concession advantage, and then you need to underwrite that discount.
- ◻️ **About 6–7 quarters.** This counts existing vacancy plus your building (1.6M SF) but leaves out the other 1.1M SF of new deliveries competing for the same tenants.
- ◻️ **It can't be estimated without pre-leasing data.** Pre-leasing helps, but fair-share capture is the standard first-pass estimate, and IC will expect it.

**Takeaway:** Lease-up time is size ÷ (your share of available space × absorption). Every competing vacant SF, new or existing, dilutes your share. Underwrite above fair share only if you can say why: newer product, better clear height, or a lower rent.

---

### 2. What occupancy does a new hotel open at?
*absorption · hotel · beginner · development, acquisitions*

A developer's pro forma for a new 150-key select-service hotel shows Year 1 occupancy of 75%, which matches the competitive set's trailing occupancy. Your consultant says new hotels in this market typically ramp at 80% of the comp set's occupancy in Year 1, 90% in Year 2, and 100% by Year 3.

- **Comp set occupancy:** 75%
- **Year 1 / 2 / 3 penetration:** 80% / 90% / 100%
- **Pro forma Year 1 occupancy:** 75%

**Q: What Year 1 occupancy should you underwrite?**

- ✅ **60%.** 75% × 80% penetration. A new hotel has no repeat guests, no group base and no reviews yet, so it gets less than its fair share at first.
- ◻️ **75%.** This assumes a 100% fair share on day one, which is the error in the pro forma.
- ◻️ **80%.** This mistakes the penetration index for an occupancy rate.
- ◻️ **67.5%.** That's the Year 2 figure (75% × 90%), one year too early.

**Takeaway:** Hotel absorption runs through penetration (subject ÷ comp set). Stabilization takes years, not months. Underwrite the ramp explicitly instead of starting at the comp set's number.

---

### 3. Which retail comps actually price this center?
*comp-selection · retail · intermediate · acquisitions*

You're pricing a 120,000 SF grocery-anchored center. The grocer is a strong regional operator with 12 years of remaining term. The broker gives you five comps from the same metro.

- **Comp A:** Grocery-anchored, same trade area, 5 months ago — 7.00%
- **Comp B:** Grocery-anchored, adjacent trade area, 3 months ago — 6.75%
- **Comp C:** Former grocery-anchored center, anchor went dark last year — 9.00%
- **Comp D:** Single-tenant grocery store sale-leaseback — 5.50%
- **Comp E:** Grocery-anchored, same trade area, 7 months ago — 7.25%

**Q: How should you build the cap-rate view?**

- ✅ **Use A, B and E (~7.0%), and exclude C and D.** C is distressed (dark anchor, co-tenancy exposure, different buyer pool). D is a single-tenant net lease, where the rent is set by the seller and priced like a bond. Neither is comparable to a stabilized multi-tenant center.
- ◻️ **Average all five (7.1%). The high and low outliers cancel out.** The number happens to land close, but it's right for the wrong reason. Drop D alone and the average jumps to 7.5%. A process that depends on outliers cancelling can't be defended.
- ◻️ **Lean on D. The grocer is the credit, so price it like the sale-leaseback.** The center's value also depends on inline tenants, which turn over and carry far more risk than a single net lease.
- ◻️ **Lean on C, to be conservative.** Conservatism belongs in your assumptions, not in your comp selection. Pricing a healthy center off a distressed trade will lose every deal.

**Takeaway:** In retail, match on format and anchor health, not just on "grocery". A sale-leaseback and a dark-anchor center are different products from a stabilized grocery-anchored center.

---

### 4. Is $/unit the right yardstick here?
*comp-selection · multifamily · beginner · acquisitions, mortgageUw*

You're valuing a 200-unit urban multifamily building with a studio-heavy mix: average unit size is 650 SF. The broker's comps are suburban garden assets averaging 1,000 SF per unit that traded at about $300,000 per unit.

- **Subject:** 200 units × 650 SF = 130,000 SF
- **Comp average:** $300,000/unit, 1,000 SF/unit (≈ $300/SF)

**Q: What's the better starting point for value?**

- ✅ **About $39M on a $/SF basis, adjusted up somewhat because small units rent at a higher $/SF, then checked against NOI and a cap rate.** When unit sizes differ by 35%+, $/unit treats a studio and a 2-bedroom as the same thing.
- ◻️ **$60M (200 × $300k). $/unit is the multifamily standard.** It is the standard when unit mixes are similar. Here it overstates value by roughly 50%.
- ◻️ **Average the two methods ($49.5M).** Splitting the difference between a valid metric and an invalid one doesn't make the answer more accurate.
- ◻️ **Neither. Only replacement cost matters for urban product.** Replacement cost is a useful sanity check, but buyers price stabilized assets on income and comps.

**Takeaway:** Check that the unit of comparison matches the product. When unit sizes differ a lot, normalize to $/SF and let income decide the answer.

---

### 5. Which industrial lease offer is actually better?
*lease-econ · industrial · beginner · assetManagement*

You have two proposals for a 5-year NNN lease on 100,000 SF of industrial space.

- **Offer A:** $10.50/SF/yr, 6 months free, $5.00/SF TI
- **Offer B:** $9.75/SF/yr, 1 month free, $2.00/SF TI

**Q: Which offer is better for the landlord on a net effective basis (undiscounted)?**

- ✅ **Offer B, at ~$9.19/SF vs ~$8.45/SF.** A: (5 × $10.50 − 0.5 × $10.50 − $5.00) ÷ 5 = $8.45. B: (5 × $9.75 − $9.75/12 − $2.00) ÷ 5 = $9.19.
- ◻️ **Offer A, because the face rent is 75¢ higher.** Face rent ignores concessions. Six months free plus a bigger TI more than wipes out the premium.
- ◻️ **They're about equal.** They differ by ~$0.74/SF/yr, or ~$370k over the term on 100k SF.
- ◻️ **Offer A, because higher face rent supports a higher appraised value.** Some owners do chase face rent for that reason, but appraisers and buyers increasingly underwrite net effective rent. This is a tactic, not economics.

**Takeaway:** Net effective rent = (total rent − free rent − TI/concessions) ÷ term. Always compare offers on NER, then decide whether a face-rent optic is worth paying for.

---

### 6. The anchor went dark but still pays rent — so what?
*lease-econ · retail · intermediate · assetManagement, acquisitions*

A grocery anchor at a center you own has closed its store but keeps paying rent under its lease. The center has 40,000 SF of inline space at an average of $30/SF. 60% of the inline GLA has co-tenancy clauses: if the anchor stays dark for 12 months, those tenants can pay 50% of base rent, and after 24 months they can terminate.

- **Inline GLA / rent:** 40,000 SF / $30/SF
- **Inline GLA with co-tenancy:** 60%
- **Alternative rent:** 50% after 12 months dark
- **Kick-out right:** after 24 months dark

**Q: How should you underwrite this?**

- ✅ **Haircut inline rent by ~$360k/yr starting in month 13 (24,000 SF × $30 × 50%), and model kick-out and re-leasing risk from month 24 unless the anchor box is re-tenanted.** Today's NOI is intact, but the contractual cliff is already set.
- ◻️ **No impact. The anchor is still paying rent, so NOI is unchanged.** True for today only. Co-tenancy moves the risk onto the inline tenants, who are the center's real rent base on a per-SF basis.
- ◻️ **Haircut all inline rent by 50% immediately.** This applies the clause to tenants who don't have it, and ignores the 12-month cure period.
- ◻️ **Ignore it. Co-tenancy clauses are rarely enforced.** Tenants enforce them precisely when foot traffic drops, which is exactly what's happening here.

**Takeaway:** A dark anchor that pays rent is a countdown clock, not a non-event. Read the co-tenancy provisions, quantify the rent at risk by date, and price the cost of re-tenanting the box.

---

### 7. Cost overrun or rent miss — which hurts more?
*sensitivity · multifamily · intermediate · development*

Your ground-up multifamily deal pencils at a 6.0% yield on cost. IC asks which downside hurts yield on cost more: a 10% hard-cost overrun or a 5% miss on stabilized rents.

- **Total project cost:** $50.0M (hard costs $35.0M)
- **Stabilized revenue / opex:** $4.8M / $1.8M
- **Stabilized NOI:** $3.0M → 6.0% YoC

**Q: Which scenario does more damage?**

- ✅ **The 5% rent miss: YoC falls to ~5.52% vs ~5.61% for the overrun.** Rent miss: revenue $4.56M − opex $1.8M = NOI $2.76M on $50M. Overrun: $3.0M ÷ $53.5M. Because opex is largely fixed, a 5% revenue miss becomes an 8% NOI miss.
- ◻️ **The cost overrun, because 10% is twice as big as 5%.** The percentages apply to different bases. Operating leverage magnifies the revenue miss.
- ◻️ **They're identical in effect.** They're close (~9 bps apart), but not identical, and the gap grows with higher expense ratios.
- ◻️ **Neither matters if the exit cap holds.** Exit value is NOI ÷ cap, so a lower NOI lowers the exit value too.

**Takeaway:** Stress revenue and cost on the same yield-on-cost basis. Fixed opex gives NOI leverage to rents, so a "small" rent miss is often the bigger risk.

---

### 8. How much NOI does a 10% RevPAR drop cost?
*sensitivity · hotel · intermediate · assetManagement*

A full-service hotel earns $20M of total revenue and $5M of NOI. Of the $15M in expenses, $10.5M is effectively fixed in the short run (management, insurance, taxes, base payroll). The remaining $4.5M scales with revenue. Next year's budget assumes RevPAR falls 10%, and all revenue moves with it.

- **Revenue / NOI:** $20M / $5M
- **Fixed / variable costs:** $10.5M / $4.5M (22.5% of revenue)

**Q: Roughly how much does NOI fall?**

- ✅ **About 31%, to ~$3.45M.** Revenue $18M − fixed $10.5M − variable $4.05M = $3.45M. A 10% top-line drop becomes a ~3× bigger NOI drop.
- ◻️ **About 10%.** This assumes every cost is variable. Hotels have the highest operating leverage of the major asset classes.
- ◻️ **About 40%.** This treats every lost revenue dollar as a lost NOI dollar ($2M ÷ $5M) and ignores the variable-cost savings.
- ◻️ **About 20%.** There isn't a clean derivation. This is the kind of gut feel the question is meant to correct.

**Takeaway:** Hotel NOI is a levered bet on RevPAR. Split costs into fixed and variable before you budget a downside case, and expect NOI to move several times faster than revenue.

---

### 9. Renew below market or roll the dice?
*lease-econ · office · beginner · assetManagement*

A 10,000 SF office tenant offers to renew for 5 years at $30/SF. Market rent is $34/SF, but if the tenant leaves you expect 9 months of downtime, $50/SF in TI for a new tenant and a 6% leasing commission. The renewal needs $15/SF of TI and a 3% commission.

- **Renewal:** $30/SF × 5 yrs, $15 TI, 3% LC
- **New lease:** $34/SF × 5 yrs, 9 mo downtime, $50 TI, 6% LC

**Q: Over 5 years, which is better per SF (undiscounted)?**

- ✅ **Renew: ~$130.5/SF net vs ~$84.3/SF for re-leasing.** Renew: $150 − $15 − $4.5. Re-lease: $34 × 51/12 = $144.5 − $50 − $10.2.
- ◻️ **Re-lease. $34 beats $30 by 13%.** Downtime and higher re-leasing costs wipe out about four years of the rent premium.
- ◻️ **Roughly even.** They're ~$46/SF apart, or ~$460k on 10,000 SF.
- ◻️ **Re-lease, because the higher rent raises the building's value at sale.** Only if the higher rent is in place when you sell, and even then you've spent more than the value gain to get there.

**Takeaway:** A bird in hand is worth a lot in office. Compare renewal and re-leasing on net dollars after downtime, TI and commissions, not on headline rent.

---

### 10. Is a 120 RevPAR index real?
*comp-selection · hotel · intermediate · assetManagement*

Your hotel manager reports that your upscale select-service hotel runs a 120 RevPAR index and asks for an incentive fee. You check the STR competitive set: it holds three economy hotels and one midscale property. The four nearest upscale select-service hotels aren't in it.

- **Subject RevPAR:** $120
- **Reported comp set RevPAR:** $100 → index 120
- **Upscale peers' RevPAR:** $126

**Q: What's the right response?**

- ✅ **Rebuild the comp set with chain-scale peers. Against upscale competitors the index is ~95, which means the hotel is losing share.** A comp set made of lower chain scales inflates the index by design.
- ◻️ **Pay the fee. An index above 100 means the hotel is beating its market.** Only if the comp set is the market the hotel actually competes in, and here it isn't.
- ◻️ **Use the average of both comp sets (index ~107).** Blending a valid peer group with an invalid one hides the share loss.
- ◻️ **Ignore the index and look only at absolute RevPAR growth.** Absolute growth mixes market moves with property performance. A correct index is what separates the two.

**Takeaway:** A RevPAR index is only as honest as its comp set. Match chain scale, location and demand segments, and be skeptical of any comp set picked by the party whose fee depends on it.
