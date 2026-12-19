# Question candidates — 2026-12-19

Daily question-generator run. These are **draft phrasings** for review, not yet
wired into `src/quiz/situational/`. Each is shaped to drop into the
`SituationalCase` interface (`src/types/situational.ts`) once approved.

## Coverage snapshot (shipped situational bank, 72 cases)

The live `learncre` Supabase project is paused, so approved-submission counts
couldn't be pulled; the shipped bank is used as the approved set. (Quiz
templates are even — exactly one per `kind` — so the gaps are all in
situational cases.)

| Dimension | Thinnest buckets (count) | Heaviest bucket |
|---|---|---|
| Category | absorption (1), comp-selection (2), lease-econ (2), sensitivity (2) | deal-process (21) |
| Asset class | hotel (1), retail (2), industrial (3) | multifamily (11) |
| Role tag | development (9) | acquisitions (40) |
| Difficulty | beginner (4) | advanced (34) |
| Doc excerpt type | psa (1) | lpa / loan (4) |

Today's 10 target those buckets. Net effect if all are approved:
absorption +3, comp-selection +2, lease-econ +2, sensitivity +2, PSA +1;
hotel +2, retail +2, industrial +3; development +3; beginner +3.

---

### 1. Your spec building vs. 1.8M SF of competing supply
`absorption · industrial · intermediate · roles: development, acquisitions`

**Scenario.** You're underwriting a 300,000 SF multi-tenant spec industrial
building. The submarket has 1.2M SF currently vacant, and 1.8M SF of new spec
space (including yours) delivers over the next two quarters. Net absorption has
averaged 250,000 SF per quarter for two years. The developer's pro forma
assumes the building is 100% leased within 12 months of delivery.

- **Your building:** 300,000 SF
- **Existing vacant:** 1.2M SF
- **New spec deliveries (incl. yours):** 1.8M SF
- **Submarket net absorption:** 250,000 SF/qtr
- **Pro forma lease-up:** 12 months

**Q: How should you underwrite lease-up?**

- ✅ **Use a fair-share check: you're ~10% of available space (300k ÷ 3.0M), so at market pace you'd capture ~25k SF/qtr, or ~3 years to lease up. Underwrite 24–36 months with a lease-up reserve and treat 12 months as upside.** Fair share is the honest baseline. Beating it takes a real edge, like clear height, location or a pre-lease. Without one, 12 months assumes you take 4x your share.
- ◻️ 12 months is fine: the submarket absorbs ~1M SF a year and your building is only 300k. *(Ignores the 2.7M SF of other space competing for the same tenants.)*
- ◻️ About 6 months: industrial demand is strong and the pro forma is conservative. *(Narrative, not math. The data says the opposite.)*
- ◻️ You can't estimate lease-up without signed LOIs. *(You can and should. Fair-share capture is the standard first pass.)*

**Takeaway:** Total submarket absorption isn't your absorption. Divide your SF by all available space to get your fair share, then justify any assumption faster than that.

---

### 2. How long to stabilize the new building?
`absorption · multifamily · beginner · roles: development, assetManagement`

**Scenario.** A new 240-unit apartment building opens 0% leased. The leasing team
signs about 22 leases a month, but about 4 a month are lost to cancellations and
early move-outs. Stabilization is defined as 93% occupied.

- **Units:** 240
- **Gross leases/month:** 22
- **Cancellations + move-outs/month:** 4
- **Stabilized occupancy:** 93%

**Q: About how long until the building stabilizes?**

- ✅ **About 12½ months. 93% × 240 ≈ 223 units, at a net pace of 18/month (22 − 4).**
- ◻️ About 10 months. *(223 ÷ 22 uses gross leases, the most common lease-up mistake.)*
- ◻️ About 13⅓ months. *(240 ÷ 18 leases to 100%, but the target is 93%.)*
- ◻️ About 11 months. *(Splits the difference between gross and net. Not a method.)*

