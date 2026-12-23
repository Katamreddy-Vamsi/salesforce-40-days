# Day 2 · Mega Cricket Auction War Room 🏏

*What I built:* a live auction app where franchises bid on players, purses update automatically, and overspending is blocked.

## Data model
- *Franchise* (Purse, City) and *Player* (Role, Base Price, Country)
- *Auction Bid*: a junction object with two Master-Detail fields (many-to-many)

![Schema](AuctionWarRoomSchema.png)

## Features
- *Roll-up summaries* on Franchise: Total Spent (SUM), Players Bought (COUNT), Highest Buy (MAX), filtered to Won bids
- *Formulas:* Purse Remaining (Purse__c - Total_Spent__c) and Squad Status (nested IF: FULL / LOW PURSE / ACTIVE)
- *Formula checkbox:* Is Overseas (NOT(ISPICKVAL(Country__c, "India")))
- *3 validation rules:*
  - Bid can't be below the player's base price (cross-object Player__r)
  - A Won bid can't exceed the purse left (ISNEW() / ISCHANGED())
  - A Won bid's amount is frozen (PRIORVALUE())
- Custom Lightning app "Auction War Room" with a Recent Items utility

## Mini auction result
Chennai Kings: ₹12 cr spent, ₹8 cr left, 3 players → *FULL*

![Chennai](chennai.png)

## What I learned
- Master-Detail vs Lookup (deletion, ownership, required, roll-ups)
- Junction objects and the primary master
- __c (field) vs __r (walk to the parent record)
- Validation formulas describe the *bad* case: TRUE = blocked
- An object needs a *tab* before it can go in an app

## Known issue
- Overseas Players roll-up shows all won bids (3 instead of 1): roll-up filters can't use cross-object formula fields. *Fix planned for Day 8 with a Flow.*
