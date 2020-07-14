## Options

### Trade randomizer
    randomize:
      enabled: true
      max-trades: 2

**enabled: true**

Trades on traveling merchant will be limited to amount set in **max-trades**. Traders will  pick trades randomly.

**enabled: false**

Wandering traders will always have te same stock of all items set in config.

## Trades

    trade_example:
      maxuses: 1
      result:
        type: item
        amount: 1
        material: GOLDEN_HELMET
        custommodeldata: 1001 # optional
        name: "Golden Crown" # optional
        lore: # optional
          - "Only for the worthy"
          - "Hail to the king, baby"
        enchants: # optional
          - DURABILITY:2
      ingridient1:
        type: item
        amount: 1
        material: EMERALD
        custommodeldata: 1001 # optional
        enchants: # optional
          - DURABILITY:1
      ingridient2:
        type: none

**trade_example** is a unique name of the trade. You can set as many trades as you want. 

**maxuses** is amount of times players will be able to use the trade.

**result**, **ingridient** and **ingridient2** are required in every trade. All the tags for them are [HERE](https://github.com/YouHaveTrouble/WanderingVendors/wiki/Trade-types).
