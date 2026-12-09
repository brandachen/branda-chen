---
Type: marginal-analysis
Engagement: perfect-competition
Date: 2026-12-09
Status: built         draft | built | audited
Built with: :"Claude"

# Spec: marginal-analysis model (perfect competition farm)

A model of the farm's planting decision. It picks how many beds of tomatoes, carrots, and mesclun to plant so season profit is as high as possible.

## Inputs - the named contract

Yellow cells on the `Inputs` sheet. All source values come from the case "givens".

| Name | Value | Unit | Source |
|---|---|---|---|
| Beds_Total | 64 | beds | case |
| Weeks | 36 | weeks | case |
| Fixed_Cost | 20,000 | $/season | case |
| Owner_Pay | 50,000 | $/season | case |
| Owner_Wk_Hrs | 40 | hrs/week | case |
| Owner_Field_Share | 0.5 | share | case (half of owner hours are field hours) |
| Temp_Pay | 25,000 | $/worker/season | case |
| Temp_Max | 4 | workers | case |
| Base_HrsWk | 2.5 | field hrs/week/bed | case (tomatoes) |
| Car_Divisor | 3 | divisor | case (carrots = Base_HrsWk / 3) |
| Mes_Divisor | 2 | divisor | case (mesclun = Base_HrsWk / 2) |
| Tom_Cap, Car_Cap, Mes_Cap | 20, 20, 30 | beds | case |
| Tom_Rev, Car_Rev, Mes_Rev | 8,800, 2,094, 2,700 | $/bed | case |
| Tom_Fert, Car_Fert, Mes_Fert | 880, 440, 880 | $/bed | case |
| Tom_Dim, Car_Dim, Mes_Dim | 0.10, 0.025, 0.0125 | rate | case |

**Derived inputs (formulas, not typed values):**
- Owner_Hours = Owner_Wk_Hrs * Weeks (1,440)
- Owner_Field_Hours = Owner_Hours * Owner_Field_Share (720)
- Owner_Rate = Owner_Pay / Owner_Hours (about $34.72/hr)
- Temp_Hours_Each = Owner_Hours (1,440)
- Temp_Rate = Temp_Pay / Temp_Hours_Each (about $17.36/hr)
- Car_HrsWk = Base_HrsWk / Car_Divisor; Mes_HrsWk = Base_HrsWk / Mes_Divisor; Tom_HrsWk = Base_HrsWk

##  Structure

- **Inputs:** the named contract above, plus the crop table.
- **MC_Schedule:** for each crop, hours, labor cost, and marginal cost for q = 1 up to 30 beds, one crop alone.
- **Optimization:** the three bed counts (changing cells), labor, the P&L, and the constraint cells.
- **Checks:** acceptance rules, each with a target, a tolerance, and PASS or FAIL.

## Calculation logic (named ranges only)

- **Labor function (not linear):** Hours_k(q) = q * k_HrsWk * Weeks * (1 + k_Dim)^q. The exponent makes labor per bed rise as the number of beds of that crop rises.
- **Labor allocation convention:** owner field hours are used first, then temp hours. Permanent labor always comes before temporary.
  - Owner_Hours_Used = MIN(Total_Hours, Owner_Field_Hours)
  - Temp_Hours_Used = MAX(0, Total_Hours - Owner_Field_Hours)
  - Temp_Workers = Temp_Hours_Used / Temp_Hours_Each
  - Labor_Cost = Owner_Hours_Used * Owner_Rate + Temp_Hours_Used * Temp_Rate
- **P&L allocation convention:** labor is charged to each crop at the blended rate. The owner/temp split is a farm-level fact, not a per-crop fact.
  - Blended_Rate = Labor_Cost / Total_Hours
  - Crop labor = k_Hours * Blended_Rate
  - Farm_Profit = sum of (k_Beds * k_Rev) - sum of (k_Beds * k_Fert) - Labor_Cost - Fixed_Cost
- **Marginal cost of one crop alone (MC_Schedule):** MC_k(q) = k_Fert + [LaborCost_k(q) - LaborCost_k(q-1)], where LaborCost_k(q) prices Hours_k(q) owner-first, then temp. The mechanism: each extra bed adds fertilizer plus extra hours, and the extra hours get costlier as beds rise. The price of an hour also changes once the owner's hours run out and temps take over at a lower rate. Two forces push in opposite directions, so the shape is not described as a simple rise.
- **Standalone crossing:** the first q where MC_k(q) > k_Rev, minus one bed.

## Validation rules (acceptance criteria)

Each rule is tested as ABS(model - target) <= tolerance on the `Checks` sheet.

| Rule | Target | Tolerance |
|---|---|---|
| q = 1 tomato hours by hand: 1 * 2.5 * 36 * 1.10 | 99 hrs | 0.01 |
| Optimal tomato / carrot / mesclun beds | 10 / 20 / 30 | 0 |
| Season profit | $42,762 | $5 |
| Standalone crossings: tomatoes / carrots / mesclun | about 10 / 10 / 6 beds | 1 |
| Tomato MC dip location | about bed 6 | 1 |
| Violated constraints | 0 | 0 |
| Error cells | 0 | 0 |
| Calculated cells that are not formulas | 0 | 0 |

## Outputs

Tom_Beds, Car_Beds, Mes_Beds; Total_Hours; Temp_Workers; Blended_Rate; Labor_Cost; revenue, fertilizer, labor, and profit per crop; Farm_Profit; the three standalone crossings; the tomato MC dip location.

## Solver setup (for the desktop Excel step)

Objective: maximize Farm_Profit. Changing cells: Tom_Beds, Car_Beds, Mes_Beds. Method: GRG Nonlinear. Constraints: the five rows on `Optimization` (rows 27 to 31), plus the three bed counts as integers and at least 0.

## Audit findings

| Check | What it would have caught | What I found | What I did |
|---|---|---|---|
| q = 1 by hand (99 hrs) | A dropped exponent | Model gave 99. Passed. | Nothing needed. |
| Check figures (mix, profit, crossings, dip) | Errors in aggregate | Mix 10/20/30, profit $42,761.66, crossings 10/10/6, dip at bed 6. All passed. | Nothing needed. |
| Formulas, not values | Values that are right now but break later | Zero calculated cells are typed values. Zero error cells. | Nothing needed. |
| Break one check on purpose | A check that can never fail | I set Tom_Dim to 0.05. The q = 1 check, the profit check, and the tomato crossing check all failed. | Set Tom_Dim back to 0.10. All checks passed again. |

**Not done yet (needs desktop Excel and the site):**
- Two Solver starts (0/0/0 and 20/0/0) and whether they agree.
- Farm Profit Lab cross-check of one intermediate marginal cost.

**Tomato MC dip:** located at about 6 beds. Not explained here (that is Stage 3).
