# Plejd-oversikt

Oversikt over Plejd-anlegget: enheter, knapper og innganger, scenarier, automatikk, kapasitet og dokumenter.

## Legge den på GitHub Pages

1. Lag et nytt repository på GitHub, for eksempel `plejd-oversikt`.
2. Last opp alle filene i denne mappen (også mappen `icons`).
3. Gå til **Settings → Pages**, velg **Deploy from a branch**, branch `main` og mappe `/ (root)`, og lagre.
4. Etter et minutt ligger appen på `https://<brukernavn>.github.io/plejd-oversikt/`.

## Første gang

Appen starter tom. Gå til **Mer → Importer fra Excel** og velg en Excel-eksport fra Claude-versjonen av appen.

## Legge den på hjemskjermen

- **iPhone/iPad (Safari):** Del-knappen → **Legg til på Hjem-skjerm**.
- **Android (Chrome):** menyen ⋮ → **Installer app** / **Legg til på startskjermen**.
- **PC/Mac (Chrome/Edge):** installer-ikonet i adressefeltet.

Dataene lagres i nettleseren på hver enhet. Flytt dem mellom enheter med **Eksporter til Excel** og **Importer fra Excel**.

## Oppdatere appen

Bytt ut `index.html` og øk versjonsnummeret i `sw.js` (`plejd-oversikt-v1` → `v2`), så henter telefonene den nye versjonen.
