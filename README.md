# appx-builder

Privat byggerepo for **Skiftplan**. Det finnes bare for å lage pakken til Microsoft Store.

Microsoft Store-pakker (MSIX/AppX) kan bare bygges på Windows. Skiftplan utvikles på Linux, så
koden ble lagt her for å bruke GitHubs Windows-maskiner.

## Hva den gjorde
1. Jobben **Microsoft Store-pakke** (`.github/workflows/msstore.yml`) kjørte på `windows-latest`.
2. `electron-builder --win appx --x64` bygde `Skiftplan-1.0.0-store.appx` med identiteten fra
   Partner Center (`runeball.Skiftplan`, Store-ID `9MXGK0R99D6L`), satt i `package.json` → `build.appx`.
3. Pakken ble lastet opp som artefakt og derfra til Partner Center. Microsoft signerer den selv ved godkjenning.

## Bygge på nytt
Actions → **Microsoft Store-pakke** → **Run workflow**. Pakken ligger under jobbens **Artifacts**.
Øk `version` i `package.json` for hver ny innsending.

Selve appen, kildekoden og nedlastingene får sitt eget repo: `runebalstad/skiftplan`.
