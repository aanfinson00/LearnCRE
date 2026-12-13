# Question candidates — 2026-12-13

Daily question-generator run. These are **proposed** phrasings for review. Nothing here has been added to the app.

## Where the approved bank is thin

Counts come from shipped content in `src/quiz/situational/` (71 cases). The `learncre` Supabase project is paused, so user submissions with `status = 'approved'` could not be counted this run.

| Dimension | Thin areas (count) | Compared with |
|---|---|---|
| Situational category | absorption (1), comp-selection (2), lease-econ (2), sensitivity (2) | deal-process (21), document-literacy (13) |
| Asset class | hotel (1), retail (2), industrial (3) | multifamily (11), office (9) |
| Difficulty | beginner (4) | intermediate (33), advanced (34) |
| Role | development (9) | acquisitions (40) |

The 10 questions below target these gaps. Category mix: absorption ×3, sensitivity ×3, lease-econ ×2, comp-selection ×2. Asset-class mix: hotel ×2, retail ×2, industrial ×2, multifamily ×2, office ×2. Three are beginner level. All math has been checked.

---

### 1. Can the spec building lease up in a year?
*absorption · industrial · intermediate · development*

You're developing a 500,000 SF spec bulk warehouse. It delivers into a 20M SF submarket that is 94% occupied. Another 1.5M SF of competing spec product delivers in the same 12 months. Trailing net absorption is 2.0M SF/year. Your pro forma assumes full lease-up in 12 months.

- **Your building:** 500,000 SF
- **Competing new supply:** 1,500,000 SF
- **Trailing net absorption:** 2,000,000 SF/yr
- **Pro forma lease-up:** 12 months

**Q: How aggressive is the 12-month lease-up?**

- ✅ **A.** You need 25% of all submarket net absorption, which equals your share of new supply. That's plausible only if absorption holds. At 1.5M SF/yr you'd need 33%, so underwrite 15–18 months as the base case.
- ◻️ **B.** Conservative. Absorption (2.0M SF) is four times your building's size.
- ◻️ **C.** Impossible. Your building is 2.5% of inventory, so you should capture only 2.5% of absorption.
- ◻️ **D.** Irrelevant. Spec industrial always leases in under a year in a 94% occupied market.

**Takeaway:** Compare your square footage with absorption *net of competing deliveries*, then stress the absorption pace. New Class A product does capture more than its share of inventory, but it competes head-to-head with other new deliveries.

---

### 2. Flat absorption, rising sublease space
*absorption · office · advanced · assetManagement*

Your quarterly market report shows zero net absorption for the CBD office submarket, and the broker calls it "stabilizing." In the same quarter, sublease availability rose from 600,000 SF to 1,000,000 SF. Direct vacancy held at 18%.

**Q: What's the right read?**

- ✅ **A.** It's weakening. 400,000 SF of new sublease space is shadow vacancy. Tenants are paying for space they don't use, and that space will either be listed at a discount against your vacancies or come back to landlords at expiry.
- ◻️ **B.** It's stabilizing. Direct vacancy didn't move, and sublease space is the tenant's problem, not the landlord's.
- ◻️ **C.** It's improving. Sublease listings mean tenants are active and space is moving.
- ◻️ **D.** There's no signal. Sublease space is excluded from absorption for a reason.

**Takeaway:** Headline net absorption only counts direct leasing. Always read total availability (direct plus sublease) next to it.

---

### 3. Your first lease-up schedule
*absorption · multifamily · beginner · development*

A new 240-unit apartment building opens with 20 units pre-leased. Lease-up is expected to run at 18 net units per month. Stabilization is defined as 93% occupancy.

**Q: About how many months after opening until stabilization?**

- ✅ **A.** About 12 months. You need 224 units (93% × 240 = 223.2, so round up). That leaves 204 to lease after the 20 pre-leased, and 204 ÷ 18 ≈ 11.3 months.
- ◻️ **B.** About 13 months. 240 ÷ 18 = 13.3. *(Ignores both pre-leasing and the 93% target.)*
- ◻️ **C.** About 11 months. 204 ÷ 18 = 11.3, so round down. *(Partial months still need to be underwritten.)*
- ◻️ **D.** About 12.4 months. 224 ÷ 18. *(Forgets the 20 pre-leased units.)*

