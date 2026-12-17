# Question bank — candidate phrasings

New question phrasings aimed at the thinnest parts of the bank. Each candidate
follows the `SituationalCase` shape (`src/types/situational.ts`) so it can be
turned into a file in `src/quiz/situational/` once approved. Check the math
before integrating.

---

## 2026-12-17 batch

### Why these areas

The learncre Supabase project is paused, so submission statuses
(`question_submissions.status`) couldn't be read. Coverage was measured on the
71 integrated situational cases in `src/quiz/situational/` instead:

| Dimension | Thinnest | For comparison |
|---|---|---|
| Category | absorption **1**, comp-selection **2**, lease-econ **2**, sensitivity **2** | deal-process 21, document-literacy 13 |
| Asset class | hotel **1**, retail **2**, industrial **3** | multifamily 11, office 9 |
| Difficulty | beginner **4** | intermediate 33, advanced 34 |
| Role | development **9** | acquisitions 40, assetManagement 31 |

Each candidate below covers at least two of these gaps.

---

### 1. Spec industrial is landing. What happens to vacancy?
*absorption · intermediate · industrial · acquisitions, development*

An industrial submarket has 20.0M SF of inventory and is 94% leased. A 1.5M SF
spec project delivers in month 6, with no pre-leasing. Trailing net absorption
has been steady at 600K SF per year. You're underwriting a 300K SF bulk
building that will need to re-lease in about 12 months.

- **Inventory:** 20.0M SF · **Leased:** 94% (18.8M SF)
- **Spec delivery:** +1.5M SF in month 6
- **Net absorption:** 600K SF/yr

**Q: What is submarket vacancy likely to be 12 months from now?**

- ✅ **About 9.8%.** Leased SF = 18.8M + 0.6M = 19.4M on a 21.5M base → 90.2% leased.
- ◻️ About 3%. *(This forgets the delivery: (20.0 − 19.4) / 20.0.)*
- ◻️ About 6%, unchanged. *(Assumes the spec project absorbs its own space.)*
- ◻️ About 7%. *(Counts the delivery but not a full year of absorption.)*

**Takeaway:** Vacancy is a ratio, so supply moves the denominator. Underwrite
your re-leasing against the submarket you'll face at roll, not today's.

---

### 2. How long to lease up a new building?
*absorption · beginner · multifamily · development, acquisitions*

Your 300-unit new build is leasing 25 units a month (gross). Early tenants are
already moving out at about 5 units a month. The construction loan requires 93%
occupancy before the permanent loan takes it out.

- **Units:** 300 · **Target:** 93% (279 units)
- **Gross leasing:** 25/mo · **Move-outs:** 5/mo

**Q: Roughly how many months until you reach 93%?**

- ✅ **About 14 months.** Net pace is 25 − 5 = 20/mo; 279 ÷ 20 ≈ 14.
- ◻️ About 11 months. *(Uses gross leasing: 279 ÷ 25.)*
- ◻️ About 15 months. *(Divides all 300 units by the net pace.)*
- ◻️ About 12 months. *(Uses gross pace on all 300 units.)*

**Takeaway:** Lease-up runs on *net* absorption. Gross leasing velocity is the
broker's number; net is the lender's.

---

### 3. Direct vacancy or total availability?
*absorption · intermediate · office · assetManagement, acquisitions*

Your office submarket reports 12% direct vacancy. Another 4% of inventory is
being offered for sublease by tenants who downsized, usually furnished and at a
20–30% discount to direct asking rents. You're setting the lease-up assumption
for a 40,000 SF vacancy in your building.

**Q: Which figure should drive your lease-up and rent assumptions?**

- ✅ **Total availability (~16%).** Sublease space competes directly for the same tenants, often cheaper and ready to move in.
- ◻️ Direct vacancy (12%). Sublease space is temporary and isn't counted in official stats.
- ◻️ Halfway between, ~14%. Only about half of sublease space ever gets leased.
- ◻️ Neither. Use the building's own historical occupancy.

**Takeaway:** Tenants shop all available space. A big sublease overhang slows
lease-up and limits direct rents even when headline vacancy looks fine.

---

### 4. Which comp actually matches a grocery-anchored center?
*comp-selection · intermediate · retail · acquisitions*

You're pricing a grocery-anchored neighborhood center. The grocer has 12 years
of term left and reports strong sales. The broker sent four comps:

- **A.** A shadow-anchored center next to a grocer it doesn't own, traded last quarter
- **B.** A grocery-anchored center in a nearby submarket, anchor with 10 years left, traded 4 months ago
- **C.** A power center in your submarket, traded in 2021
- **D.** A grocery-anchored center, anchor with 2 years left, traded last quarter

**Q: Which comp is most useful for pricing your subject?**

