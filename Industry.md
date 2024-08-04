An industrial production chain needs the following values to be set up:

### Definition in INDUSTRY_svalues

```
## TEMPLATE
INDUSTRY_production_rate_TEMPLATE = {
	value = 35
}

INDUSTRY_production_TEMPLATE_base = {
	value = INDUSTRY_production_rate_TEMPLATE
	multiply = INDUSTRY_TEMPLATE_factories
	if = {
		limit = {
			owner = {
				has_variable = production_bonus_TEMPLATE
			}
		}
		multiply = owner.var:production_bonus_TEMPLATE
	}
}

INDUSTRY_production_TEMPLATE = {
	# Applies modifiers from supply
	value = INDUSTRY_production_TEMPLATE_base
	multiply = INDUSTRY_production_TEMPLATE_multiplier
}

INDUSTRY_production_TEMPLATE_multiplier = {
	value = 1
	add = INDUSTRY_malus_TEMPLATE_production_INGREDIENT
	min = 0
}

INDUSTRY_production_TEMPLATE_efficiency = {
	value = INDUSTRY_production_TEMPLATE
	divide = INDUSTRY_production_TEMPLATE_base
}

# Ingredients

# Textile fibres

INDUSTRY_malus_TEMPLATE_production_INGREDIENT = {
	value = 0
	if = {
		limit = {
			has_variable = shortage_INGREDIENT
		}
		subtract = var:shortage_INGREDIENT
		multiply = INDUSTRY_demand_importance_TEMPLATE_INGREDIENT
	}
}

INDUSTRY_demand_importance_TEMPLATE_INGREDIENT = {
	# As a percentage of the crucial ingredients
	value = 1
}

INDUSTRY_base_demand_TEMPLATE_INGREDIENT = {
	value = 20
}

INDUSTRY_demand_TEMPLATE_INGREDIENT = {
	value = INDUSTRY_TEMPLATE_factories
	multiply = INDUSTRY_base_demand_TEMPLATE_INGREDIENT
}
```

### Demand svalues for each INGREDIENT
Under the DEMAND_svalue for each ingredient, include the following lines
```
	if = {
		limit = {
			has_variable = INDUSTRY_factories_assigned_TEMPLATE
		}
		add = INDUSTRY_demand_TEMPLATE_INGREDIENT
	}
```