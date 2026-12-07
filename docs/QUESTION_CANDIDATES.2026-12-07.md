# Question candidates — 2026-12-07

Ten candidate situational questions for the thinnest areas of the bank. Nothing
here is wired into the app: mark each `[x]` accept / `[r]` reject / edit in
place, and accepted ones can be turned into `src/quiz/situational/<id>.ts`
cases.

## How the gaps were measured

Counts come from the situational cases in the repo (`src/quiz/situational/`, 71
cases). The Supabase `question_submissions` table, which holds the
approved / integrated statuses, could not be read: the `learncre` project is
paused. If approval counts there differ from what is in the repo, the targeting
below may be off.

| Category | Cases | | Cut | Cases |
|---|---|---|---|---|
| absorption | **1** | | beginner difficulty | **4** of 71 |
| comp-selection | **2** | | hotel | **1** |
| lease-econ | **2** | | retail | **2** |
| sensitivity | **2** | | industrial | **3** |
| diagnostic / pricing / risk | 7 each | | development role | **9** |
| investment-thesis | 9 | | mortgageUw role | 19 |
| document-literacy | 13 | | | |
| deal-process | 21 | | | |

The ten candidates: 3 absorption, 2 comp-selection, 2 lease-econ, 3
sensitivity. Within those they lean beginner (4), retail / industrial (4), and
development / mortgage UW roles (4).

---

## 1. [ ] Leasing was strong, so why did vacancy rise?
*absorption · beginner · industrial · acquisitions / development* — `net-vs-gross-absorption`

A broker's market report leads with "1.2M SF of leasing activity this year" for a 20M SF industrial submarket. The same report shows 1.5M SF of move-outs and 400K SF of speculative deliveries, none of it pre-leased. The year started at 6.0% vacancy.

- **Inventory (start):** 20.0M SF
- **Starting vacancy:** 6.0% (1.2M SF)
- **Gross leasing:** 1.2M SF
- **Move-outs:** 1.5M SF
- **Spec deliveries:** 400K SF, 0% pre-leased

**Q: Where does vacancy end the year?**

- ✅ **About 9.3%.** Net absorption is 1.2M − 1.5M = −300K SF. Vacant space becomes 1.2M + 0.3M + 0.4M = 1.9M SF on a 20.4M SF base.
- ◻️ **About 2.0%.** Treats gross leasing as if it were net absorption and ignores the move-outs.
- ◻️ **About 7.5%.** Gets net absorption right but leaves the new deliveries out of both vacant space and inventory.
- ◻️ **About 7.8%.** Adds the deliveries but ignores the negative net absorption.

**Takeaway:** Gross leasing counts signatures; net absorption counts the change in occupied space. Vacancy moves on net absorption and new supply, so a strong leasing headline can sit alongside rising vacancy.

## 2. [ ] The pro forma says 25 leases a month
*absorption · intermediate · multifamily · development* — `lease-up-pace-carry`

Your 280-unit project receives its TCO next month with 40 units pre-leased. The pro forma assumes 25 net leases a month to reach 93% stabilized occupancy. Two competing lease-ups opened nearby this quarter, and the three most recent deliveries in the submarket averaged 18 net leases a month. The construction loan is $48M at 7.5% interest-only.

- **Units:** 280
- **Stabilization target:** 93% (260 units)
- **Pre-leased at TCO:** 40
- **Pro forma pace:** 25/month
- **Recent comp pace:** 18/month
- **Loan carry:** about $300K/month

**Q: What does underwriting to the comp pace do to the timeline and the interest reserve?**

- ✅ **Stabilization moves from about 9 months to about 12, adding roughly $1.0M of carry before any offsetting rent.** 220 units ÷ 25 = 8.8 months; 220 ÷ 18 = 12.2 months; 3.4 months × $300K ≈ $1.0M.
- ◻️ **Little changes, because pre-leasing covers the gap.** The 40 pre-leased units are already netted out of the 220 still to lease.
- ◻️ **Stabilization moves to about 16 months.** Divides all 280 units by 18 and ignores both the 93% target and the pre-leasing.
- ◻️ **Stabilization moves to about 14 months.** Divides 260 by 18 and forgets the 40 pre-leased units.

