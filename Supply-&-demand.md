# Demand

## How to create a new demand

Modify the following files:

### common/script_values/DEMAND_svalues.txt

1. Create a new header commented out like "### [tradegood]" for the demanded good with the tradegood name, or find an existing header for the tradegood you're modifying.
2. If you're adding a new tradegood, add at least 1 svalue titled DEMAND_[tradegood] which contains the sum of all sources of demand for that tradegood. Remember to use the svalues defined at the head of the file rather than defining a number, so your demand can be balanced alongside the other demand types.
3. If you're adding a source of demand that feeds into manufacturing production, add a svalue for the malus if there is a supply deficit. The format is as follows. The if & else statements are necessary to avoid dividing by 0 when a deficit is applied from an empty stockpile.

```
DEMAND_grain_industry_alcohol_malus = {
	value = DEMAND_grain_from_industry_alcohol
	if = {
		limit = {
			var:grain_stockpile > 0
		}
		divide = var:grain_stockpile
	}
	else_if = {
		limit = {
			var:grain_stockpile = 0
		}
		value = deficit_malus_large # Should be 0 if the good is essential for production.
	}
	min = deficit_malus_large
}
```
Note the optional non-essential demand. This is useful if you are creating a demand for a high-tech good that is only available late-game and thus production can exist early-game but only reaches full efficiency late game, or if your industry can take various alternative sources of input.

### common/script_values/GOODS_svalues.txt

1. If you're adding a source of demand that feeds into manufacturing production, apply the malus for deficits. See below for how this works, or check examples in the code. https://github.com/sobisonator/imp19c/wiki/Supply-&-demand#manufacturing-demand

The format is as follows:
```
GOODS_governorship_alcohol_produced = {
	value = INDUSTRY_alcohol_factories
	multiply = 5
	if = { # Malus from not enough grain
		limit = {
			var:grain_stockpile < DEMAND_grain_from_industry_alcohol
		}
		multiply = DEMAND_grain_industry_alcohol_malus
	}
}
```

### common/scripted_effects/se_ECON_goods_production.txt

1. If you're adding a source of demand that feeds into manufacturing production, find the corresponding `GOODS_governorship_produce_manufactured` effect and add an effect beneath it subtracting from the goods stockpiles that are consumed. Indent this by one more tab to indicate that it's related to the above industrial production effect.

The format is as follows:
```
	GOODS_governorship_produce_manufactured = {
		industry_assigned = INDUSTRY_factories_assigned_alcohol
		amount = GOODS_governorship_alcohol_produced
		into_stockpile = alcohol_stockpile
	}
		GOODS_consume_industrial_demand = {
			from_stockpile = grain_stockpile
			demand = DEMAND_grain_from_industry_alcohol
		}
```

## Unmet demand
If the stockpile for a province is too low, then maluses will be applied to all dependencies.

### Manufacturing demand
With manufacturing demand, this will be a reduction in output of the industry.

The resulting productivity is equal to [stockpile before subtraction] / [current demand].

For example: if an industry demands 100 units of Good A and the stockpile contains 92, production will decrease to 92%

This modifier can stack if there are multiple ingredients.

Lack of non-essential ingredients (i.e. goods that give a bonus to manufacturing but are not essential to outputting the good, e.g. in goods that have multiple possible inputs like alcohol with grain, vegetables and mediterranean fruits all contributing) can never reduce output to 0%

Whenever goods are manufactured, the corresponding demanded amount will at the end of the scripted effect be consumed from the stockpile.

### Consumption demand
With consumed goods, this will be a malus relating to whatever need the good is fulfilling.