**Takeaway:** Units to lease = (target occupancy × total units) − pre-leased. Divide by the monthly pace, and round up.

---

### 4. Where do you spend diligence hours?
*sensitivity · multifamily · intermediate · acquisitions*

Your tornado chart on a 5-year value-add deal (base levered IRR of 16%) shows these swings:

- **Exit cap ±25 bps:** ±180 bps IRR
- **Rent growth ±1%/yr:** ±150 bps IRR
- **Opex ±5%:** ±60 bps IRR
- **Refi rate ±50 bps:** ±40 bps IRR

You have one week left before IC.

**Q: How should you spend it?**

- ✅ **A.** Spend most of it on rent growth (submarket rent comps, renovation premiums, the absorption of competing renovated product). It's nearly as powerful as exit cap and much more knowable. Then show IC a stressed exit cap case instead of trying to "diligence" the exit cap.
- ◻️ **B.** All on the exit cap, since it has the largest swing.
- ◻️ **C.** On opex, because it's the line you control after closing.
- ◻️ **D.** Split it evenly. Every assumption deserves the same scrutiny.

**Takeaway:** Sensitivity tells you what matters. Diligence time belongs to inputs that matter *and* can be researched. For inputs that can't be researched, stress them and present the downside.

---

### 5. How bad can the DSCR get with the rate cap in place?
*sensitivity · office · advanced · mortgageUw*

A $40M floating-rate, interest-only loan is priced at SOFR + 300 bps. SOFR is 4.0%, and NOI is $3.5M. The borrower bought a rate cap struck at 5.0% SOFR. It expires in 24 months, and the loan has 36 months to maturity.

**Q: What's the worst-case DSCR during the cap term, and what's the real exposure?**

- ✅ **A.** 1.09x. The all-in rate is capped at 8.0%, so debt service is $3.2M and DSCR is $3.5M ÷ $3.2M. The bigger risk is month 25: the borrower must buy a replacement cap at whatever rates are then, and without one, debt service is uncapped for the final year.
- ◻️ **B.** 1.25x. Today's rate is 7.0%, debt service is $2.8M, and the cap protects that level.
- ◻️ **C.** 0.88x. If SOFR hits 7%, the all-in rate is 10% and debt service is $4.0M.
- ◻️ **D.** Unknowable without a SOFR forecast.

**Takeaway:** A rate cap protects you up to its strike, not at today's rate. Size debt service at strike plus spread, and calendar the cap's expiry against the loan's maturity.

---

### 6. Why does a 10% revenue drop cut hotel profit by 20%?
*sensitivity · hotel · beginner · assetManagement*

A 100-key select-service hotel does $10M of total revenue at a 35% GOP margin, so GOP is $3.5M. About 60% of operating expenses are fixed (staffing minimums, utilities, franchise base fees). Next year, RevPAR is forecast to fall 10%.

**Q: Roughly how much does GOP fall?**

- ✅ **A.** About 21%. Expenses are $6.5M, with $3.9M fixed and $2.6M variable. Revenue falls to $9.0M and variable costs fall 10% to $2.34M, so total expenses are $6.24M and GOP is $2.76M. That's a 21% drop.
- ◻️ **B.** About 10%. Profit moves with revenue.
- ◻️ **C.** About 35%. The full margin is lost on the missing revenue.
- ◻️ **D.** About 29%. The entire $1M revenue loss falls through to GOP. *(Ignores the variable-cost savings.)*

**Takeaway:** Hotels carry high operating leverage. When most costs are fixed, a small top-line move becomes a large GOP move in both directions.

---

### 7. Which retail lease is worth more?
*lease-econ · retail · beginner · assetManagement*

Two tenants want the same 2,000 SF inline space on a 5-year lease:

- **Offer A:** $30/SF, 6 months free rent, $20/SF TI
- **Offer B:** $28/SF, no free rent, $10/SF TI

**Q: Which offer has the higher net effective rent (undiscounted)?**

