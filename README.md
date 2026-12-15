# PacePup Characters

A gallery of four original Froloth character packs for PacePup:

- Boksili (복실이): a cream-white pup with a clover bandana.
- Leo (레오): a golden cub with a star neckerchief.
- Pipo (피포): a mint mini dino-seal pup in a yellow capelet.
- Momo (모모): a peach pup with a leafy sprout.

The catalog points to each `character.json` and preview. Desktop animation frames are 160 x 160 pixels. Color, fever and template menu bar frames are 44 x 36 pixels. See `docs/catalog_atlas.png` for a light and dark background comparison and `SPEC.md` for the v1 contract.

## Create a character pack

1. Create original artwork with permission to distribute it. Draw nine poses in a 3 x 3 grid: idle, walk A, walk B, run A, run B, sit, dangle, fever and happy. Keep each pose inside its cell, with a closed dark outline and uniform blue background.
2. Use PacePup Forge to process a starter roster sheet, or create the equivalent PNG files yourself. For a new ID, add its metadata to the Forge roster before building, then add its catalog entry. Preserve the frame order and counts in the specification.
3. Write `character.json` according to `schema/character.schema.json`. Use relative paths within the pack. Attribute the creator and declare the correct license.
4. Validate the JSON with a Draft 2020-12 validator and run the Forge validator. Inspect the atlas for halos, clipping, baseline, and animation quality.

From the Forge directory:

```sh
swift run pacepup-forge build-all --raw-dir fixtures/raw_sheets --out-repo ../pacepup-characters
swift run pacepup-forge validate --repo ../pacepup-characters
swift run pacepup-forge atlas --repo ../pacepup-characters --out ../pacepup-characters/docs/catalog_atlas.png
```

## License

The original character packs are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit Froloth, link the license, and indicate changes. Schemas and scripts are available under the MIT license in `LICENSE`.
