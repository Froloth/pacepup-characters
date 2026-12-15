# PacePup Character Pack Specification (v1)

`pacepup-characters` stores open, IP-safe original character packs consumed by `PacePup` and generated/validated by `pacepup-forge`.

## Directory Layout

```text
pacepup-characters/
  catalog.json
  schema/
    character.schema.json
  packs/
    boksili/
      character.json
      preview.png
      desktop/
        idle_0.png
        idle_1.png
        walk_0.png
        walk_1.png
        walk_2.png
        walk_3.png
        run_0.png
        run_1.png
        run_2.png
        run_3.png
        sit_0.png
        sit_1.png
        dangle_0.png
        dangle_1.png
        fever_0.png
        fever_1.png
        fever_2.png
        happy_0.png
        happy_1.png
      menubar/
        color_run_0.png
        color_run_1.png
        color_run_2.png
        color_run_3.png
        fever_run_0.png
        fever_run_1.png
        fever_run_2.png
        fever_run_3.png
        template_run_0.png
        template_run_1.png
        template_run_2.png
        template_run_3.png
        template_sit.png
    leo/
      ...
    pipo/
      ...
    momo/
      ...
```

## `character.json` Schema (v1)

```json
{
  "schemaVersion": 1,
  "id": "boksili",
  "name": "Boksili",
  "localizedNames": {
    "ko": "복실이",
    "en": "Boksili"
  },
  "tagline": {
    "ko": "네잎클로버 스카프를 두른 성실한 복실 강아지",
    "en": "Hardworking fluffy pup with a four-leaf clover bandana"
  },
  "author": "Froloth",
  "license": "CC-BY-4.0",
  "palette": {
    "accentHex": "#34D399",
    "feverTintHex": "#EF4444"
  },
  "desktop": {
    "canvasSize": [160, 160],
    "defaultScale": 0.58,
    "footInsetBottomPx": 10,
    "facesRightByDefault": true,
    "animations": {
      "idle": ["desktop/idle_0.png", "desktop/idle_1.png"],
      "walk": ["desktop/walk_0.png", "desktop/walk_1.png", "desktop/walk_2.png", "desktop/walk_3.png"],
      "run": ["desktop/run_0.png", "desktop/run_1.png", "desktop/run_2.png", "desktop/run_3.png"],
      "sit": ["desktop/sit_0.png", "desktop/sit_1.png"],
      "dangle": ["desktop/dangle_0.png", "desktop/dangle_1.png"],
      "fever": ["desktop/fever_0.png", "desktop/fever_1.png", "desktop/fever_2.png"],
      "happy": ["desktop/happy_0.png", "desktop/happy_1.png"]
    }
  },
  "menuBar": {
    "canvasSize": [44, 36],
    "pointSize": [22, 18],
    "colorFrames": [
      "menubar/color_run_0.png",
      "menubar/color_run_1.png",
      "menubar/color_run_2.png",
      "menubar/color_run_3.png"
    ],
    "feverFrames": [
      "menubar/fever_run_0.png",
      "menubar/fever_run_1.png",
      "menubar/fever_run_2.png",
      "menubar/fever_run_3.png"
    ],
    "templateFrames": [
      "menubar/template_run_0.png",
      "menubar/template_run_1.png",
      "menubar/template_run_2.png",
      "menubar/template_run_3.png"
    ],
    "sleepingTemplateFrame": "menubar/template_sit.png"
  },
  "preview": "preview.png"
}
```

## `catalog.json` Schema

```json
{
  "schemaVersion": 1,
  "defaultCharacterID": "boksili",
  "characters": [
    {
      "id": "boksili",
      "name": "Boksili",
      "localizedNames": { "ko": "복실이", "en": "Boksili" },
      "tagline": {
        "ko": "네잎클로버 스카프를 두른 성실한 복실 강아지",
        "en": "Hardworking fluffy pup with a four-leaf clover bandana"
      },
      "manifestPath": "packs/boksili/character.json",
      "previewPath": "packs/boksili/preview.png"
    }
  ]
}
```

## Starter Roster (4 Original Characters)

1. `boksili` (`복실이` / `Boksili`) - Cream-white fluffy pup with toasted-biscuit ear tips and a mint-green clover bandana (`accentHex: "#34D399"`, `feverTintHex: "#EF4444"`).
2. `leo` (`레오` / `Leo`) - Golden-apricot stoic bear-fox cub with cocoa ear tips and a sky-blue star neckerchief (`accentHex: "#38BDF8"`, `feverTintHex: "#F43F5E"`).
3. `pipo` (`피포` / `Pipo`) - Pastel mint-teal mini dino-seal pup wearing a sunny yellow hooded dorsal capelet (`accentHex: "#FACC15"`, `feverTintHex: "#EF4444"`).
4. `momo` (`모모` / `Momo`) - Bouncy coral-peach fennec-shiba pup with oversized fluffy ears and a green leaf sprout (`accentHex: "#FB7185"`, `feverTintHex: "#E11D48"`).
