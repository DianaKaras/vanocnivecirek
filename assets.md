# Assets – Škoda X

Brandové podklady pro pozvánky. Hodnoty jsou převzaté z oficiálního brandu Škoda; barvy nezaokrouhluj ani nenahrazuj „podobnými“.

## Primární barvy

| Název | HEX | RGB | Použití |
|-------|-----|-----|---------|
| **Emerald Green** | `#0E3A2F` | 14, 58, 47 | Hlavní barva. Tmavé pozadí, nadpisy, text na světlém. (PMS 343) |
| **Electric Green** | `#78FAAE` | 120, 250, 174 | Signální akcent. Tlačítka, zvýraznění. (PMS 7478) Nikdy jako drobný text na bílé. |

Doplňkové barvy (jen akcenty, grafy, stavy):

| Název | HEX |
|-------|-----|
| Black | `#000000` |
| White | `#FFFFFF` |
| Grey | `#6F797A` |
| Light Grey | `#CACECF` |
| Cyan | `#1ED4DF` |
| Amber | `#F7B046` |
| Red | `#F15252` (jen chyba/upozornění) |
| Yellow | `#FAEB67` |

Pravidla:
- Značku nesou Emerald + Electric Green. Stránka má být převážně emerald / bílá / electric.
- Kontrast: bílý nebo Electric Green text na Emerald Green. Electric Green na bílém jen jako výplň za tmavým textem.

```css
:root {
  --emerald: #0E3A2F;
  --electric: #78FAAE;
  --white: #FFFFFF;
  --black: #000000;
  --grey: #6F797A;
  --light-grey: #CACECF;
}
```

## Font: ŠKODA Next

Jediný brandový font. Záložní řada: `Arial, "Helvetica Neue", Helvetica, sans-serif`.

- Nadpisy: **Light** (300) nebo Regular (400), pro důraz Bold (700). Black (900) jen pro velmi velké display texty.
- Běžný text: Regular (400).
- Soubory (web, latinka W01, `.woff2`): [assets/fonts/](assets/fonts/)
  - Thin 100, Light 300, Regular 400, Bold 700, Black 900, každý i kurzíva.
- Font se dodává jako soubory vedle HTML (relativní cesta), nevkládej ho jako base64.

```css
@font-face { font-family: "SKODA Next"; font-weight: 300; font-style: normal;
  src: url("assets/fonts/SKODANextW01-Light.woff2") format("woff2"); }
@font-face { font-family: "SKODA Next"; font-weight: 400; font-style: normal;
  src: url("assets/fonts/SKODANextW01-Regular.woff2") format("woff2"); }
@font-face { font-family: "SKODA Next"; font-weight: 700; font-style: normal;
  src: url("assets/fonts/SKODANextW01-Bold.woff2") format("woff2"); }

body { font-family: "SKODA Next", Arial, "Helvetica Neue", Helvetica, sans-serif; }
```

## Logo Škoda X

Soubory v [assets/logo/](assets/logo/) (RGB, pro obrazovku; SVG preferovaně, PNG s průhledností):

| Varianta | SVG | PNG | Kdy |
|----------|-----|-----|-----|
| Emerald Green | [svg](assets/logo/Skoda_X_Logo_RGB_Emerald_Green.svg) | [png](assets/logo/Skoda_X_Logo_RGB_Emerald_Green.png) | Světlé pozadí |
| Black | [svg](assets/logo/Skoda_X_Logo_RGB_Black.svg) | [png](assets/logo/Skoda_X_Logo_RGB_Black.png) | Světlé pozadí, jednobarevný tisk |
| White | [svg](assets/logo/Skoda_X_Logo_RGB_White.svg) | [png](assets/logo/Skoda_X_Logo_RGB_White.png) | Tmavé pozadí (Emerald) |
| Electric Green | [svg](assets/logo/Skoda_X_Logo_RGB_Electric_Green.svg) | [png](assets/logo/Skoda_X_Logo_RGB_Electric_Green.png) | Tmavé pozadí (Emerald) |

Pravidla:
- Používej dodané soubory beze změny. Logo nekresli znovu, nepřebarvuj, neroztahuj a nepřidávej efekty.
- Na tmavě zeleném pozadí použij White nebo Electric Green, na světlém Emerald Green nebo Black.
- Kolem loga nech volný prostor, nepřibližuj k textu ani k okraji. Na pestré fotce dej pod logo plnou plochu.
- Logo vlož do pozvánky jako `<img src="assets/logo/…svg" alt="Škoda X">` (soubor `assets` musí cestovat vedle HTML).
