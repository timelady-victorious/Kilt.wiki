# Categories

Use a [MeiliSearch](https://docs.meilisearch.com/reference/features/filtering.html) string.
Example of a valid MeiliSearch string to be entered into `categrories_meilisearch`: `"categories='forge' AND NOT categories='fabric'"`

Code:
>`from kilt import labrinth`     
` mod = labrinth.get(categories_meilisearch="categories='forge' AND NOT categories='fabric'")[0]`    
`print(mod.name)`    
OUTPUT:    
>"Oh The Biomes You'll Go" (currently the most popular forge exclusive mod on modrinth, may change)

You can also use licenses and mcversions like you'd expect, with labrinth.get(license="mit", mcversions=[1.16])