- ✅ **A.** Offer B, at $26.00/SF versus $23.00/SF. Offer A: $150 of gross rent, less $15 free rent, less $20 TI, is $115 over 5 years, or $23.00. Offer B: $140 less $10 TI is $130, or $26.00.
- ◻️ **B.** Offer A. $30 face rent beats $28.
- ◻️ **C.** They're equal. The higher rent offsets the concessions.
- ◻️ **D.** Offer A, at $27.00/SF. *(Subtracts the free rent but forgets the TI.)*

**Takeaway:** Face rent is marketing. Net effective rent (rent less free rent and TI, spread over the term) is the actual economics.

---

### 8. Flat rent or 3% bumps if you sell in year 5?
*lease-econ · industrial · intermediate · acquisitions*

A distribution tenant will sign a 10-year NNN lease on one of two structures:

- **Option 1:** $8.00/SF with 3% annual bumps
- **Option 2:** $8.80/SF flat for 10 years

You plan to sell at the end of year 5 at a 6.0% cap on forward (year-6) NOI.

**Q: Which structure creates more value for you?**

- ✅ **A.** The 3% bumps. You collect about $1.53/SF less over years 1–5 ($42.47 versus $44.00), but year-6 rent is $9.27 versus $8.80. That's $0.47/SF more NOI, worth about $7.90/SF at a 6% cap, roughly five times what you gave up.
- ◻️ **B.** Flat. It pays more cash during your hold, and cash in hand beats a buyer's valuation.
- ◻️ **C.** They're equivalent. Average rent is similar over the 10-year term.
- ◻️ **D.** Flat. Buyers discount bumped leases because the growth is "already priced."

**Takeaway:** When you exit on a cap rate, the rent at sale matters more than the rent during the hold. Compare the cash you give up during the hold with the change in value at exit.

---

### 9. Which hotel trades belong in the comp set?
*comp-selection · hotel · intermediate · acquisitions*

You're valuing a 150-key select-service hotel. The broker's comp set has five trades:

1. A 300-key full-service hotel with 40% F&B revenue, $310K/key
2. A 4-hotel select-service portfolio, $165K/key
3. A select-service foreclosure sale, $95K/key
4. A 130-key select-service hotel in an adjacent submarket, $180K/key
5. A 160-key select-service hotel in your submarket, $172K/key

**Q: Which comps should drive your per-key value?**

- ✅ **A.** #4 and #5. They're single-asset, arm's-length trades of the same service level. Use #2 as a reference only, since portfolio pricing includes bulk discounts or premiums. Exclude #1 (different revenue model) and #3 (not arm's length).
- ◻️ **B.** All five averaged. A wider sample reduces error.
- ◻️ **C.** #1 and #5. Location and size matter more than service level.
- ◻️ **D.** #2 and #3. Recent portfolio and distressed trades show where the market really is.

**Takeaway:** For hotels, service level is the first filter, because F&B and staffing change the whole P&L. Then exclude anything that isn't a single-asset, arm's-length trade. Cross-check per-key values against RevPAR.

---

### 10. Same cap rate as the comps, weaker grocer
*comp-selection · retail · advanced · acquisitions*

A grocery-anchored center is offered at a 6.0% cap. The broker supports it with three recent trades at 5.75–6.25%. In each comp, the grocer does $600–700/SF in sales with 10+ years of remaining term. In the subject, the grocer does $380/SF with 4 years remaining, and several inline leases have co-tenancy clauses tied to the grocer.

**Q: How should you treat the comps?**

- ✅ **A.** They overstate the subject's value. Anchor sales and term drive the whole center: a $380/SF grocer is a renewal risk, and co-tenancy clauses mean a grocer exit would also cut inline rent. Price wider than the comps, or find comps with weak or short-term anchors.
- ◻️ **B.** They're valid. Same format, same submarket, recent trades.
- ◻️ **C.** They're valid with a small adjustment, since only the grocer is affected and inline tenants are independent.
- ◻️ **D.** The subject deserves a *tighter* cap. Low grocer sales mean rent upside when the grocer is replaced.

**Takeaway:** In anchored retail, the anchor's health and term are the asset. Match comps on anchor sales, remaining term and co-tenancy exposure, not just on format and location.
