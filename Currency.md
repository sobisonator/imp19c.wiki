Currency is the main method for states to manage their finances. The currency system of Imperatrix is based on the gold and silver standards used across the globe in the 19th century.

At its heart, the metallic standard is based on the concept that while cash is a promise, precious metals like gold and silver are real assets that do not significantly fluctuate in value (not always true...), and they are very hard to destroy. This was the concept that helped to give currency value a level of certainty throughout the period represented by Imperatrix.

# Reserves
The most basic part of a currency's value is its reserve backing. Most countries rely on a fractional reserve system, in which they hold a reserve of precious metal whose trade value provides a redeemable value for the currency.

"Redeemable" means that currency can in theory be exchanged for the precious metal, be it silver, gold or both. In practice it may also mean that gold and silver coins are minted for use in exchange, but in game terms this distinction isn't made. Every currency has a **reserve exchange rate** which is the value of currency that can be exchanged for 1 pound of precious metal from the reserve, in the ratio that the precious metals are stored (for example, if the reserves are 80% gold and 20% silver, the reserve exchange rate would buy you 0.8lb of gold and 0.2lb of silver).

## Reserve exchange rate
![image](https://github.com/sobisonator/imp19c/assets/38443890/a841d588-2b66-4766-8c2f-a09430346e8d)

The reserve exchange rate therefore gives you the trade value of the currency, as it is based on the value of the metals. The market value of gold and/or silver is used to determine how much one unit of currency is worth, divided by the number of units of currency needed to redeem one pound of the reserve metal.

## Managing reserves
Every country has a reserve accumulation rate for its reserve metals. This sets how many hundreds of pounds of gold and/or silver it seeks to acquire for its reserve every quarter.

Based on the accumulation rate, governorships within the country send an amount of the specified metals to the reserve every quarter. Governorships with gold and silver mines send their metal directly to the reserve, while those without gold and silver will import it. Gold and silver imports destined for the reserves are paid for out of the state coffers.

## Reserve ratio
![image](https://github.com/sobisonator/imp19c/assets/38443890/a1b6d0a0-dfbb-4777-b41f-c3992c5dc9df)

This is the percentage of the currency available in the country that is backed by precious metal. That is, if all of the currency were to be redeemed for metal from the reserves, what percentage could be redeemed before the reserves are emptied?

This value is based on the reserve exchange rate, and the current value of the reserve metals.

## Base exchange value and minting value
![image](https://github.com/sobisonator/imp19c/assets/38443890/ef801c15-c102-4723-993c-7f566497c471)

The base exchange value determines how much wealth (the game's universal unit used for all spending) one unit of the given currency grants to the country creating it. This is modified down to an actual minting value based on the reserve ratio. The lower the reserve ratio, the less likely it is that the country is going to be able to put up the goods if currency holders try to redeem their cash for cold, hard metal. In turn, therefore, a low reserve ratio means lower trust in the value of the currency, which is represented by a lessened wealth value of newly minted currency.

## Ideal reserve ratio
The ideal reserve ratio represents the minimum reserve ratio necessary to get the full value of your currency when issuing new currency. Generally speaking, the lower this is, the better, but it's not always practical to keep it low.

The ideal reserve ratio is lower if your reserve accumulation rate is higher, because you are effectively stating your intention to increase the size of your reserves, bolstering confidence in cash holders' future ability to redeem cash for metal.

### Formula for ideal reserve ratio
1 - ( ( (Precious metal accumulation rate) / (Precious metal reserve size) ) / 20 )
Min = 0.001
Max = 0.1

## Creating money
![image](https://github.com/sobisonator/imp19c/assets/38443890/9d4ca1fa-d63a-473f-9435-152b17aaea45)

At the start of the game, in most countries both the government and the pops can create money.

* Pops can create money by taking out cash from banks issuing their own notes, which in turn grants wealth to the pops while increasing the amount of privately held cash.

It is typically in the interest of governments to curtail the amount of private bank money printing, to give the government more control over the real value of the currency. A small upside to private bank money printing is the freedom to issue money to pops on-demand without government intervention.

The government can create money in two ways:
1. Issuing national debt to itself: creating new money on its own ledgers. This puts wealth directly in the government treasury equivalent to the minting value of the new cash created.
2. Minting currency for public circulation. This adds cash to the private wealth pool and gives the pops of the country more wealth.

Any new cash created comes with the risk of devaluing the currency, so it must be done in a balanced way.

A country can in theory create an infinite amount of cash, representing low-value coinage, banknotes and national debt. But the more cash you create, the lower your reserve ratio becomes.