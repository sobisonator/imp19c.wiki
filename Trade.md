## Purchase Order Plan

1. Wealth from pops in the governorship should all be pooled up to determine the "Purchasing Power" of the governorship for that quarter.
* This would be "WEALTH_governorship_total"
* This would work as a "last resort" sorting method for prioritising which governorships get goods when the tradezone's supply is insufficient.

2. Then sort demand by how important the trade good is.
   - This would be done by creating a seperate "weighted" demand svalue for each svalue.
     Here a "weight" can be applied to make some goods more important
     Check DEMAND_svalues

3. The purchase order will then be made to nearby trade zones that have an available stockpile for the goods that are in demand.
   - How to do this...we suggested having a list of countries that is built whenever territory changes in each trade zone.

4. Once the order is sent the movement cost between the trade zones can be factored in along with the price of the good. This will give the final price of the order.
   - How to do this...

5. After the order is made the goods will be "moved" into the stockpile of the governorship that ordered them.
   - So...to do this the stockpile value that actually has an effect MUST be a variable not an svalue.
   This is because svalues are can't be added in the same way as variables. There is no svalue = svalue + 10 but that does exist for vars.

* As a general note we want to have as few things called quarterly as possible. Purchase orders will occur quarterly but
most things that support it should happen yearly or bi-yearly for performance