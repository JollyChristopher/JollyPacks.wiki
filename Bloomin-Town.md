![Welcome to Bloomin Town](./images/bloomin_town/bloomin_town_image.png)

# Overview

Bloomin' Town is an addon for the [New in Town](https://www.planetminecraft.com/data-pack/new-in-town-a-settler-s-experience-data-pack/) datapack that adds new Spring Themed buildings for the Kingdoms section of the story. The buildings will help in gaining flowers, garden blocks, and drops from rabbits and bees.

# Releases
* [v2.0.1](https://github.com/JollyChristopher/JollyPacks/releases/tag/bloomin_town-v2.0.1): Pack format is now updated to 1.18.2
* [v2.0.0](https://github.com/JollyChristopher/JollyPacks/releases/tag/bloomin_town-v2.0.0): Updated buildings to brand new buildings, with villagers that actually level up!
* [v1.0.0](https://github.com/JollyChristopher/JollyPacks/releases/tag/bloomin_town-v1.0.0): Added Greenhouse: This building has a gardener that trades garden related things, with different stock each day.
Added a separate version for snapshots! If you install on the latest snapshot, your gardener will vary his choices with the new Lush Caves blocks!
* [v0.7.0](https://github.com/JollyChristopher/JollyPacks/releases/tag/bloomin_town-v0.7.0): Added Apiary that makes honey related products each day and has a beekeeper, as well as some hives and bees
* [v0.4.0](https://github.com/JollyChristopher/JollyPacks/releases/tag/bloomin_town-v0.4.0): Added Flower Shop! And an uninstall function.
* [v0.2.0](https://github.com/JollyChristopher/JollyPacks/releases/tag/bloomin_town-v0.2.0): Initial release of Bloomin Town, allowing you to build a Rabbit Pen

Everything beyond this point is outdated from v2.0.0!

## Rabbit Pen

![The Rabbit Pen is a beautiful small structure](./images/bloomin_town/rabbit_pen.png)

The Rabbit Pen is a small pen containing some rabbits, with a Rabbit Tender selling and buying various Rabbit related items. It is made with Oak Logs, Rabbit Hide, Carrots, and Stone.

### The Rabbit Pen Recipe
![Rabbit Pen Recipe: 8 Oak Log | 16 Oak Log | 8 Oak Log | 16 Carrot | Building Permit | 4 Rabbit Hide | 2 Stone | 4 Stone | 2 Stone](./images/bloomin_town/rabbit_pen_recipe.PNG)

### The Rabbit Tender's Trades
![Rabbit Tender Trades: 10 Raw Rabbit = 2 Gold Ingot | 4 Gold Ingot = 8 Rabbit Hide | 4 Gold Ingot = 1 Rabbit Foot | 4 Gold Ingot = 5 Cooked Rabbit | 3 Gold Ingot = 1 Rabbit Stew | 16 Carrot = 2 Gold Ingot | 20 Dandelion = 1 Gold Ingot](./images/bloomin_town/rabbit_trades.PNG)

## Flower Shop

![The Flower Shop has a small flower garden](./images/bloomin_town/flower_shop.png)

The Flower Shop has a Florist who sells flowers and bonemeal. Additionally, there is a small flower pot garden outside, where things potted in the plants will spread to nearby empty pots each day. It is made with Oak Logs, Dandelions, Poppies, Flower Pots, Bricks, and Stone.

### The Flower Shop Recipe
![Flower Shop Recipe: 8 Dandelion | 32 Oak Log | 8 Poppy | 4 Flower Pot | Building Permit | 4 Flower Pot | 2 Stone | 8 Bricks | 2 Stone](./images/bloomin_town/flower_shop_recipe.PNG)

### The Florist's Trades
![Florist Trades: 1 Gold Ingot = 10 Dandelion | 1 Gold Ingot = 10 Poppy | 1 Gold Ingot = 10 Blue Orchid | 1 Gold Ingot = 10 Allium | 1 Gold Ingot = 10 Azure Bluet | 1 Gold Ingot = 10 Red Tulip | 1 Gold Ingot = 10 Orange Tulip](./images/bloomin_town/flower_trades_1.PNG)
![Florist Trades Cont'd: 1 Gold Ingot = 10 White Tulip | 1 Gold Ingot = 10 Pink Tulip | 1 Gold Ingot = 10 Oxeye Daisy | 1 Gold Ingot = 10 Cornflower | 1 Gold Ingot = 10 Lily of the Valley | 1 Gold Ingot = 5 Sunflower | 1 Gold Ingot = 5 Lilac](./images/bloomin_town/flower_trades_2.PNG)
![Florist Trades Cont'd: 1 Gold Ingot = 5 Rose Bush | 1 Gold Ingot = 5 Peony | 1 Gold Ingot = 2 Bone Meal](./images/bloomin_town/flower_trades_3.PNG)

### The Flower Garden
The mechanics of the flower garden are a little complex and explained in detail here.
1. Every space within the fenced off area can grow filled pots to empty pots next to them. Even spaces that have no pots can have pots added!
1. The spaces can spread to pots OUTSIDE of the fenced in area if they are adjacent, but those pots cannot spread back!
1. Run bloomin_town:uninstall at your peril! Uninstall will remove the entities that cause the garden to work, and it will be permanently broken! Only run this function if you are sure you are done with Bloomin Town (do NOT run on update!)

## Apiary

![The Apiary has a lot of sticky honey around](./images/bloomin_town/apiary.png)

The Apiary has a Beekeeper who sells and buys honey related items, as well as a barrel that gets stocked with various bee related items each day. It is made with Oak Logs, Dandelions, Bee Hives and Honeycomb.

### The Apiary Recipe
![Apiary Recipe: 4 Oak Log | 8 Oak Log | 4 Oak Log | 4 Dandelion | Building Permit | 4 Dandelion | Bee Hive | 9 Honeycomb | Bee Hive](./images/bloomin_town/apiary_recipe.PNG)

### The Beekeeper's Trades
![Beekeeper's Trades: 1 Gold Ingot = 1 Honey Bottle | 4 Gold Ingot = 1 Honey Block | 3 Honey Bottle = 1 Gold Ingot | 6 Honeycomb = 1 Gold Ingot | 2 Honeycomb Blocks = 2 Gold Ingot](./images/bloomin_town/beekeeper_trades.PNG)

### The Bee Barrel
The barrel at the Apiary will drop some items from the following list each day at noon, deposited directly into the barrel:
* Honeycomb
* Honey Bottle
* Honeycomb Block
* Honey Block
* Bee Nest (the wild ones!)
* Bee Spawn Egg

## Greenhouse

![The Greenhouse has a Gardener who sells the snippings from their garden](./images/bloomin_town/greenhouse.png)

The Greenhouse is a very garden themed glass building, with a Gardener who sells plant items on a rotation every day. It is made with Glass, a Composter, Oak Leaves, and Stone.

### The Greenhouse Recipe
![Greenhouse Recipe: 4 Glass | 8 Glass | 4 Glass | Composter | Building Permit | 16 Oak Leaves | 2 Stone | 2 Stone | 2 Stone](./images/bloomin_town/greenhouse_recipe.PNG)

### The Gardener's Trades
The Gardener will change their trades every day at noon. They use the extra plant stuff from that day's work, so get it while it is fresh!
Options include:
* 5-10 of any leaves, bamboo, or sugar cane
* 4-8 of carrots, potatoes, grass blocks, or vines
* 3-6 of ferns, grass (items), or lily pads
* 2-4 of podzol
* 1-4 of beetroot seeds, tall grass, or large ferns

If using the snapshot version, you'll also have access to:
* 6-12 of moss blocks
* 5-10 of either azalea leaves
* 4-8 of glow berries
* 3-6 of small dripleaf
* 1-4 of either azalea bush, hanging roots, or big dripleaf
* a spore blossom