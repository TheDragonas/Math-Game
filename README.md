# Kopfwerk

Ein Lernspiel, das die **Methoden** hinter dem Kopfrechnen lehrt, nicht nur Drill. 10–15 Minuten pro Tag, offline, auf Handy und PC.

> Status: Ausbauplan A–E umgesetzt: alle 8 Welten, 40 Methoden. Das ganze Spiel ist eine einzige Datei: `index.html`. Detailplan: [`docs/plan/index.html`](docs/plan/index.html)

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
| 1 | Zahlgefühl und Überschlag | ✓ (Phase C) |
| 2 | Addition und Subtraktion | ✓ |
| 3 | Multiplikation | ✓ |
| 4 | Division, Brüche, Prozent | ✓ (Phase C) |
| 5 | Potenzen | ✓ (Phase E) |
| 6 | Wurzeln | ✓ (Phase E) |
| 7 | Logarithmen | ✓ (Phase E) |
| 8 | Formeln und Konstanten (Formelsammlung Laborant/in EFZ 2020) | ✓ (Phase D + E) |

## MVP-Umfang

- Welten 2 und 3 mit 14 Methoden (z. B. Kompensation, Ergänzen, ×11, Um den Mittelwert, Basis 100)
- Lektions-Loop, Tagesmix (60 % Wiederholung / 25 % Übung / 15 % neu)
- Modus „Welche Methode?“, Weltprüfung (80 %), Schwächen-Training, Bestzeiten, Hinweis auf kürzesten Weg
- Offline-App (PWA) über GitHub Pages: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png` zusammen hochladen
- Training: Themen und Übungen frei wählen, Schwierigkeit (Automatisch, Leicht, Mittel, Schwer), 10/20/30 Aufgaben
- Rechenweg-Generator, Fehlerdiagnose, einfache Statistik
- Eine einzige HTML-Datei ohne Server, Fortschritt lokal in IndexedDB, Export/Import als JSON

## Phase B (Brilliant-Erlebnis)

- Lernpfad mit Ringen (Bronze/Silber/Gold) und „Als Nächstes“; empfiehlt, sperrt nicht
- Einstufungstest: was sitzt (richtig, ohne Hinweis, < 20 s), wird übersprungen
- Entdecken zum Mitmachen: nächsten Schritt vorhersagen, erst dann wächst das Modell
- Geführte Hinweise: 1 = Auswahlfrage zum Trick, 2 = Lückenschritt, 3 = Schritt + Beispiel
- Selbsterklärung: gelegentlich „Welche Methode hast du benutzt?“
- XP (nur für richtige, abnehmend bei gleicher Aufgabe), Wochenvergleich, Serie mit 1 Pausentag/Woche
- Rätsel des Tages (gleich für alle pro Datum), 10 Erfolge an Können gekoppelt

## Phase C (Rechenarten)

- Aufgaben mit ÷ und „a % von b“, Dezimalzahlen, Komma-Taste (nur bei ÷ und %), Komma oder Punkt auf der Tastatur
- Welt 4: Dividend zerlegen, ÷5/÷25/÷50, wiederholt halbieren, Bruch-Anker, Prozent über 10 %/5 %, Prozent tauschen
- Welt 1: Überschlag × und ÷ (Antworten ±10 % gelten als richtig)
- Vergleich mit Rundungsspielraum (1e-9 relativ) statt exakter Brüche

## Phase D (Labor)

- Welt 8 Teil 1: SI-Vorsätze, Massenkonzentration, Stoffmenge, Massenanteil, Verdünnen (c₁V₁ = c₂V₂), Temperatur °C ↔ K
- Laboraufgaben tragen ihre Frage als Text (`text`, `art`, `teile` in `Aufgabe`); a op b bleibt das Resultat
- Labor-Fall: Geschichte mit 2–3 Schritten (Lösung ansetzen, Verdünnungsreihe, Salzlösung verdünnen)
- Fehler-Detektiv: vorgerechneter Weg mit einem typischen Fehler finden (Tasten 1–9)

## Phase E (Vollausbau)

- Welt 5: Binom, Nachbarquadrat, Zweierpotenzen · Welt 6: Wurzel einschachteln, Wurzel nähern · Welt 7: lg mit Ankern, pH, log₂/Halbwertszeit
- Welt 8 Teil 2: Lambert-Beer, Rf-Wert, Mittelwert, Kreisfläche
- Blitzrunde: 60 s gelernte Methoden, Rekord
- Minus-Taste (±) bei Labor und Logarithmen; Näherungen bei Wurzeln, lg und Labor auf ±2 %
- Zahlenstrahl zum Ziehen in „Entdecken“ (Ergänzen, Kompensation, Verschieben)
- Labor-Fall und Detektiv zählen für XP, Erfolge und Statistik; Selbsterklärung wird gezählt

## Gezielt üben (24.12.)

- Startseite: Themen-Kacheln und Suche zuerst; Fortschritt (Serie, XP, Wochenziel) zugeklappt
- Seite „Gezielt üben“: Thema wählen, Übungen suchen, ganzes Thema oder einzelne Methode üben; von jeder Seite über „🔎 Üben“
- Jede Aufgabe mit ausformuliertem Satz; nach der Antwort aufklappbarer Tipp mit dem effizientesten Rechenweg

## Labor getrennt (24.12.)

- Laboraufgaben (Welt 8 inkl. pH) nur im Labor-Modus: eigene Suche, Labor-Fall, Laborprüfung
- Tagesmix, Einstufung, Blitzrunde, Rätsel, Detektiv, Welche Methode und „Gezielt üben“ nur mit allgemeinen Aufgaben
- log₂ ohne Halbwertszeit-Text, damit ohne Laborwissen lösbar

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

## Rechentypen-Katalog und Taschenrechner (25.12.)
- Labor-Modus: 9 neue Aufgabentypen nach dem Rechentypenkatalog (`src/methoden/rtk.ts`): Mischungsgleichung, Dichte, Stöchiometrie, Titration (mit Titer), Zweipunkt-Kalibration, molares Gasvolumen (22.41 L/mol), Ausbeute, Trocken-/Wassergehalt, Variationskoeffizient.
- Allgemein (ohne Laborwissen): Welt 9 «Gleichungen und lineare Funktionen» (Funktionswert, nach x auflösen, Steigung).
- Taschenrechner (`src/kern/taschenrechner.ts`, `src/ui/taschenrechner.tsx`): eigener Parser ohne eval, √ ln lg exp log(b; x) sin/cos/tan (Grad), Potenzen, Brüche (Resultat auch als Bruch), Ans, Verlauf (localStorage), Gerade durch zwei Punkte mit x↔y.
  Bei Laboraufgaben schon vor der Antwort, sonst nach der Antwort; eigene Seite im Startmenü.

## Bilder und neue Oberfläche (26.12.)
- `src/ui/bilder.tsx`: dynamische Bilder zu den Aufgaben (Zahlenstrahl, Flächenmodell, Bruch- und Prozentbalken mit Regler, Quadrat zum Ausprobieren bei Wurzeln, Log-Skala, Gerade mit verschiebbarem Punkt, Bechergläser beim Mischen/Verdünnen, Thermometer, DC-Platte, Formeldreieck). Vor der Antwort per «👁 Bild», nach der Antwort aufklappbar (bei Fehlern offen), in Lektionen ohne eigenes Modell.
- Start: eine Hauptaktion, farbige Themen, Labor und Rechner als Kacheln, Spiele unter «Spiele und Training».
- Idiotensicher: ✕ fragt nach, Esc nur auf Menüseiten, OK erst mit Eingabe, Einheit in der Antwortanzeige.

## Lösungsfunktion und Lösungsbeispiele (26.12.)
- «📖 Lösung» in jeder Aufgabe (nicht in Prüfungen): Lernmethode, Formel nach Formelsammlung mit Einsetzen (`src/inhalt/formeln.ts`), Rechenweg Schritt für Schritt, Resultat. Wer sie öffnet, bekommt die Aufgabe als «mit Hilfe» gewertet.
- Seite «Lösungsbeispiele» (`src/ui/beispiele.tsx`): drei vorgerechnete Beispiele leicht → schwer, Knopf im Lernpfad und bei «Gezielt üben»/Labor.

## Rechte und Haftung

Copyright (c) 2026 TheDragonas. Alle Rechte vorbehalten.

Gilt für alles an Kopfwerk ausser den fremden Teilen. Die vollständigen und massgebenden Bedingungen stehen in [LICENSE-Kopfwerk.txt](LICENSE-Kopfwerk.txt). Wer Kopfwerk herunterlädt oder benutzt, stimmt ihnen zu.


1. **Urheberrecht:** Kopfwerk - Quellcode, Programm oder Webseite, Aufgaben, Erklärungen, Rechenwege, Texte, Symbole und Gestaltung - ist nach dem schweizerischen Urheberrechtsgesetz (URG, SR 231.1) geschützt. Alle Rechte liegen bei TheDragonas und sind vorbehalten. Kopfwerk ist keine Open-Source-Software. Ausgenommen sind nur fremde Teile; für sie gelten allein ihre eigenen Lizenzen.
2. **Erlaubt:** Kopfwerk in der veröffentlichten, unveränderten Form für eigene, private Zwecke zu benutzen und auf die offizielle Seite zu verlinken. Soweit Teile in einem öffentlichen GitHub-Repository liegen, ausserdem das, was die GitHub-Nutzungsbedingungen dort jedem erlauben (ansehen und auf GitHub forken). Zwingende gesetzliche Rechte bleiben vorbehalten. Darüber hinaus wird keine Lizenz erteilt.
3. **Verboten ohne vorherige schriftliche Erlaubnis von TheDragonas:** Kopfwerk, den Code oder Teile davon zu kopieren, weiterzugeben, zu veröffentlichen, zu verkaufen, zu verändern, zurückzuentwickeln, in andere Werke zu übernehmen, auf andere Weise weiterzuverwenden, geschäftlich zu nutzen oder unter eigenem oder anderem Namen zu verbreiten.
4. **Verstösse:** Das Nutzungsrecht erlischt sofort. TheDragonas behält sich vor, zivil- und strafrechtlich vorzugehen (Art. 62, 63 und 67 URG), insbesondere auf Unterlassung und Schadenersatz.
5. **Keine Gewähr:** Kopfwerk wird kostenlos und so bereitgestellt, wie es ist - ohne jede Gewähr für Fehlerfreiheit, Richtigkeit, Verfügbarkeit, Datensicherheit oder Eignung für einen bestimmten Zweck. Die Nutzung erfolgt auf eigene Gefahr. Kopfwerk dient dem Lernen und Üben; Ergebnisse, Formeln und Konstanten sind vor jeder wichtigen Verwendung (z. B. Labor oder Prüfung) selbst zu prüfen. Regelmässige Backups der eigenen Daten liegen in der Verantwortung der Nutzer.
6. **Haftungsausschluss:** Soweit gesetzlich zulässig, haftet TheDragonas nicht für Schäden jeder Art, die aus der Nutzung oder der Unmöglichkeit der Nutzung von Kopfwerk entstehen, insbesondere nicht für Schäden durch falsche Ergebnisse, Datenverlust, Schäden an Geräten, entgangenen Gewinn, Betriebsunterbrüche oder Folgeschäden. Unberührt bleibt nur die Haftung, die sich gesetzlich nicht ausschliessen lässt (etwa für Absicht und grobe Fahrlässigkeit).
7. **Recht und Anfragen:** Es gilt schweizerisches Recht. Anfragen für eine Erlaubnis an: [KONTAKT EINTRAGEN]
8. **Marken:** Kopfwerk ist ein eigenständiges Projekt und steht in keiner Verbindung zu Brilliant (brilliant.org). Fremde Namen und Marken gehören ihren jeweiligen Inhabern.

Fremde Teile: preact, @preact/signals, @preact/signals-core, ts-fsrs (MIT) und idb (ISC). Ihre Lizenztexte stehen zusammen mit der Kopfwerk-Lizenz in jeder gebauten `index.html` (eingebaut durch `vite.config.ts`).