**Takeaway:** Lease-up pace should come from what competing deliveries achieved, and every month of slippage is a month of loan carry. Size the interest reserve to the comp pace.

## 3. [ ] How many years of supply are really out there?
*absorption · intermediate · office · acquisitions* — `years-of-supply-shadow-space`

You are underwriting an office building with a 60,000 SF vacant block. The broker quotes "about four years of supply" in the submarket, based on 1.8M SF of direct vacancy and 420K SF of trailing twelve-month net absorption. The submarket also has 300K SF of sublease space on the market and a 250K SF building under construction that is 40% pre-leased.

- **Direct vacant:** 1.8M SF
- **Sublease available:** 300K SF
- **Under construction:** 250K SF, 40% pre-leased
- **Trailing 12-month net absorption:** 420K SF

**Q: What years-of-supply figure should drive your lease-up assumption?**

- ✅ **About 5.4 years.** Tenants can choose direct space, sublease space or the unleased part of the new building: (1.8M + 0.3M + 0.15M) ÷ 0.42M.
- ◻️ **About 4.3 years.** Direct vacancy only. Sublease space competes for the same tenants, usually at a discount.
- ◻️ **About 5.0 years.** Adds sublease space but leaves out the 150K SF of unleased new construction.
- ◻️ **About 5.6 years.** Counts the whole 250K SF building, including the 100K SF already pre-leased.

**Takeaway:** Count every block a tenant could lease in place of yours: direct, sublease and unleased pipeline. Direct vacancy alone understates the competition.

## 4. [ ] Which centers are comps for a grocery-anchored deal?
*comp-selection · intermediate · retail · acquisitions* — `retail-comp-anchor-type`

You are pricing a 95,000 SF neighborhood center anchored by a grocer that owns no part of the site and has 12 years left on its lease. The broker's comp set averages a 6.4% cap rate across four trades in the same metro, all closed in the last nine months.

- **Comp A:** grocery-anchored, grocer on a 14-year lease — 5.9%
- **Comp B:** shadow-anchored (grocer owns its own parcel) — 6.5%
- **Comp C:** unanchored strip center — 7.1%
- **Comp D:** power center with three big-box tenants — 6.1%
- **Broker's average:** 6.4%

**Q: How should you use this comp set?**

- ✅ **Weight Comp A most heavily, use B as an upper bound, and set C and D aside.** Only A has the same income: a grocer paying rent on a long lease. In B the anchor draws traffic but pays the owner nothing.
- ◻️ **Use the 6.4% average, since all four are recent and in the same metro.** Recency and location do not make the income comparable.
- ◻️ **Use Comp D, since big-box credit is closest to grocer credit.** Power centers have a different tenant mix, lease rollover profile and buyer pool.
- ◻️ **Drop Comp A as an outlier because it is the lowest cap rate.** It is the lowest because it is the most similar asset.

**Takeaway:** In retail, anchor type and who collects the anchor's rent define the comp set. Pick comps by how alike the income is, then adjust for the differences.

## 5. [ ] Which lease comp is actually the stronger rent?
*comp-selection · intermediate · office · asset management / acquisitions* — `lease-comp-face-vs-effective`

You are setting the asking rent for a vacant floor. A leasing broker cites two recent ten-year deals in comparable buildings and argues Comp A proves the market is at $40/SF.

- **Comp A:** $40.00/SF face, 12 months free, $100/SF TI
- **Comp B:** $36.00/SF face, 3 months free, $40/SF TI
- **Term:** 10 years each, flat rent
- **Basis:** simple average, no discounting

**Q: Which comp shows the stronger rent, and at roughly what effective level?**

