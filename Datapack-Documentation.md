Firmalife's datapack support for 1.18+ is very similar to that of TFC. The docs for that are [linked here](https://terrafirmacraft.github.io/Documentation/1.18.x/) and should be read as a starting point for any questions you have about these (abbreviated) docs.

Firmalife has two types of non recipe reloadable data. Note how similar to how tfc data jsons go in `data/your_namespace/tfc/the_thing/file.json`, firmalife data goes in `data/your_namespace/firmalife/the_thing/file.json` 

**Greenhouse Types**

Greenhouse types specify what blocks are matched to what tier of greenhouse. Greenhouses are all made from one 'type' of greenhouse block. The climate station tries to match the first blocks it finds touching it to any existing greenhouse types, and from there assumes the rest of the greenhouse will follow that type. All in all, this means that you can specify greenhouses to be made out of any kind of block, provided the blocks aren't on the list of blocks for another greenhouse. The json format is as follows:

- `ingredient`: A [Block Ingredient](https://terrafirmacraft.github.io/Documentation/1.18.x/data/common-types/#block-ingredients) matching the greenhouse blocks of this type.
- `tier`: An integer of the tier of this greenhouse. Planters must be at or above this tier to work in the greenhouse. The Firmalife values are 5, 10, 15, and 20, for wood, copper, iron, and stainless steel greenhouses. Gaps are provided for possible sub-tiers.


Note that the folder name of a greenhouse type is `/greenhouse/`
```
// reference: data/firmalife/firmalife/greenhouse/copper.json
{
  "ingredient": {
    "tag": "firmalife:all_copper_greenhouse"
  },
  "tier": 10
}
```

**Plantable**

A plantable describes something that can grow in the greenhouse.
