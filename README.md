# Kopfwerk

Ein Lernspiel, das die **Methoden** hinter dem Kopfrechnen lehrt, nicht nur Drill. 10–15 Minuten pro Tag, offline, auf Handy und PC.

> Status: MVP spielbar (Welten 2 und 3). Das ganze Spiel ist eine einzige Datei: `index.html`. Detailplan: [`docs/plan/index.html`](docs/plan/index.html)

## Idee

- **Abrufübung statt Lesen:** Jede Einheit verlangt eine eigene Antwort.
- **Verteilte Wiederholung:** Ein FSRS-Planer legt fest, wann eine Methode wiederkommt.
- **Gemischte Aufgaben:** Nach der Einführung kommen Methoden gemischt, du musst die passende erkennen.
- **Rechner erst nach der Antwort:** Danach immer Rechenweg, andere Wege und Fehlerdiagnose.
- **Kein Zeitdruck beim Lernen:** Timer nur optional in Abrufmodi. Keine Leben, keine Strafpunkte.

## Lektions-Loop

Rätsel → Entdecken (interaktives Modell) → Vorgerechnet → Lücken füllen → Frei → Tagesmix

## Inhalt

| Welt | Thema | MVP |
| --- | --- | --- |
| 1 | Zahlgefühl und Überschlag | |
| 2 | Addition und Subtraktion | ✓ |
| 3 | Multiplikation | ✓ |
| 4 | Division, Brüche, Prozent | |
| 5 | Potenzen | |
| 6 | Wurzeln | |
| 7 | Logarithmen | |
| 8 | Formeln und Konstanten (Formelsammlung Laborant/in EFZ 2020) | |

## MVP-Umfang

- Welten 2 und 3 mit 14 Methoden (z. B. Kompensation, Ergänzen, ×11, Um den Mittelwert, Basis 100)
- Lektions-Loop, Tagesmix (60 % Wiederholung / 25 % Übung / 15 % neu)
- Rechenweg-Generator, Fehlerdiagnose, einfache Statistik
- Eine einzige HTML-Datei ohne Server, Fortschritt lokal in IndexedDB, Export/Import als JSON

## Technik

TypeScript · Vite (Build zu einer Datei mit vite-plugin-singlefile) · Preact · ts-fsrs · IndexedDB (idb) · Vitest

Jede Methode ist ein Modul mit derselben Schnittstelle:

```ts
interface Methode {
  id: string;                     // "mult.mittelwert"
  passt(aufgabe): boolean;        // anwendbar?
  loese(aufgabe): Schritt[];      // Rechenweg, letzter Schritt = Resultat
  aufwand(aufgabe): number;       // für "kürzester Weg"
}
```

Jede Methode wird in der CI mit 200 Zufallsaufgaben gegen die direkte Rechnung geprüft, inklusive aller Zwischenschritte.

## Struktur

```
src/
  kern/       Aufgabe, Schritt, seedbarer Zufall
  methoden/   eine Datei pro Methode + Registry
  generator/  Aufgaben je Methode und Stufe
  diagnose/   Fehlermuster erkennen
  lernen/     FSRS, Bewertung, Tagesmix
  speicher/   IndexedDB, Export/Import
  inhalt/     Lektionen als JSON
  ui/         Bildschirme, Ziffernblock, SVG-Modelle
tests/
docs/plan/
```

## Entwicklung

```bash
npm install
npm run dev      # lokaler Server
npm test         # Vitest
npm run build    # erzeugt dist/index.html (alles in einer Datei)
```

Spielen: `index.html` im Browser öffnen oder über GitHub Pages / Cloudflare Pages ausliefern.

## Roadmap

1. **MVP:** Welten 2+3, Lektions-Loop, Tagesmix, Statistik
2. **Rechenarten:** Welten 1, 4, 5, 6; Modi „Welche Methode?“, Blitzrunde
3. **Labor:** Welten 7 und 8, Überschlag, Labor-Fälle, Fehler-Detektiv
4. **Spielwelt:** Laborkarte, Erfolge, Meisterschaftsringe; optional Sync und Freundesliga

## Lizenz

Noch offen.
