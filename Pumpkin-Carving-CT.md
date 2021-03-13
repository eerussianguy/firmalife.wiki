Pumpkin Carving Crafttweaker support:
```zenscript
import mods.firmalife.PumpkinCarving;

// PumpkinCarving.addRecipe(string recipe_name, IItemStack output, string... pattern);
PumpkinCarving.addRecipe("minecraft_pumpkin", <minecraft:pumpkin>, " XXX ",
                                                                              "XXXXX",
                                                                              "XXXXX",
                                                                              "XXXXX",
                                                                              " XXX ");
// PumpkinCarving.removeRecipe(string recipe_name);
// PumpkinCarving.removeRecipe(IItemStack output);
// you can remove by recipe name or by the Output.
PumpkinCarving.removeRecipe("firmalife:recipe_name");
PumpkinCarving.removeRecipe(<firmalife:something>);
```
