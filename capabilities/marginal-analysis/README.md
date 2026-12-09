This includes marginal analysis.
# marginal-analysis

A reusable model for a price-taking firm choosing how much of each product to make. It builds a marginal-cost schedule for each crop, finds where price meets marginal cost, and finds the profit-maximizing mix under limits on land and labor.

## What is here

- `spec.md`: the specification the model was built from, plus audit findings.
- `model.xlsx`: the workbook. Sheets are `Inputs`, `MC_Schedule`, `Optimization`, and `Checks`.

## How to use it

1. Change the yellow input cells on `Inputs`. Everything else is a formula.
2. Open `Optimization` and run Solver (Maximize `Farm_Profit`, changing `Tom_Beds`, `Car_Beds`, `Mes_Beds`, GRG Nonlinear, integer beds, constraints in rows 27 to 31).
3. Read `Checks`. It should say ALL PASS for the base case.

## Base case result

Tomatoes 10,
Carrots 20, mesclun 30 beds. Season profit about $42,762.

exercised in: perfect-competition (Stage 2)
