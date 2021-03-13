Planter Crafttweaker support:
```zenscript
import mods.firmalife.Planter;

// Planter.addRecipe(IIngredient input, ItemStack output, float chance, boolean large);
Planter.addRecipe(<minecraft:stone>, <minecraft:dirt>, 0.5, false);

// Planter.removeRecipe(string recipe_name);
// Planter.removeRecipe(IItemStack output);
// you can remove by recipe name or by the Output.
Planter.removeRecipe("firmalife:recipe_name");
Planter.removeRecipe(<firmalife:something>);
```