**Takeaway:** Lease-up pace is **net** of cancellations and move-outs, and the target is stabilized occupancy, not 100%.

---

### 3. Which comp prices a grocery-anchored center?
`comp-selection · retail · intermediate · roles: acquisitions, mortgageUw`

**Scenario.** You're pricing a 110,000 SF grocery-anchored center. The grocer does
$650/SF in sales and has 9 years of term left. The broker's comp sheet:

- **Comp A:** Power center, shadow-anchored by a Target that owns its own pad (not in the sale). 6.25% cap.
- **Comp B:** Grocery-anchored center 2 miles away, grocer at ~$600/SF, 8 years of term. 6.75% cap.
- **Comp C:** Neighborhood center whose anchor went dark last year. 8.50% cap.
- **Comp D:** Single-tenant NNN pharmacy pad, 15-year lease. 5.75% cap.

**Q: Which comp should anchor your cap-rate view?**

- ✅ **Comp B. Same format, similar grocer productivity and similar remaining term, so the risk drivers line up.**
- ◻️ Comp A. *(The shadow anchor drives traffic but isn't owned, so the income stream and its risk are different.)*
- ◻️ Comp D. *(A single-tenant net lease is priced on credit and term, not center fundamentals. It sets a floor, not a match.)*
- ◻️ An average of all four. *(Averaging different risk profiles gives a number that describes none of them.)*

**Takeaway:** Retail comps are matched on anchor type, anchor health (sales/SF) and term, not just "it's a shopping center."

---

### 4. Per-key comps when the buyer inherits a PIP
`comp-selection · hotel · advanced · roles: acquisitions, mortgageUw`

**Scenario.** A select-service hotel is offered at $180,000/key. The brand requires
a property improvement plan (PIP) of ~$25,000/key within 24 months of sale. The
best comp, a similar-vintage hotel with the same flag, traded last quarter at
$195,000/key with its renovation already done.

- **Subject ask:** $180,000/key
- **Required PIP:** ~$25,000/key
- **Comp (post-renovation):** $195,000/key

**Q: Is the subject cheap relative to the comp?**

- ✅ **No. On an all-in basis it's ~$205,000/key vs. $195,000, so it's ~5% more expensive, before counting renovation disruption to RevPAR.**
- ◻️ Yes, it's ~8% cheaper per key. *(Compares the headline price and leaves out the PIP the buyer must fund.)*
- ◻️ They're equivalent because the PIP adds value. *(The PIP mostly keeps the flag and catches up the property. The comp's buyer already got that for $195k.)*
- ◻️ Per-key comps don't work for hotels. *(They're a standard first check. They just have to be on the same all-in basis.)*

**Takeaway:** Compare hotel comps on all-in basis (price + PIP), and remember a renovation year also depresses RevPAR.

---

### 5. Renewal at $8.00 vs. a new tenant at $9.00
`lease-econ · industrial · intermediate · roles: assetManagement, portfolioMgmt`

**Scenario.** A 5-year industrial renewal is on the table at $8.00/SF NNN with 3%
annual bumps, $1.00/SF TI and a 3% leasing commission. The broker thinks the
space would lease to a new tenant at $9.00/SF flat, but with ~6 months of
downtime, 3 months free rent, $3.00/SF TI and a 6% commission. Compare over the
same 5-year window.

- **Renewal:** $8.00 + 3% bumps · TI $1.00 · LC 3%
- **New tenant:** $9.00 flat · 6 mo downtime · 3 mo free · TI $3.00 · LC 6%

**Q: Which deal yields more net effective rent over the 5 years?**

