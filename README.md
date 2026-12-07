# Notenrechner

![CI](https://github.com/zOnlyKroks/sen-exercises/actions/workflows/ci.yml/badge.svg)

Kleines TypeScript-Projekt für die Übung „Erste CI-Pipeline mit GitHub Actions“.

Funktionen (`src/notenrechner.ts`):

- `gewichteterSchnitt(leistungen)`: nach ECTS gewichteter Durchschnitt, abgeschnitten nach der ersten Nachkommastelle
- `istBestanden(note)`: Note ≤ 4,0

Werkzeuge: TypeScript (Typprüfung), ESLint (statische Analyse), Vitest (Unit-Tests).

## Lokal ausführen (optional, Node.js ≥ 22)

```bash
npm install
npm run typecheck
npm run lint
npm test
```
