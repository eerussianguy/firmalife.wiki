Nut Crafttweaker support:
```zenscript
import mods.firmalife.Nut;

// Nut.addRecipe(string recipe_name, IItemStack log, IItemStack leave, ItemStack output);
// /!\ It use the ItemStack bracket but the Log and the Leave must be a block! it will crash if you give it non blocks.
Nut.addRecipe("test", <firmalife:oven>, <minecraft:dirt>, <firmalife:cinnamon_fence>);

// Nut.removeRecipe(string recipe_name);
// Nut.removeRecipe(IItemStack output);
// you can remove by recipe name or by the Output.
Nut.removeRecipe("firmalife:recipe_name");
Nut.removeRecipe(<minecraft:leather>);
```