- ✅ **The renewal, at ~$8.04/SF/yr net vs. ~$6.56 for the new tenant.** Renewal: ~$42.47 of rent − $1.00 TI − ~$1.27 LC ≈ $40.20 over 5 years. New tenant: 4.5 years × $9.00 = $40.50 − $2.25 free rent − $3.00 TI − ~$2.43 LC ≈ $32.82.
- ◻️ The new tenant. $9.00 is $1.00 higher than the renewal's starting rent. *(Face rent isn't economics. Downtime, free rent and TI cost more than the premium.)*
- ◻️ Roughly equal, because the bumps close the gap by Year 5. *(The renewal's Year 5 rent is ~$9.00, but the gap is in the costs, not the rent.)*
- ◻️ Can't tell without a discount rate. *(Discounting would widen the gap, since the new tenant's costs come first.)*

**Takeaway:** Always compare a renewal and a new lease on net effective rent over the same window. Downtime is the biggest cost most people leave out.

---

### 6. The anchor goes dark: what does co-tenancy do to inline rent?
`lease-econ · retail · advanced · roles: assetManagement, acquisitions · docType: lease`

**Excerpt (Inline Lease §14.3, Co-Tenancy):**
> If the Anchor Premises cease to be operated for retail purposes for more than
> 180 consecutive days, Tenant may, until such failure is cured, pay Alternate
> Rent equal to the lesser of (i) 50% of Minimum Rent or (ii) 5% of Gross Sales,
> in lieu of Minimum Rent. If the failure continues for 12 months, Tenant may
> terminate this Lease on 60 days' notice.

**Scenario.** The center's anchor just announced it is closing. 40% of inline
GLA has a clause like this one. Inline tenants average $30/SF in minimum rent on
$400/SF in sales.

**Q: How should you re-underwrite inline income?**

- ✅ **From month 7, cut affected inline rent to $15/SF (50% of $30 is less than 5% × $400 = $20), and model termination risk starting at month 12. The real exposure is a lease-up of up to 40% of inline GLA, not just a temporary rent cut.**
- ◻️ Leave rent alone until tenants actually invoke the clause. *(Tenants almost always invoke it. It's free money for them.)*
- ◻️ Cut rent to $20/SF (5% of sales). *(Misreads "lesser of." The tenant pays the lower amount, $15.)*
- ◻️ Only the anchor's own rent is at risk. *(Co-tenancy spreads the anchor's loss to every inline tenant that has the clause.)*

**Takeaway:** One dark anchor can trigger rent cuts and termination rights across the center. Read "lesser of" and the cure and termination timelines precisely.

---

### 7. Which assumption deserves the most IC scrutiny?
`sensitivity · industrial · advanced · roles: development, portfolioMgmt`

**Scenario.** A $50M industrial development: $35M hard costs, $3.5M of projected
stabilized NOI (7.0% yield on cost), exit at a 5.5% cap → ~$63.6M value and
~$13.6M profit. The sensitivity table:

- **Rent −5%:** NOI → $3.325M
- **Hard costs +10%:** +$3.5M cost
- **Exit cap +50 bps:** 6.0% cap
- **Lease-up +6 months:** ~$1.5M extra carry

**Q: Which single assumption moves profit the most?**

