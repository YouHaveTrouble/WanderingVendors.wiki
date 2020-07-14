## All possible trade types to put in config:

All trades have to have a result and 2 ingridients.

### none

An ingridient tag. If used on result, trade will not be added.

Use if you don't want to have one of the ingridients.

      type: none

### item

An ingridient and result tag.

      type: item
      amount: 1
      material: GOLDEN_HELMET
      custommodeldata: 1001
      name: "Golden Crown"
      lore:
        - "Only for the worthy"
        - "Hail to the king, baby"
      enchants:
        - DURABILITY:2

* **amount** - Amount of the item.
* **material** - item material.
* _custommodeldata_ - Custom model data of the item.
* _name_ - item display name.
* _lore_ - item lore.
* _enchants_ - item enchants.

Bold tags are required, _italic_ tags are optional.

### head

An ingridient and result tag.

      type: head
      head: YouHaveTrouble
      amount: 1
      name: "YouHaveTrouble's Head"
      lore:
        - "You're free to hit it"
        - "if I do something stupid"
      enchants:
        - DURABILITY:10

* **head** - Name of the player the head should belong to (textures).
* **amount** - Amount of the item.
* _name_ - head display name.
* _lore_ - head lore.
* _enchants_ - head enchants.

Bold tags are required, _italic_ tags are optional.

### crazycrateskey

Crazy Crates key. Requires CrazyCrates plugin.

      type: crazycrateskey
      crate: basic
      amount: 1

* **crate** - name of the crate.
* **amount** - Amount of keys.
Item data is grabbed directly from crazycrates, so there is no need setting it here.

Bold tags are required, _italic_ tags are optional.


