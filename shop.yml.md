# Bedwars Default Shop

The default `shop.yml` is located in the code-part of this repository:
https://github.com/Yannici/bedwars-reloaded/blob/master/src/main/resources/shop.yml

# Editing shop.yml

Feel free to modify your `shop.yml` however you like it.

## General Structure

`shop.yml` is a `YAML`-file. The `YAML`-layout has one very important thing to keep in mind: Indents being used for structuring the file always consist of two spaces (no tabs!). If you experience any error, please paste your YAML file on [yamllint.com](http://www.yamllint.com) to check if your general structure is valid.

```yml
shop:                                              # just something to start shop.yml
  blocks:                                          # # category key - needs to be unique - hidden for players
    item: SANDSTONE                                # # # material which is shown in category selection
    name: "Blocks"                                 # # # name of the category which is shown to players
    order: 10                                      # # # integer value for ordering multiple categories
    permission: bw.base                            # # # permission for accessing this category
    lore:                                          # # # lore (list) constructs a description for this category
    - "Get to the others! Possible with blocks."   # # # # list of lore-lines - add more lines if you'd like to do so
    offers:                                        # # # offers (list) - add your offers for the category there
    - reward:                                      # # # # reward is the item the player can buy
      - type: STAINED_CLAY                         # # # # # add an itemstack here, use a material (type)
        amount: 2                                  # # # # #   and give information about the amount being offered
      price:                                       # # # # price is the item the player needs to give for buying
      - type: CLAY_BRICK                           # # # # # add an itemstack here, use a material (type)
        amount: 2                                  # # # # #   and give information about the amount being offered
```
You can find a list of materials (type) you can use on https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html

## Example with two (or more) categories

```yml
shop:
  blocks:                                         # here is where your first category starts
    item: SANDSTONE
    name: "Blocks"
    order: 10
    permission: bw.base
    lore:
    - "Get to the others! Possible with blocks."
    offers:                                       # how to add more offers to the offer section is being explained below
    - reward:
      - type: STAINED_CLAY
        amount: 2
      price:
      - type: CLAY_BRICK
        amount: 2
  swords:                                         # here is where your second category starts
    item: DIAMOND_SWORD
    name: "Swords"
    order: 20
    permission: bw.base
    lore:
    - "Get a sword for attacking your enemies"
    offers:                                       # how to add more offers to the offer section is being explained below
    - reward:
      - type: IRON_SWORD
        amount: 1
      price:
      - type: GOLD_INGOT
        amount: 3
                                                  # feel free to add more categories...
```

## Example with two (or more) offers in a category

```yml
shop:
  blocks:
    item: SANDSTONE
    name: "Blocks"
    order: 10
    permission: bw.base
    lore:
    - "Get to the others! Possible with blocks."
    offers:                                       # "offers" is a list. you can add multiple offers here.
    - reward:                                     # first offer (with all information - see "General Structure")
      - type: STAINED_CLAY
        amount: 2
      price:
      - type: CLAY_BRICK
        amount: 2
    - reward:                                     # second offer (with all information - see "General Structure")
      - type: ENDER_STONE
        amount: 2
      price:
      - type: IRON_INGOT
        amount: 2
                                                  # feel free to add more offers...
```

## Example with two trade items in one offer

```yml
shop:
  blocks:
    item: SANDSTONE
    name: "Blocks"
    order: 10
    permission: bw.base
    lore:
    - "Get to the others! Possible with blocks."
    offers:                                       
    - reward:
      - type: STAINED_CLAY
        amount: 2
      price:                                      # you can add one or two items to that price list:
      - type: CLAY_BRICK                          # players need to give 2 CLAY_BRICK
        amount: 2
      - type: IRON_INGOT                          # -and- 2 IRON_INGOT
        amount: 2
```

## Examples of special itemstacks (enchantments or potions)

### Enchanted Items
*Example: Iron Sword with Sharpness 2 and Durability 3*
```yml
    - reward:                                # simply start with a new reward
      - type: IRON_SWORD                     # specify the item type as normal
        amount: 1                            # as well as the amount
        meta:                                # now it's getting tricky…
          ==: ItemMeta                       # we need to use ItemMeta here
          meta-type: UNSPECIFIC              # meta-type is "unspecific" since everything is pretty normal here
          enchants:                          # let's get started with the "enchants" section
            DAMAGE_ALL: 2                    # and add a first enchantment and its level
            DURABILITY: 3                    # and a second one (or even more)
      price:                                 # the price part is as usual
      - type: IRON_INGOT
        amount: 2
```
You can find a list of enchantments (enchants) you can use on https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html

### Potions

#### 1.8:
*Example: Potion of Strength*
```yml
    - reward:
      - type: POTION
        damage: 8201
      price:
      - type: GOLD_INGOT
        amount: 1
```
`damage` indicates the type of your potion. You can find the right ID on http://minecraft-ids.grahamedgecombe.com/potion-calculator (`metadata`)

#### 1.9+: Simple Way

*Example: Potion of Strength*
```yml
    - reward:
      - type: POTION
        meta:
          ==: ItemMeta
          meta-type: POTION
          potion-type: strength
      price:
      - type: GOLD_INGOT
        amount: 1
```
`potion-type` indicates which potion is getting offered. You can extend those potions with prefixing the `potion-type` with `long_` and increase the potion level with prefixing `strong_`.
You can find a table of possible potion-types (`potion-type`) you can use on
http://minecraft.gamepedia.com/Potion#Item_data

```yml
    - reward:
      - type: POTION
        meta:
          ==: ItemMeta
          meta-type: POTION
          potion-type: long_strength
      price:
      - type: GOLD_INGOT
        amount: 1
```
```yml
    - reward:
      - type: POTION
        meta:
          ==: ItemMeta
          meta-type: POTION
          potion-type: strong_strength
      price:
      - type: GOLD_INGOT
        amount: 1
```
Same works for other potions like `swiftness` or `regeneration` or `...`: `strong_swiftness` / `long_swiftness` / `...`

#### 1.9+: Advanced Way

For advanced users, there is a possibility to create potions with individual effects. You can add multiple effects with different durations and much more configuration options.

*Example: Potion of Strength (like above, but the advanced way)*
```yml
    - reward:
      - type: POTION
        meta:
          ==: ItemMeta
          meta-type: POTION
          display-name: "Potion of Strength I"
          custom-effects:
          - ==: PotionEffect
            effect: 5
            duration: 3600
            amplifier: 0
            ambient: true
            has-particles: true
      price:
      - type: GOLD_INGOT
        amount: 1
```

Let's create an OP Potion and add a regeneration effect next to the strength effect:

*Example: OP Potion*
```yml
    - reward:
      - type: POTION
        meta:
          ==: ItemMeta
          meta-type: POTION
          display-name: "OP Potion"
          custom-effects:
          - ==: PotionEffect                      # Strength Effect
            effect: 5
            duration: 3600
            amplifier: 0
            ambient: true
            has-particles: true
          - ==: PotionEffect                      # Regeneration Effect
            effect: 10
            duration: 3600
            amplifier: 0
            ambient: true
            has-particles: true
      price:
      - type: GOLD_INGOT
        amount: 20
```
You can find a list of possible effect ids (`effect`) you can use on
http://minecraft-helpandinfo.weebly.com/potion-effects-ids.html


## List of BedwarsRel's Special Items

Feel free to modify `display-name` or `lore` or `price` values, but better keep the rest as it is.

### Magnet Shoe

```yml
    - reward:
      - type: IRON_BOOTS
        meta:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          display-name: "Magnet-Shoes"
          lore:
          - "Wear those shoes and have a 75%"
          - "chance of getting no knock back!"
      price:
      - type: IRON_INGOT
        amount: 6
      - type: GOLD_INGOT
        amount: 1
```

### Protection Wall

```yml
    - reward:
      - type: BRICK
        meta:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          display-name: "Protection Wall"
          lore:
          - "Use a protection wall to instantely"
          - "create a wall in front of you!"
      price:
      - type: CLAY_BRICK
        amount: 64
```

### Rescue Platform

```yml
    - reward:
      - type: BLAZE_ROD
        meta:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          display-name: "Rescue Platform"
          lore:
          - "Protect yourself from falling into"
          - "void with a rescue platform"
      price:
      - type: IRON_INGOT
        amount: 15
```

### TNT Sheep

```yml
    - reward:
      - type: MONSTER_EGG
        meta:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          display-name: "TNT-Sheep"
          lore:
          - "Use the TNT-Sheep! It will"
          - "walk towards your closest enemy"
          - "and explode within 8 seconds!"
          internal: H4sIAAAAAAAAAONiYOBi4HTNK8ksqQxJTOdgYMpMYWANzkhNLWBgAAABt1TGHQAAAA==
      price:
      - type: GOLD_INGOT
        amount: 10
```

### Tracker

```yml
    - reward:
      - type: COMPASS
        meta:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          display-name: "Tracker"
          lore:
          - "Track the closest enemy around you!"
      price:
      - type: IRON_INGOT
        amount: 5
```

### Trap

```yml
    - reward:
      - type: STRING
        meta:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          display-name: "Trap"
          lore:
          - "Get informed if an enemy steps on your trap"
          - "and your enemy won't be able to move properly."
      price:
      - type: IRON_INGOT
        amount: 3
```

### Base Alarm

```yml
    - price:
      - type: IRON_INGOT
        amount: 3
      reward:
      - type: BARRIER
        meta:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          display-name: "Base Alarm"
          lore:
          - "Get informed when an enemy steps into your base"
          - "and your enemy won't be able to move properly."
```

### Warp Powder

```yml
    - reward:
      - type: SULPHUR
        meta:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          display-name: "Warp Powder"
          lore:
          - "When using this powder you'll get"
          - "teleported to you spawn point within 6 seconds"
          - "Warning: Any movement will stop the process"
      price:
      - type: IRON_INGOT
        amount: 7
```

## For those who read until here

Have a look at the following little HTML-shop.yml-generator: https://bedwarsrel.github.io/shop-generator/.
Maybe this one helps you out a bit.