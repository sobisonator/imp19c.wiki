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

### Unlock requirements in INDUSTRY_unlocked_svalues
```
INDUSTRY_unlocked_TEMPLATE = {
	value = 0
	if = {
		limit = {
			civic_tech >= 0 # Placeholder. Maybe reflect in the industrial_goods_buttons scripted GUI so it shows up in tooltip?
			# invention = # Should probably be linked to inventions instead!
		}
		value = 1
	}
}
```

### Localisation string. Example: Naval supplies
```
# NAVAL SUPPLIES

ind_naval_supplies_ingredient_copper:0 "$industry_TT_ingredient_p1$copper$industry_TT_ingredient_p2$naval_supplies_copper$industry_TT_ingredient_p3$naval_supplies_production_copper$industry_TT_ingredient_p4$naval_supplies_copper$industry_TT_ingredient_p5$"

ind_naval_supplies_ingredient_bronze:0 "$industry_TT_ingredient_p1$bronze$industry_TT_ingredient_p2$naval_supplies_bronze$industry_TT_ingredient_p3$naval_supplies_production_bronze$industry_TT_ingredient_p4$naval_supplies_bronze$industry_TT_ingredient_p5$"

ind_naval_supplies_ingredient_steel:0 "$industry_TT_ingredient_p1$steel$industry_TT_ingredient_p2$naval_supplies_steel$industry_TT_ingredient_p3$naval_supplies_production_steel$industry_TT_ingredient_p4$naval_supplies_steel$industry_TT_ingredient_p5$"

ind_naval_supplies_ingredient_industrial_fibres:0 "$industry_TT_ingredient_p1$industrial_fibres$industry_TT_ingredient_p2$naval_supplies_industrial_fibres$industry_TT_ingredient_p3$naval_supplies_production_industrial_fibres$industry_TT_ingredient_p4$naval_supplies_industrial_fibres$industry_TT_ingredient_p5$"

PROVWINDOW_GOV_NAVAL_SUPPLIES_PRODUCED_TT:0 "#L #T Naval supplies Industry#!#!	$industry_TT_p1$naval_supplies$industry_TT_p2$naval_supplies$industry_TT_p3$naval_supplies$industry_TT_p4$naval_supplies$industry_TT_p5$naval_supplies$industry_TT_p6$					$ind_naval_supplies_ingredient_copper$					$ind_naval_supplies_ingredient_bronze$					$ind_naval_supplies_ingredient_steel$				$ind_naval_supplies_ingredient_industrial_fibres$				$industry_TT_p7$naval_supplies$industry_TT_p8$naval_supplies$industry_TT_p9$naval_supplies$industry_TT_p10$naval_supplies$industry_TT_p11$"
```
