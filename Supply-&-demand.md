# Demand

## How to create a new demand

Modify the following files:

### common/script_values/DEMAND_svalues.txt

1. Create a new header commented out like "### [tradegood]" for the demanded good with the tradegood name, or find an existing header for the tradegood you're modifying.
2. If you're adding a new tradegood, add at least 1 svalue titled DEMAND_[tradegood] which contains the sum of all sources of demand for that tradegood.

### common/script_values/GOODS_svalues.txt

1. If you're adding a source of demand that feeds into manufacturing production, add a malus for deficits. See below for how this works, or check examples in the code. https://github.com/sobisonator/imp19c/wiki/Supply-&-demand#manufacturing-demand

## Unmet demand
If the stockpile for a province is too low, then maluses will be applied to all dependencies.

### Manufacturing demand
With manufacturing demand, this will be a reduction in output of the industry.

The resulting productivity is equal to [current demand] / [stockpile before subtraction].

For example: if an industry demands 100 units of Good A and the stockpile contains 92, production will decrease to 92%

This modifier can stack if there are multiple ingredients.

Lack of non-essential ingredients (i.e. goods that give a bonus to manufacturing but are not essential to outputting the good, e.g. in goods that have multiple possible inputs like alcohol with grain, vegetables and mediterranean fruits all contributing) can never reduce output to 0%

Whenever goods are manufactured, the corresponding demanded amount will at the end of the scripted effect be consumed from the stockpile.

### Consumption demand
With consumed goods, this will be a malus relating to whatever need the good is fulfilling.