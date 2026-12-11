# Question bank candidates — 2026-12-11

Daily run: find the thinnest parts of the shipped question bank and draft 10 new
phrasings aimed at them. These are **candidates**. None of them are in `src/quiz/` yet.

## How coverage was measured

The `learncre` Supabase project is **paused (INACTIVE)**, so this run could not
read `question_submissions` by status. Instead, "approved" here means "shipped in
the repo bank":

- 72 situational cases (`src/quiz/situational/`)
- 66 calc templates (`src/quiz/templates/`)
- 98 vocab terms (`src/quiz/vocab/`)

### Situational cases by category (72 total)

| Category | Count |
|---|---|
| deal-process | 21 |
| document-literacy | 13 |
| investment-thesis | 9 |
| pricing / risk / diagnostic | 7 each |
| lease-econ | **2** |
| comp-selection | **2** |
| sensitivity | **2** |
| absorption | **1** |

### Other gaps

- **Asset class (situational):** multifamily 11, office 9, mixed 8, industrial **3**, retail **2**, hotel **1** (38 cases are untagged).
- **Difficulty (situational):** advanced 34, intermediate 33, beginner **4**.
- **Role tags:** development is the smallest group in both banks (9 situational, 10 templates; acquisitions has 40 and 58).
- **Vocab:** tax/regulatory has 10 terms, against 15–19 in each other deck.

Each candidate below targets at least two of these gaps.

---

## Candidates

### 1. Spec warehouse delivering into 9% vacancy — how long until the market tightens?
*absorption · beginner · industrial · acquisitions, development*

The submarket has 12.0M SF of inventory and is 91% leased. A 600k SF spec building delivers next quarter. Trailing net absorption is 1.2M SF per year.
**Q:** About how long until the submarket is back to 95% leased?
**Answer direction:** About 10–11 months. The new base is 12.6M SF, so the target is 11.97M SF. Currently leased is 10.92M SF, which leaves 1.05M SF to absorb at 1.2M SF/yr. Distractor: using the old 12.0M SF base gives about 5 months.

### 2. Your lease-up assumes 25 leases a month — is that your share or the market's?
*absorption · intermediate · multifamily · development*

You have a 300-unit lease-up. The submarket absorbs about 100 units a month, and four comparable lease-ups are competing for those renters, including yours. A fifth project delivers in month 6.
**Q:** What absorption pace is defensible in the pro forma?
**Answer direction:** Use a fair-share capture of about 25 a month, falling to about 20 once the fifth project opens. That stretches the time to 95% from roughly 11.4 months to about 13–14 months. Distractor: taking the whole market pace, or the pace of the best comp.

### 3. Which assumption moves the IRR most — and which do you diligence first?
*sensitivity · intermediate · office · acquisitions*

The tornado chart for a 5-year hold shows these swings in IRR: exit cap ±50 bps → ±210 bps; rent growth ±1% → ±120 bps; downtime ±3 months → ±60 bps; TI ±$10/SF → ±40 bps.
**Q:** Where do you spend diligence time first?
**Answer direction:** Start with the exit cap. Its swing is the largest across a plausible range. The second-best answer is that the ranking can flip on assets with heavy lease rollover. Distractor: rent growth "because it compounds".

### 4. Rates are up 150 bps at refi — does the loan still size?
*sensitivity · advanced · multifamily · mortgageUw*

The existing loan is $40M. NOI is $3.2M. The refi is sized at 1.25x DSCR on 30-year amortization.
**Q:** How much does the sponsor have to pay down if the refi rate is 7.5% instead of 6.0%?
**Answer direction:** About $9.5M. Debt service is capped at $3.2M ÷ 1.25 = $2.56M. At 6.0% the loan constant is about 7.19%, which sizes a $35.6M loan (a $4.4M gap). At 7.5% the constant is about 8.39%, which sizes $30.5M (a $9.5M gap).

### 5. Grocery-anchored or power center — which sale comps count?
*comp-selection · beginner · retail · acquisitions*

The subject is a 90k SF grocery-anchored neighborhood center. The broker's comp set includes a power center, a single-tenant NNN pharmacy, two grocery-anchored centers in adjacent submarkets, and a strip center next to a big-box anchor it doesn't own.
**Q:** Which comps belong in the set?
**Answer direction:** The two grocery-anchored centers, adjusted for location. Each of the others has a different risk profile: the power center has big-box exposure, the pharmacy is single-tenant credit, and the strip center doesn't control its anchor.

### 6. Which hotels belong in the STR comp set?
*comp-selection · intermediate · hotel · acquisitions, assetManagement*

The subject is a 140-key select-service airport hotel. The candidates are a downtown luxury full-service hotel, an extended-stay across the road, two select-service airport hotels of the same chain scale, and an economy motel.
**Q:** Which make a defensible competitive set for the RevPAR index?
**Answer direction:** The two select-service hotels of the same chain scale, because they share the airport demand. The extended-stay is a secondary comp at most. Including the luxury or economy property skews the index.

### 7. $8.00 with 3% bumps, or $7.50 with 4% bumps — which lease is worth more?
*lease-econ · intermediate · industrial · assetManagement*

Both offers are 7-year terms.
- Offer A: $8.00/SF, 3% annual bumps, 3 months free.
- Offer B: $7.50/SF, 4% annual bumps, 1 month free.

**Q:** Which offer has the higher net effective rent?
**Answer direction:** Offer A, which surprises most learners. Average rent is about $8.47 vs $8.37/SF, and NER discounted at 7% is about $8.33 vs $8.26. Offer A's year-7 rent is also higher ($9.55 vs $9.49). The higher bump doesn't make up for a lower start over 7 years. Distractor: assuming "higher escalator wins long term".

### 8. Co-tenancy triggered — what is the inline tenant paying now?
*lease-econ · advanced · retail · assetManagement*

The anchor goes dark. The inline tenant's co-tenancy clause lets them pay the lesser of 50% of base rent or 5% of gross sales, starting immediately, and to terminate if the anchor isn't replaced within 12 months. Base rent is $40/SF and sales are $350/SF.
**Q:** What is the rent now, and what is the bigger risk?
**Answer direction:** Rent drops to $17.50/SF, because 5% of sales is less than half of base rent ($20). The bigger risk is the termination right and the knock-on effect it could have on other tenants.

### 9. Build or buy — what does replacement cost tell you about this hotel?
*pricing · beginner · hotel · development, acquisitions*

Replacement cost in the market is about $250k/key. Comparable select-service hotels trade at about $180k/key.
**Q:** What does the gap mean for a developer and for a buyer?
**Answer direction:** New supply doesn't pencil, which protects existing hotels from competition. That favors buying, and it argues against ground-up development until RevPAR rises. Distractor: "buy because it's cheap", without the supply-protection logic.

### 10. Entitlements are 9 months out — what goes in the land contract?
*risk · intermediate · industrial · development*

A developer is tying up a 40-acre site that needs rezoning. The seller wants a hard deposit up front.
**Q:** Which structure best protects the developer?
**Answer direction:** An option or long-dated PSA with an entitlement contingency, staged deposits that apply to the price and only go hard at milestones, and paid extensions. Distractor: closing now with a non-recourse land loan.

---

## Suggested next steps

- Turn #1, #4 and #7 into `SituationalCase` files. They are numeric and already worked out above. #4 could also become a `refiStressTest` template variant.
- Un-pause the `learncre` Supabase project if submission-status counts should drive future runs.
- Seed the tax/regulatory vocab deck next. Possible terms: 1031 boot, depreciation recapture, opportunity zone, and others.
