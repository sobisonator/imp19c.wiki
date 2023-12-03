One of the fundamental technical script structures of Imperatrix is using provinces as multifaceted objects. In the same way that you can have an object in an OOP programming language, which has multiple variables within it, Imperatrix uses provinces where variables or lists alone don't store enough data per entry.

The pseudocode below represents our method for doing this:

# Example scenario: shareholder records
We want to create an object that stores data about a shareholder in a company. The company may be a company-state that controls land in the world, or a landless tag. The shareholder record needs to contain the following information:
- The company tag to which this record pertains
- Character ID (the shareholder character)
- Number of shares owned

In this scenario, we assume that we create the object from the shareholder tag scope.

## Creating an object
```
random_province = {
	limit = {
		NOT = {
			has_variable = is_share_record # We don't want to overwrite an existing object with this, so be sure to pick an unused province
		}
	}
	set_variable = is_share_record
	save_scope_as = share_record

	# try to use a consistent naming convention for properties so that you know they all relate to the object type. e.g., begin all variables with "share_" in this instance
	set_variable = {
		name = share_company
		value = scope:company_tag
	}
	set_variable = {
		name = share_character
		value = scope:character
	}
	set_variable = {
		name = share_size
		value = 999 # Or whatever you need
	}
}
```

## Storing references to the object
We will then want to be able to reference the province "object" from the company tag and the character tag, for easy scoping.
```
scope:company_tag = {
	add_to_variable_list = {
		name = list_of_share_records
		target = scope:share_record
	}	
}
scope:character_tag = {
	add_to_variable_list = {
		name = list_of_share_records
		target = scope:share_record
	}	
}
```

## Referencing the object
If we want to arbitrarily reference the object or every matching object from any scope, we can use a `random` scope for a single instance, or `every` scope for every instance, with two limits - the first one filtering out for objects of the correct type by checking our `is_share_record` variable is there, then a second `if/limit` check that checks the attribute matches what you want (be it tag, character or value...)

You need to nest the limit like this or it will throw errors for the thousands of provinces that don't have the corresponding attribute variable, causing unnecessary slowdowns.
```
every_province = {
	limit = {
		has_variable = is_share_record
	}
	if = {
		limit = {
			var:share_company = scope:my_company
		}
	}
}
```