- ✅ **Comp B, at about $31/SF effective against about $26/SF for Comp A.** A: ($400 − $40 free − $100 TI) ÷ 10 = $26.00. B: ($360 − $9 − $40) ÷ 10 = $31.10.
- ◻️ **Comp A, at $40/SF.** Face rent ignores $140/SF of concessions.
- ◻️ **Comp A, at about $36/SF effective.** Deducts the free rent but not the TI.
- ◻️ **They are equivalent once concessions are netted.** They are about $5/SF a year apart.

**Takeaway:** Compare lease comps on net effective rent. A high face rent bought with free rent and TI can be the weaker deal.

## 6. [ ] The year-end CAM true-up
*lease-econ · beginner · retail · asset management* — `cam-reconciliation-pro-rata`

A tenant occupies 12,000 SF of an 80,000 SF shopping center on a NNN lease that defines its share as its area over the center's total leasable area. Actual CAM, tax and insurance costs for the year came to $640,000. The tenant paid estimates of $7,000 a month. The center averaged 70,000 SF occupied.

- **Tenant area:** 12,000 SF
- **Center leasable area:** 80,000 SF
- **Average occupied area:** 70,000 SF
- **Actual recoverable expenses:** $640,000
- **Estimates paid:** $7,000/month

**Q: What does the reconciliation show?**

- ✅ **The tenant owes $12,000.** Its share is 12,000 ÷ 80,000 = 15%, or $96,000, against $84,000 paid.
- ◻️ **The landlord owes the tenant $12,000.** Right amount, wrong direction: the estimates fell short of actual.
- ◻️ **The tenant owes $25,700.** Uses occupied area as the denominator (17.1%). This lease says leasable area, so the landlord bears the share for vacant space.
- ◻️ **The tenant owes $96,000.** That is the full-year share with no credit for estimates already paid.

**Takeaway:** Pro-rata share is whatever the lease defines. With a leasable-area denominator, the landlord pays the vacant space's share of expenses.

## 7. [ ] Renew at $9 or chase $10?
*lease-econ · intermediate · industrial · asset management / acquisitions* — `renewal-vs-new-tenant-ner`

Your tenant in a 150,000 SF warehouse will renew for five years at $9.00/SF NNN. Your leasing broker thinks a new tenant would pay $10.00/SF and recommends letting the lease expire. Compare the two over the same 60 months, on a per-SF basis and without discounting.

- **Renewal:** $9.00/SF, 5 years, $2.00 TI, 2% commission, no downtime
- **New tenant:** $10.00/SF, 5 years, $8.00 TI, 6% commission
- **New-tenant downtime:** 9 months vacant, then 3 months free
- **Carry while vacant:** $3.00/SF a year of unrecovered expenses

**Q: Which path produces more net income over the 60 months?**

- ✅ **Renewal, by about $15/SF.** Renewal: $45.00 − $2.00 − $0.90 = $42.10. New tenant: 48 paying months = $40.00, less $8.00 TI, $3.00 commission and $2.25 carry = $26.75. Crediting the new lease's extra 12 months of term (+$10.00) still leaves it about $5/SF behind.
- ◻️ **The new tenant, by $5/SF.** Compares $50 to $45 of face rent and ignores downtime, free rent and leasing costs.
- ◻️ **The new tenant, once the higher rent is capitalized at sale.** A $1.00/SF rent premium rarely offsets about $15/SF of lost income and added cost, and a vacant building at sale is worth less.
- ◻️ **About even.** The gap is about a third of the renewal's net income.

**Takeaway:** A renewal's advantage is the downtime, free rent, TI and commission it avoids. Work out the new rent needed to break even before letting a tenant leave.

## 8. [ ] A 50 bps cap move or a 5% NOI miss?
*sensitivity · beginner · multifamily · acquisitions* — `cap-vs-noi-sensitivity`

Your exit assumption is $2.0M of NOI at a 5.0% cap rate, a $40.0M sale. Your manager asks which downside to stress first: the exit cap rate widening by 50 bps, or exit NOI coming in 5% below plan.