- ✅ **B.** Same format, similar anchor term, recent trade. A nearby submarket matters less than these.
- ◻️ A. It's in the same market and recent. *(But without an owned anchor, it has a different risk and income profile.)*
- ◻️ C. Same submarket is what matters most. *(But it's a different format and the trade is from a different rate environment.)*
- ◻️ D. Same format and very recent. *(But the anchor is about to roll, so this trade prices in re-tenanting risk.)*

**Takeaway:** Rank comps by format, then lease profile, then timing, then
location. Being in the same submarket doesn't make up for a different product.

---

### 5. Can you price a select-service hotel off a full-service comp?
*comp-selection · advanced · hotel · acquisitions*

You're bidding on a 150-key select-service hotel. A full-service hotel two
blocks away just traded at $350K/key. It has 40,000 SF of meeting space and a
full-service restaurant. Select-service trades in the metro have been at
$170–190K/key.

**Q: Why shouldn't the $350K/key trade anchor your bid?**

- ✅ **It has a different revenue mix and margin profile.** Meeting space and food & beverage revenue, the bigger staff, and higher capex mean $/key doesn't carry across. Price both on NOI after FF&E reserve.
- ◻️ It's a fair anchor. Proximity matters most in hotels, so you should bid above $250K/key.
- ◻️ The full-service buyer probably overpaid. Ignore it as an outlier.
- ◻️ $/key never works for hotels. Use $/SF instead.

**Takeaway:** $/key only compares hotels of the same service level. Across
segments, compare RevPAR, margins and NOI after FF&E reserve.

---

### 6. Higher face rent or better net effective rent?
*lease-econ · beginner · industrial · assetManagement, acquisitions*

You have two offers for a 5-year industrial lease. Both are flat NNN rent.

- **Offer A:** $9.00/SF, no free rent, $2.00/SF TI
- **Offer B:** $10.00/SF, 6 months free, $5.00/SF TI

**Q: Which offer has the higher net effective rent (undiscounted)?**

- ✅ **Offer A, $8.60 vs $8.00/SF/yr.** A: (9.00 × 5 − 2) ÷ 5. B: (10.00 × 4.5 − 5) ÷ 5.
- ◻️ Offer B. Face rent is $1.00/SF higher.
- ◻️ They're about equal. The free rent and TI roughly cancel out the higher face rent.
- ◻️ Offer B. Free rent doesn't count because it's front-loaded.

**Takeaway:** Compare leases on net effective rent. Face rent can still matter
for appraisals and lender sizing, so be clear about which number you're optimizing.

---

### 7. The anchor went dark. What does co-tenancy cost you?
*lease-econ · intermediate · retail · assetManagement*

The anchor of your community center just closed and is still paying rent. Inline
tenants paying 60% of the center's $1.2M of inline base rent have co-tenancy
clauses. If the anchor box stays dark, they can pay 50% of base rent. If it's
still dark after 12 months, they can terminate.

**Q: What's your immediate annual rent exposure, and what's the bigger risk?**

- ✅ **About $360K/yr now (1.2M × 60% × 50%), plus the risk of losing $720K of inline rent if the box isn't backfilled in 12 months.**
- ◻️ $0. The anchor is still paying rent, so co-tenancy isn't triggered. *(Most clauses trigger on operating, not paying.)*
- ◻️ $600K/yr. Half of all inline rent. *(Only the tenants with the clause get the reduction.)*
- ◻️ $720K/yr right away. *(This treats terminations as immediate.)*

**Takeaway:** Read co-tenancy clauses for the trigger (operating vs. paying),
the remedy and the cure period. The cure period tells you how long you have to backfill.

---

### 8. Which assumption should you diligence hardest?
*sensitivity · intermediate · multifamily · acquisitions*

Your model shows a 15% levered IRR. IC asks which assumption deserves the most
diligence. Here's how IRR moves per unit change, and a realistic range for each input:

| Input | IRR change per unit | Realistic range |
|---|---|---|
| Exit cap | 70 bps per 10 bps | ±50 bps |
| Rent growth | 120 bps per 1% | ±1% |
| Stabilized vacancy | 30 bps per 1% | ±2% |
| Capex budget | 30 bps per 10% | ±15% |

**Q: Which input carries the most IRR risk?**

- ✅ **Exit cap.** ±50 bps × 7 bps of IRR per bp = about ±350 bps of IRR. The next biggest is rent growth at ±120 bps.
- ◻️ Rent growth. It has the biggest per-unit sensitivity in the table.
- ◻️ Vacancy. It's the input operators control least.
- ◻️ Capex. Cost overruns are the most common reason deals miss.

**Takeaway:** Risk = sensitivity × how wrong the input could plausibly be.
Ranking by per-unit sensitivity alone points diligence at the wrong input.

---

### 9. How much cost overrun can this development absorb?
*sensitivity · intermediate · industrial · development*

A build-to-suit industrial project costs $30.0M all-in and will generate $2.0M
stabilized NOI (6.67% untrended yield-on-cost). Market exit caps are 5.50%. Your
equity partner requires at least a 100 bps development spread (YOC − exit cap).

**Q: How large a cost overrun can the project take before the spread drops below 100 bps?**

- ✅ **About 2.5%, roughly $0.77M.** Minimum YOC is 6.50%, so maximum cost is $2.0M ÷ 6.50% = $30.77M.
- ◻️ About 21%. *(This is the overrun at which YOC equals the exit cap, $36.4M, which leaves zero spread.)*
- ◻️ About 10%. It's a typical hard-cost contingency, so it's covered.
- ◻️ None. The spread is already below 100 bps. *(6.67% − 5.50% = 117 bps.)*

**Takeaway:** A thin development spread means a small overrun cushion. Check
that spread against contingency before you sign the GMP.

---

### 10. Which hotel is actually winning?
*diagnostic · beginner · hotel · assetManagement*

You manage Hotel A. Your main competitor is Hotel B across the street.

- **Hotel A:** ADR $200, occupancy 70%
- **Hotel B:** ADR $180, occupancy 80%

**Q: Which hotel is generating more rooms revenue per available room?**

- ✅ **Hotel B, by a little.** RevPAR is $144 vs. $140 (ADR × occupancy), so Hotel A's RevPAR index against B is about 97.
- ◻️ Hotel A. Its ADR is $20 higher.
- ◻️ Hotel B. It's 10 points fuller.
- ◻️ They're the same. Higher ADR offsets lower occupancy one for one.

**Takeaway:** Neither ADR nor occupancy alone tells you who's winning. RevPAR
combines them. Check whether a high ADR is costing you more occupancy than it earns.
