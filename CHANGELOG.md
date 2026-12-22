# Changelog

## 1.0.2 (2026-12-22)

- In Extras > Recipes, the recipe search box and the ingredient product search box now escape their values with PHP's own `htmlspecialchars()` call, written out where each value is printed. They were already escaped, through the page's helper; the output is the same, character for character. The Plugins Library's scan doesn't follow the helper and listed the two lines.
- No change to how the plugin works.

To upgrade, upload the `v1.0.2` folder beside the old one under `zc_plugins/ProductRecipes/`, click **Upgrade** in Plugin Manager, then delete the old folder. Recipes, cooking methods and settings are kept.

## 1.0.1 (2026-12-20)

Tested on Zen Cart 2.0.2, 2.1.1 and 2.2.3, which are now in the manifest's list of supported versions.

- The author name is now myZenCartZone.com (dbltoe), in Plugin Manager and in the README.
- The manifest now carries the plugin's Plugins Library ID, so Plugin Manager can show when a newer version is available.
- No change to how the plugin works.

To upgrade, upload the `v1.0.1` folder beside the old one under `zc_plugins/ProductRecipes/`, click **Upgrade** in Plugin Manager, then delete the old folder. Recipes, cooking methods and settings are kept.

## 1.0.0 (2026-11-17)

First release.

- Recipes page (`index.php?main_page=recipes`) with a paged index, a cooking-method filter, and one page per recipe.
- Ingredients can link to products: live price and stock, a link to the product page, per-line Add to Cart and "Add Checked to Cart". Adding goes through Zen Cart's own cart, so quantity rules and stock rules apply. Products with options link to their product page instead.
- Cooking methods: Microwave, Bake and No Bake to start with; rename, add, turn off or delete them in Extras → Recipes → Cooking Methods. A recipe can have several.
- Extras → Recipes: list, search, filter, add, edit, copy, delete, turn on and off. No-AJAX product finder. Kitchen-fraction amounts (`1 1/2`). Picture upload to `images/recipes/`. Instructions in the admin's HTML editor. One box per language for every text; a language added later gets a copy of the text to translate.
- Recipes sidebox and, on Zen Cart 2.0.0 and later, a link in the Information sidebox.
- Page title and description for each recipe. Print-friendly recipe pages.
- Notifiers for other plugins: admin form and save, copy, delete, index query, filter links, recipe and ingredient lines, add to cart, three template slots.
- Zen Cart 1.5.8 through 3.0.0, PHP 7.4 through 8.5. Encapsulated: no core or template file changed.
