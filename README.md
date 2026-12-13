# WrapIt! 4.0 – Pläne von Projekt 5b

DHBW Ravensburg, Advanced Software Engineering, TSA24 – Projekt 5b „WrapIt! 4.0“.
Jede Person schreibt einen Plan und gibt ihn als eigenes PDF ab. Layout und Verzeichnisse sind für alle gleich.

**Abgabe: Sonntag, 13.12.2026, 23:59 Uhr** · ein PDF pro Person · max. 5 MB ·
Dateiname `WrapIt_<Plan>_<Nachname>_Rev1.0.pdf` (z. B. `WrapIt_KM-Plan_Sehmsdorf_Rev1.0.pdf`)

## Wer macht was

| Plan | Inhalt | Hauptdokument | Person |
|---|---|---|---|
| RM – Risikomanagement | `kapitel/rm.tex` | `rm.tex` | Finn Supper |
| ZP – Zeit-, Meilenstein- & Personalplan | `kapitel/zp.tex` | `zp.tex` | Simon Gans |
| KM – Konfigurations- & Änderungsmanagement | `kapitel/km.tex` | `km.tex` | Elias Sehmsdorf |
| EP – Entwicklungsplan | `kapitel/ep.tex` | `ep.tex` | Felix Reber |
| QM – Qualitätsmanagement | `kapitel/qm.tex` | `qm.tex` | Tim Sander |

## Dateien

| Datei | Inhalt |
|---|---|
| `main.tex` | gemeinsames Gerüst: Präambel, Deckblatt, Inhaltsverzeichnis, Plan, Verzeichnisse, Anhang |
| `style.tex` | Layout (Arial bzw. Liberation Sans 11 pt, einfacher Zeilenabstand, 6 pt nach Absatz, Deckblatt, Kopf-/Fußzeile) |
| `verzeichnisse.tex` | gemeinsames Abkürzungs- und Begriffsverzeichnis |
| `quellen.tex` | gemeinsamer Quellenkatalog: daraus die genutzten Einträge in den eigenen Plan kopieren |
| `kapitel/<plan>.tex` | Inhalt eines Plans inkl. Plantitel, Rolle, Änderungshistorie, Quellen und Anhang |
| `rm.tex` … `qm.tex` | Einzeiler zum Kompilieren, z. B. `\def\plan{km}\input{main}` |
| `eckdaten.md` | gemeinsame Projektannahmen aus allen Plänen, inkl. offener Widersprüche W1–W4 |
| `referenz/` | Original-PDFs Rev. 1.0 und finale Fassungen (KM, ZP, 5a: PO, SM) zum Vergleichen |

## Kompilieren

XeLaTeX, **zweimal** (für Inhaltsverzeichnis und „Seite x von y“):

```sh
xelatex km.tex
xelatex km.tex
```

Das Ergebnis heißt `km.pdf`; vor der Abgabe nach Schema umbenennen.
Schrift: Arial, sonst automatisch Liberation Sans (metrisch gleich).

**Overleaf:** Repo als ZIP hochladen, *Menu → Compiler:* **XeLaTeX**, *Main document:* `km.tex` (bzw. der eigene Plan).

**Name und Matrikelnummer** gehören nicht ins Repo. Lege lokal (bzw. im eigenen Overleaf-Projekt) eine Datei
`lokal.tex` neben `main.tex` an; sie wird automatisch eingebunden und von Git ignoriert:

```latex
\autor{Elias Sehmsdorf}\matrikel{1234567}
```

## Regeln

1. Jede:r arbeitet nur in `kapitel/<eigener plan>.tex`.
2. Gemeinsame Dateien (`main.tex`, `style.tex`, `verzeichnisse.tex`, `quellen.tex`, `eckdaten.md`) nur nach
   Absprache in der Gruppe ändern, sie wirken auf alle fünf Pläne.
3. Commit-Messages mit Plan-Präfix, z. B. `KM: Baseline-Tabelle ergänzt`.
4. Keine Matrikelnummern committen (`lokal.tex` ist ignoriert).
5. Vor der Abgabe: PDF selbst bauen, Deckblatt (Name, Matrikelnummer, Rolle) und Größe prüfen.

Der unveränderte Ausgangsstand aus `Abgabe.zip` ist mit dem Tag `rev1.0-ausgangsstand` markiert.
