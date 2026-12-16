# Pozvánky na akce – instrukce pro Clauda

Tento projekt slouží k vytváření HTML pozvánek na firemní a společenské akce.

## Jazyk
- Komunikuj česky. Texty v pozvánkách jsou také česky (formální tykání, přátelský tón).

## Pojmenování výstupu
- Každá pozvánka je **jeden samostatný soubor HTML** pojmenovaný podle akce, např. `vánoční-vecirek.html`, `letní-piknik.html`.
- Název piš malými písmeny, slova spojuj pomlčkou. Soubor ukládej do kořene projektu.
- Nikdy nepřepisuj existující pozvánku jiné akce; pro novou akci vytvoř nový soubor.

## Šablona
- Základ je [vánoční-vecirek.html](vánoční-vecirek.html). Nová pozvánka vzniká jeho kopií.
- Všechny údaje o akci jsou v bloku `const EVENT = {...}` na začátku skriptu. Měň **jen tento blok** (a případně emoji a barvy v `:root`), pokud uživatel nechce jiný vzhled.
- Pole: `emoji`, `kicker`, `title`, `lead`, `date` (RRRR-MM-DD), `start` (HH:MM), `end` (volitelné), `place`, `area`, `dressCode`, `note`, `rsvpEmail`, `rsvpLabel`.
- Den v týdnu se dopočítá automaticky, nezadávej ho ručně.

## Brand
- **Pozvánka určená pro Škoda Auto** musí striktně splňovat [assets.md](assets.md): oficiální barvy, font ŠKODA Next a logo Škoda X (soubory ve složkách `assets/logo/` a `assets/fonts/`). Hodnoty nevymýšlej ani neměň.
- **Pozvánka pro jiné příjemce** nemusí brand dodržovat; použij libovolné barvy, písma a styly podle charakteru akce.
- Pokud není jasné, komu se pozvánka posílá, zeptej se.

## Pravidla
- Soubor musí být samostatný: žádné externí knihovny, fonty ani obrázky, aby šel poslat e-mailem a otevřít offline.
- Nevymýšlej údaje, které uživatel nezadal (adresa, dress code, program). Chybí-li něco důležitého, zeptej se nebo pole vynech.
- Výchozí `rsvpEmail` je e-mail uživatelky; u nové akce ověř, zda nemá být jiný.
- Po vytvoření soubor zkontroluj v prohlížeči (text, datum, den v týdnu, responzivita).
- Barvy a styl uprav podle charakteru akce (vánoce = zelená/zlatá, léto = světlé a barevné apod.). U oficiálních firemních akcí lze použít skill `skoda-brand`.

## Příklad zadání
„Pozvánka na letní piknik 20. 6. 2027, Stromovka, začátek 14:00, dress code sportovní“ → vznikne `letní-piknik.html`.