- **Exit NOI:** $2.0M
- **Exit cap rate:** 5.0%
- **Base exit value:** $40.0M
- **Stress A:** exit cap 5.5%
- **Stress B:** NOI −5%

**Q: Which stress takes more off the exit value?**

- ✅ **The cap move: about −9% against −5%.** $2.0M ÷ 5.5% = $36.4M. A 5% NOI miss gives $38.0M.
- ◻️ **The NOI miss, because it is 5% and the cap move is only half a point.** 50 bps on a 5.0% cap is a 10% change in the cap rate.
- ◻️ **They are the same.** That holds for 25 bps, which costs about 5% here. 50 bps is roughly double.
- ◻️ **The cap move, at about −0.5%.** Subtracts the basis points from value instead of dividing NOI by the new cap rate.

**Takeaway:** At a 5% cap, each 25 bps is worth about 5% of value. The lower the cap rate, the more each basis point matters.

## 9. [ ] Cost overrun or rent miss: which hurts the margin more?
*sensitivity · intermediate · multifamily · development* — `dev-margin-cost-vs-rent`

A development budget totals $60M. Stabilized revenue is $6.6M against $2.4M of operating expenses, and you value the finished asset at a 5.5% cap rate. The investment committee asks whether a 10% cost overrun or a 10% rent shortfall does more damage. Assume operating expenses do not change.

- **Total cost:** $60.0M
- **Stabilized revenue / OpEx:** $6.6M / $2.4M
- **Stabilized NOI:** $4.2M (7.0% yield on cost)
- **Exit cap:** 5.5%
- **Base value / profit:** $76.4M / $16.4M (27% of cost)

**Q: Which stress leaves the thinner profit margin?**

- ✅ **The rent shortfall: profit falls to about $4.4M, against about $10.4M for the overrun.** Revenue of $5.94M gives NOI of $3.54M, 16% lower because expenses are fixed. Value drops to $64.4M. The overrun only raises cost to $66M.
- ◻️ **The cost overrun, because it is $6M of cash and the rent miss is only $660K a year.** The $660K is capitalized at 5.5%, which is $12M of value.
- ◻️ **They are equal, since both are 10%.** Fixed expenses turn a 10% rent miss into a 16% NOI miss.
- ◻️ **The rent shortfall, with profit of about $8.7M.** Cuts NOI by 10% and misses the operating leverage.

**Takeaway:** A rent miss is magnified twice: fixed expenses turn it into a larger NOI miss, and the cap rate capitalizes that into value. Stress revenue before cost.

## 10. [ ] What a one-point rate move does to refinance proceeds
*sensitivity · intermediate · mixed · mortgage UW / portfolio management* — `refi-proceeds-rate-sensitivity`

A loan with a $32.0M balance matures next year. The property produces $3.0M of NOI, and lenders are sizing to a 1.25x DSCR on a 30-year amortization schedule. You modeled the refinance at 6.0%; quotes are now coming in at 7.0%.

- **NOI:** $3.0M
- **Minimum DSCR:** 1.25x (maximum debt service $2.4M)
- **Loan constant at 6.0%:** 7.19%
- **Loan constant at 7.0%:** 7.98%
- **Existing balance:** $32.0M

**Q: What does the rate move do to the refinance?**

- ✅ **Proceeds fall about 10%, from $33.4M to $30.1M, turning a small cash-out into a cash-in of about $1.9M.** $2.4M ÷ 7.19% = $33.4M; $2.4M ÷ 7.98% = $30.1M.
- ◻️ **Proceeds fall about 14%, to $28.6M.** Scales by 6/7, which is interest-only math. With amortization the constant rises less than the rate does.
- ◻️ **Proceeds fall about 1%, in line with the one-point move.** Confuses a percentage point of rate with a percent of proceeds.
- ◻️ **Nothing changes, because sizing is driven by LTV.** At these rates DSCR is the binding constraint, and it moves with the rate.

**Takeaway:** When DSCR is the binding constraint, proceeds move with the loan constant. Near these rates, a one-point rate increase cuts proceeds by about 10%.
