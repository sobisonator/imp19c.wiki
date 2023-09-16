# Shipping control
Shipping control is like trade power in EU4: it determines what amount of shipping in a tradezone any given country controls

Your shipping control value is the amount of shipping you can profit from (harbour fees and income from merchant spending). It is both a factor in your percentage of overall control and a cap in the amount of shipping you control. i.e. you may control 50% of 1,000 available shipping points because the shipping control in the TZ is only a total of 100, but with only 50 control you may only benefit from 50 of the 1,000 available points.

## Base
Every coastal and river province provides +1 point to shipping control as a baseline.

## Governorship infrastructure bonus

A bonus from the average infrastructure bonus per province in the governorship is granted to all provinces in that governorship. This is capped by the individual province's number of depot buildings.

## Major ports
Over a certain threshold, provinces can become major ports at which point they provide much greater bonuses to shipping control.

## Shipping control modifiers

Plus:
Coastal
River
Natural harbour 
Chokepoint
Port buildings
Governorship infra

Minus:
Toll rate

Minus:
Blockade (TODO)

Scripted list all cities over a certain minimum are trade hubs.

Set variable = trade hub every quarter (and on trade.1)

Get shipping income as ratio of score in tradezone out of all other ones there. Cap shipping income at actual score.

Do a scripted list for each trade hub in TZ

Plus: promontory
Plus: hub island

Plus:
Major river
Natural river harbour

