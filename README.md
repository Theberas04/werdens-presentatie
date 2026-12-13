# Werdens Presentatie

> Presentaties en diavoorstellingen — het PowerPoint-alternatief van Werdens OS.

**Werdens Presentatie** is het presentatieprogramma van **Werdens Media**, onderdeel van
**Werdens OS**. Het opent en bewaart PowerPoint-bestanden (`.pptx`, `.potx`, `.ppsx`), exporteert
naar PDF en werkt in het Nederlands.

## Wat het is

Een native desktop-app (Rust + egui) met een lint, een dia-overzicht, notities en een
presentatiemodus. Alles wat de app kan, is ook via de opdrachtregel en via een AI-agent
aan te sturen.

Het is een fork van [DeckCraft](https://github.com/storytold/deckcraft) (Apache-2.0, © de
DeckCraft-bijdragers), afgetakt van commit `720c81d951b5e74f4c3d547334a27fc89d952405`. De engine
en het bestandsformaat zijn **ongewijzigd**; alleen naam, huisstijl, koppelingen en packaging zijn
van Werdens Media. Zie [ATTRIBUTION.md](ATTRIBUTION.md) voor de volledige herkomst en licenties.

## Status

De app is nog **alpha** — upstream meldt zelf dat de presentatiefuncties nog niet klaar zijn voor
dagelijks werk. Daarom staat **LibreOffice** standaard naast de Werdens-apps op Werdens OS, tot de
forks stabiel zijn.

## Bouwen

```bash
cargo build -p werdenspresentatie --release
```

Op Debian/Ubuntu zijn `pkg-config`, `libasound2-dev` en een C/C++-compiler nodig.

## Huisstijl

Het icoon en het woordmerk zijn eigen werk van Werdens Media, getraceerd uit het Werdens
Media-logo, en worden gegenereerd met `tools/make_brand.py`. De rebrand zelf is reproduceerbaar
met `tools/rebrand.py` (idempotent).

## Licentie

MIT OR Apache-2.0. De eigen huisstijl is van Werdens Media; de rest van de code en assets komt van
DeckCraft — zie [ATTRIBUTION.md](ATTRIBUTION.md).
