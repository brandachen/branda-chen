# Perfect Competition Farm: analysis

My model says to plant 10 beds of tomatoes, 20 of carrots, and 30 of mesclun, for a season profit of about $42,762 (`Optimization!E23`). 

## 1. Where does the money crop stop, and why there?

Tomatoes earn the most per bed, $8,800 (`Inputs`, `Tom_Rev`). But the model plants only 10 of the 20 beds it is allowed to. So the cap is not as much as an issue as cost.

The 10th tomato bed costs about $8,249 to grow (`Farm_MC!D2`). It brings in $8,800, so it adds about $551 to profit. The 11th bed would cost about $9,391 (`Farm_MC!E2`), which is $591 more than it earns (`Farm_MC!G2`). So the farm stops at 10. The decision isn't about revenue per bed. It's about what the next bed earns compared with what the next bed costs.

![Marginal cost against price at the farm level](figures/farm-mc-vs-price.png)

Figure 1 shows the tomato cost line crossing the price line between beds 10 and 11. For this chart I priced every extra hour at the temp rate of $17.36. That fits the farm's real situation, because the owner's 720 hours are already used up by the time a bed is added (total hours are 5,277, `Optimization!B9`).

## 2. Which constraints bind, and what is relaxing one worth?

| Constraint | At the optimum | Status |
|---|---|---|
| Carrot cap | 20 of 20 | binding |
| Mesclun cap | 30 of 30 | binding |
| Tomato cap | 10 of 20 | slack |
| Total beds | 60 of 64 | slack |
| Temp workers | 3.16 of 4 | slack |

(from `Optimization!E27:E31` and `Optimization!B12`)

For carrots and mesclun, a fence stops the farm, not the economics. The 20th carrot bed costs $1,689 against a price of $2,094 (`Farm_MC!D3`). Even a 21st bed would cost only $1,742 (`Farm_MC!E3`), so it would still add $352 (`Farm_MC!G3`). Mesclun is the same: the 30th bed costs $2,420, a 31st would cost $2,454, and the price is $2,700, so one more bed would add $246 (`Farm_MC!G4`).

So if I could remove one cap, carrots come first at $352 a bed, then mesclun at $246. Solver doesn't give a report when beds must be whole numbers, so I read these values from `Farm_MC`.

A fourth temp worker adds nothing since the plan only uses 3.16. Extra beds more than 64 or a higher tomato cap add nothing because the farm already stops tomatoes by cost.

## 3. Does any marginal cost curve fall, and what explains it?

Yes, tomatoes do when each crop is looked at alone (`MC_Schedule`). Marginal cost goes up to $7,661 at bed 5 (`MC_Schedule!D8`), then drops to $4,906 at bed 6 (`MC_Schedule!D9`).

![Tomato marginal cost, beds 1 to 12](figures/tomato-mc-dip.png)

The physical side did not get better. Bed 5 needed 198 extra hours (527 to 725) and bed 6 needed 232 (725 to 957) (`MC_Schedule!B7:B9`). What changed was the cost of an hour. The owner's 720 hours run out during bed 5. The owner's hours cost $34.72 and a temp's hours cost $17.36 (`Inputs`, `Owner_Rate` and `Temp_Rate`). So from bed 6, each hour is half the price, even though more hours are needed. A marginal cost curve measures the cost of the next hour of work and how many hours the next bed needs, not just the land or the plant. In the farm-level view (Figure 1), the dip disappears because the owner's hours are already used up.

## 4. Would each crop make money on its own, and does that matter?

If we charge the full $20,000 fixed cost to one crop at a time, only tomatoes profit (these are my calculations, not workbook cells):

| Crop | Best beds | Profit after fixed | Average variable cost | Average total cost | Price |
|---|---|---|---|---|---|
| Tomatoes | 10 | +$6,173 | $6,183 | $8,183 | $8,800 |
| Carrots | 20 | -$16,489 | $1,918 | $2,918 | $2,094 |
| Mesclun | 30 | -$11,922 | $2,431 | $3,097 | $2,700 |

It doesn't really matter. The $20,000 is owed whether or not I plant, so it doesn't belong in the decision to plant one more bed. Price against marginal cost decides how many beds. Price against average variable cost decides whether to plant a crop at all. Every crop's price is above its average variable cost, so each one helps pay the fixed cost. Carrots and mesclun look bad against average total cost, but that is the wrong test. Together the three crops cover the fixed cost and leave $42,762.

## What my Stage 1 prediction got wrong

I predicted 10 tomato, 20 carrot, and 30 mesclun beds, and the model found exactly that. So I got the mix right, but part of my reasoning was wrong. I said carrots and mesclun reach their caps because their price stays above marginal cost the whole way. That is only true at the farm level. Looked at alone, carrot cost is above price for beds 11 to 16 and mesclun cost is above price for beds 7 to 13 (`MC_Schedule`, columns I and M). They only look cheap in the full farm because the tomatoes use up the owner's expensive hours first. I also didn't see the dip at bed 6 coming, and I assumed labor cost would rise smoothly.