- ✅ **The exit cap. +50 bps cuts value to ~$58.3M, ~$5.3M of lost profit (~40%). Hard costs +10% cost $3.5M, rent −5% about $3.2M, lease-up about $1.5M.** Because you can't put a contingency on exit cap, defend it with spread: YoC − exit cap = 150 bps of cushion.
- ◻️ Hard costs. Construction risk is always the biggest. *(It's the biggest one you control, but $3.5M < $5.3M.)*
- ◻️ Rent. NOI drives everything. *(−5% rent ≈ −$3.2M. Real, but smaller than a modest cap move.)*
- ◻️ Lease-up. Time kills deals. *(It matters for IRR, but it's the smallest profit hit here.)*

**Takeaway:** At low cap rates, small exit-cap moves swamp cost and rent risk. Size the development spread so it survives +50–100 bps.

---

### 8. RevPAR is down 10%. How far does NOI fall?
`sensitivity · hotel · intermediate · roles: assetManagement, mortgageUw`

**Scenario.** A hotel does $20M of revenue and $6M of NOI. Of its $14M in
expenses, about half are fixed (labor minimums, insurance, taxes, franchise
base) and half scale with revenue. Next year's budget shows RevPAR down 10%.

- **Revenue:** $20.0M
- **Expenses:** $14.0M (~$7M fixed / ~$7M variable)
- **NOI:** $6.0M
- **RevPAR change:** −10%

**Q: About how much does NOI fall?**

- ✅ **About 22%, to ~$4.7M.** Revenue $18M − variable $6.3M − fixed $7.0M = $4.7M. Operating leverage is why hotel lenders underwrite to a lower debt yield trigger.
- ◻️ 10%. NOI moves with revenue. *(Only true if every cost were variable.)*
- ◻️ About 33%. The whole $2M drop hits NOI. *(Ignores the variable costs that fall with revenue.)*
- ◻️ About 5%. Management cuts costs to offset. *(Some mitigation is possible, but fixed costs are fixed in the short run.)*

**Takeaway:** High fixed costs make hotel NOI move at ~2x the rate of revenue. Stress DSCR and debt yield on NOI, not on revenue.

---

### 9. The due diligence period expired. Is your deposit still refundable?
`document-literacy · beginner · roles: acquisitions · docType: psa`

**Excerpt (PSA §5.2, Due Diligence Period):**
> Buyer may terminate this Agreement for any reason by delivering written notice
> to Seller prior to 5:00 p.m. Eastern on the last day of the Due Diligence
> Period, whereupon the Deposit shall be returned to Buyer. If Buyer fails to
> timely deliver such notice, Buyer shall be deemed to have waived its right to
> terminate under this Section 5.2, and the Deposit shall become non-refundable
> except as otherwise provided herein.

**Scenario.** Your team meant to terminate but sent the email at 6:15 p.m. on the
last day. Seller's counsel says the deposit is now hard.

**Q: Who's right?**

- ✅ **Seller. The notice was late, so silence counts as a waiver and the deposit went hard at 5:00 p.m. Buyer keeps only the remedies "otherwise provided," such as a seller default or a failed closing condition.**
- ◻️ Buyer. Same-day notice is substantially on time. *(PSAs enforce deadlines as written. "Prior to 5:00 p.m." means prior to 5:00 p.m.)*
- ◻️ Buyer. The deposit stays refundable until closing. *(That's the opposite of what the clause says. After DD it's at risk.)*
- ◻️ Neither. Seller has to send its own notice for the deposit to go hard. *(The clause works automatically. No seller action is needed.)*

**Takeaway:** Check which way the "deemed" language cuts. Here silence means proceed. In other PSAs silence means terminate. Calendar the exact time, not just the date.

---

### 10. Gross leasing was strong. Why is net absorption negative?
`absorption · office · beginner · roles: portfolioMgmt, acquisitions`

**Scenario.** A quarterly office market report shows 400,000 SF of new leases
signed in the submarket but net absorption of −150,000 SF. The broker's headline:
"Leasing activity remains robust."

- **Gross leasing:** 400,000 SF
- **Net absorption:** −150,000 SF

**Q: What does the gap tell you?**

- ✅ **More space was vacated than newly occupied, about 550k SF of move-outs and downsizings against 400k of move-ins. Much of the gross leasing is likely tenants relocating or renewing smaller, so occupied space is shrinking.**
- ◻️ The report has an error. Positive leasing can't produce negative absorption. *(It can. Gross leasing counts deals. Net absorption counts the change in occupied SF.)*
- ◻️ Demand is healthy. 400k SF of leasing is what matters. *(Gross leasing includes renewals and moves inside the market, which add no new demand.)*
- ◻️ Net absorption is negative because new buildings delivered. *(Deliveries raise vacancy but don't directly lower net absorption, which measures occupied space.)*

**Takeaway:** Net absorption, the change in occupied SF, is the demand signal. Gross leasing measures activity, not growth.
