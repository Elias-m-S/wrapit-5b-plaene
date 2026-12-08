# Eckdaten – gemeinsame Projektannahmen

Annahmen, die in mehreren Plänen vorkommen, **nur aus den vorhandenen `.tex`-Dateien (Stand Rev. 1.0) extrahiert**.
Nichts davon ist neu festgelegt. Abschnittsnummern beziehen sich auf die kompilierten PDFs (z. B. „ZP §2“ =
`kapitel/zp.tex`, Kapitel 2). Widersprüche zwischen Plänen sind mit **⚠ Widerspruch** markiert und bewusst
**nicht** aufgelöst. Das muss die Gruppe klären.

Änderungen an dieser Datei nur nach Absprache in der Gruppe (siehe README).

**Verfasser:innen der Pläne (Gruppe 5b, laut Gruppenumfrage):** RM – Finn Supper · ZP – Simon Gans ·
KM – Elias Sehmsdorf · EP – Felix Reber · QM – Tim Sander.

Quellen-Kürzel: **RM** = `kapitel/rm.tex`, **ZP** = `kapitel/zp.tex`, **KM** = `kapitel/km.tex`,
**EP** = `kapitel/ep.tex`, **QM** = `kapitel/qm.tex`, **style** = `style.tex`.

---

## 1. Projekt und Beteiligte

| Punkt | Inhalt | Quelle |
|---|---|---|
| Kunde | Freude & Partner KG (Bücher und Geschenkartikel), klassisches Projektmanagement, strenges Controlling, hohe Qualitätsansprüche | alle §1.1 |
| Auftragnehmer | TSX Software Services (Embedded-Dienstleister) | alle §1.1 |
| Auftrag Projekt 5b | Steuersoftware für Papierspender, Zuschnitt und Falttisch inkl. Sicherheitsfunktionen (Messer, Falzvorrichtung) | alle §1.1 |
| Nicht im Auftrag | Scanner-Software (anderes Team bei TSX), Mechanik/Elektronik (Ingenieurbüro im Auftrag des Kunden), Schleife (erst Version 2), nicht-quaderförmige Geschenke | alle §1.1 |
| Scanner-Software | liefert die **Parallelgruppe 5a** bis **15.09.2027**, nicht auf dem kritischen Pfad | alle §7; ZP §4 |
| Kopf/Deckblatt | DHBW Ravensburg · (Advanced) Software Engineering II · Dozent: Stefan Wertheimer · Kurs/Gruppe TSA24 · Projekt 5b | style.tex (`\deckblatt`) |
| Dokumentdatum | 13.12.2026, Revision 1.0 | style.tex; Änderungshistorie aller Pläne |

## 2. Meilensteine und Termine

| ID | Meilenstein | Datum | Gate / Baseline | Software | Quelle |
|---|---|---|---|---|---|
| M0 | Projektstart, Kick-off mit dem Kunden | 04.01.2027 | – | – | ZP §2 Tab. Meilensteine; RM, KM, EP, QM §1.1 |
| M1 | Pflichtenheft verabschiedet | 31.03.2027 | QG1 / BL-1 | – | ZP §2; KM §4 Tab. Baselines; QM §5 Tab. QG |
| M2 | Hardware-Prototyp übergeben | 05.07.2027 | QG2 / BL-2 | 0.3.0 (intern, Simulation) | ZP §2; KM §4; QM §5 |
| M3 | Erste Tests und Vorführungen beim Kunden | 30.11.2027 | QG3 / BL-3 | 0.8.0 | ZP §2; KM §4; QM §5 |
| Freeze | Messe-Freeze (danach nur Fehlerbehebung) | 01.02.2028 | QG4 / BL-4 laut KM, QM (⚠ W1) | 0.9.0+messe | KM §4, §5; QM §5; ZP §2; EP §2.2 |
| M4 | Messe | 15.02.2028 | QG4 / BL-4 laut ZP (⚠ W1) | 0.9.0 | ZP §2 Tab. Meilensteine |
| M5 | Abnahme der finalen Software | 31.07.2028 | QG5 / BL-5 | 1.0.0 | ZP §2; KM §4; QM §5 |

**Weitere Termine**

| Termin | Was | Quelle |
|---|---|---|
| 15.01.2027 | Lastenheft vom Kunden geliefert | EP §3.1; ZP §4 (Gantt) |
| 15.01.2027 | Git, Jira, Dokumentenablage eingerichtet; Werkzeugschulung S-04 | KM §4; ZP §5.3 |
| 01.03.2027 | Zwei Quereinsteiger fangen an | ZP §5.2; RM, KM, EP, QM §1 |
| 15.03.2027 | S-04 für Quereinsteiger | ZP §5.3 (KM §4: „im März 2027“) |
| 31.03.2027 | S-01, S-02 abgeschlossen; ICD-HW, ICD-SC liegen vor | ZP §5.3; EP §3.1; QM §5 (QG1) |
| 30.06.2027 | S-03 abgeschlossen | ZP §5.3; QM §3 (QZ-10) |
| 01.03.–31.05.2027 | S-05 Einarbeitung Quereinsteiger | ZP §5.3 |
| 15.09.2027 | Lieferung Scanner-Software (Gruppe 5a) | alle §7; ZP §4 |
| 03.–14.07.2028 | Abnahmetest T5 | EP §2.2, §5; ZP §4 („Ende des Abnahmetests am 14.07.2028“) |
| ab Mai 2028 | Klärung mit der Linie, wie es für jede Person weitergeht | ZP §5.3 |

**Phasen P1–P6** (Daten in ZP und EP identisch, Bezeichnungen leicht unterschiedlich)

| Phase | Zeitraum | Bezeichnung ZP §4 (Gantt) | Bezeichnung EP §2.2 |
|---|---|---|---|
| P1 | 04.01.–31.03.2027 | Anforderungen | Anforderungen |
| P2 | 01.04.–05.07.2027 | Entwurf, Simulation | Entwurf und Implementierung |
| P3 | 06.07.–15.10.2027 | Integration Prototyp | Integration |
| P4 | 16.10.–30.11.2027 | Systemtest, Vorführung | Systemtest |
| P5 | 01.12.2027–15.02.2028 | Messevorbereitung | Messe |
| P6 | 16.02.–31.07.2028 | Fertigstellung, Abnahme | Abnahme |

**Kritischer Pfad** (ZP §4; EP §2.2): Pflichtenheft (230) → Safety-Konzept (320) → Safety-Funktionen (440) →
Hardware-Integration (530) → Systemtest (540) → M3.

## 3. Team

| Rolle | Anteil in der Rolle / sonst | Erfahrung | Quelle |
|---|---|---|---|
| Projektleitung | ganz (nur die anderen Leitungsrollen arbeiten „nur zu einem Teil“ in der Rolle) | Leitungsrolle | ZP §1.2, §5.1 |
| Technische Leitung | 30 % Leitung / 70 % Softwarearchitektur | Leitungsrolle | EP §1.2 |
| Risikomanagement | 20 % RM / 80 % Anforderungen und Gefährdungsanalyse | Leitungsrolle | RM §1.2 |
| Konfigurationsmanagement | 30 % KM / Rest Build und Integration | Leitungsrolle | KM §1.2 |
| Qualitätssicherung | 80 % QS / 20 % Coaching der Junior-Tester:innen; berichtet an die QM-Beauftragte von TSX, nicht an die Projektleitung | Leitungsrolle | QM §1.2, §2.3; ZP §1.2 |
| Senior-Entwickler | – | Berufserfahrung, **einziger mit Safety-Erfahrung** | alle §1.1 |
| Anforderungsanalystin | – | Berufserfahrung (aus der Unterhaltungselektronik, EP), keine Safety-Erfahrung | alle §1.1; EP §1.1, §3.1; RM R-08 |
| 3 Junior-Entwickler:innen | – | Berufseinsteiger:innen | alle §1.1 |
| 2 Junior-Tester:innen | – | Berufseinsteiger:innen | alle §1.1 |
| 2 Quereinsteiger | ab 01.03.2027 | Quereinsteiger | alle §1.1; ZP §5.2 |

**Summe 14 Personen**, davon 7 Einsteiger:innen (RM §4: „Sieben von vierzehn Personen“).

**Kapazität und Aufwand** (ZP §3.2): 240 PM geschätzt (Delphi 36 PM für AP-200 ÷ 15 %) + 10 PM Risikoreserve =
**250 PM Obergrenze** (Ziel 3); + ca. 12 PM Schulung/Einarbeitung (AP-700) = 262 PM brutto
(12 Personen × 19 Monate + 2 Quereinsteiger × 17 Monate). 1 PM = 140 Arbeitsstunden. Integration und Test 35 %
(ZP Tab. Aufwand; EP §5).

**Regeltermine**

| Termin | Rhythmus | Quelle |
|---|---|---|
| Jour fixe (ganzes Team) | wöchentlich | ZP §6 |
| Technikrunde | jeden Donnerstag | EP §1.2, §6 |
| Schnittstellenrunde mit Scanner-Team und Ingenieurbüro | alle zwei Wochen | EP §1.2 |
| CCB (Vorsitz Projektleitung, Protokoll KM; TL, Senior-Entwickler, RM; QS beratend mit Safety-Veto) | alle zwei Wochen, Mittwoch | KM §2; ZP §6; QM §2.3 |
| Risiko-Review | erste Woche jedes Monats + an jedem Meilenstein | RM §6 |
| Statusbericht an den Kunden (inkl. Top-5-Risiken, Qualitätsteil aus QS-Bericht) | monatlich | ZP §6; RM §6; QM §6 |
| QS-Bericht an Projektleitung und QM-Beauftragte | zu Beginn jedes Monats | QM §6 |
| Prozessaudit der QS | einmal pro Quartal | QM §4 Tab.; KM §6 |
| Lenkungsausschuss (Kunde + TSX-Leitung) | quartalsweise | ZP §6 |
| Meilenstein-Review mit dem Kunden | zu jedem Meilenstein | ZP §6; QM §5 |

**Werkzeuge** (KM §4): Git (GitLab, Zweige main/develop/feature/release), SharePoint (Dokumente), Jira (CR, PR,
Testfälle, Risikoregister, Stundenbuchung), Inventarliste (Hardware).

## 4. Software-Bausteine (Konfigurationseinheiten SW-xx)

Gemeinsames Präfix `KE-` (KM §3 Abb. Produktbaum; EP §3.2 Abb. Architektur). Jeder der sieben Architekturbausteine
ist genau eine Konfigurationseinheit (KM §3; EP §3.2). Fett = sicherheitsrelevant laut KM §3.

| ID | Bezeichnung KM §3 | Bezeichnung EP §3.2 |
|---|---|---|
| KE-SW-01 | Ablaufsteuerung | Ablaufsteuerung |
| KE-SW-02 | Papierspender, Zuschnitt | Papierspender |
| KE-SW-03 | Falttisch, Klebung | Falttisch |
| **KE-SW-04** | **Safety-Modul** | Safety-Modul (SF-01 bis SF-05) |
| **KE-SW-05** | **Scanner-Anbindung** | Scanner |
| KE-SW-06 | Bedienoberfläche | Bedienoberfläche |
| **KE-SW-07** | **Hardware-Abstraktion** | Hardware-Abstraktion |

Weitere Konfigurationseinheiten (KM §3, Anhang A): DOC-01 Lastenheft, DOC-02 Pflichtenheft, **DOC-04 Safety-Konzept**,
DOC-05 ICD-HW, **DOC-06 ICD-SC**, **DOC-10 Safety-Nachweis**; **DAT-01 Parameter Serie**, **DAT-02 Parameter Messe**;
**ENV-01 Compiler und Build**, ENV-03 SIL-Simulation, ENV-04 HIL-Prüfstand (ab Juli 2027); HW-01 Prototyp
(Ingenieurbüro); **EXT-01 Scanner-Software**. (Hinweis: ENV-02 kommt in keinem Plan vor.)

Arbeitspakete der Implementierung (ZP §3.1 Abb. PSP): 410 Ablaufsteuerung, 420 Spender/Zuschnitt,
430 Falttisch/Klebung, 440 Safety-Funktionen, 450 Scanner-Anbindung, 460 Bedienoberfläche (⚠ W3).

Versionierung (KM §4): Semantic Versioning, bis zur Abnahme 0.x, Variante nach „+“ (z. B. 0.9.0+messe); Serien- und
Messe-Variante aus demselben Code, nur Parametersatz unterschiedlich. Programmiersprache C, MISRA C:2012, kein
dynamischer Speicher, keine Rekursion (EP §4).

## 5. Sicherheitsfunktionen SF-xx

Quelle: EP §3.1 Tab. Sicherheitsfunktionen („Arbeitsstand“, endgültig im Pflichtenheft). Referenziert in ZP §2
(Ziel 4), KM §3, QM §3/§5, RM §5.

| ID | Sicherheitsfunktion | Reaktion der Software |
|---|---|---|
| SF-01 | Not-Halt: alle Antriebe sicher stillsetzen | alle Antriebe stoppen, ≤ 10 ms |
| SF-02 | Schutzhaube im Betrieb geöffnet → sofortiger Stopp von Messer und Falzvorrichtung | Messer und Falzvorrichtung stoppen, ≤ 10 ms |
| SF-03 | Zuschnitt nur bei geschlossener Haube und plausibler Lage des Geschenks | Messer bleibt gesperrt |
| SF-04 | Scannerdaten prüfen: Maße außerhalb des zulässigen Bereichs → kein Zuschnitt | kein Zuschnitt, Meldung an der Bedienoberfläche |
| SF-05 | Wiederanlaufsperre: kein selbsttätiger Wiederanlauf nach Stopp | Start erst nach Quittieren und neuem Startbefehl |

Reaktionszeit ≤ 10 ms für SF-01/SF-02 = QZ-06 (EP §3.1; QM §3). SF-01 bis SF-05 im Systemtest T4 bestanden bis M3
(ZP §2 Ziel 4 und Tab. M3; QM QZ-01; EP §6).

## 6. Risiken R-xx

Quelle: RM §4 Tab. Risikoliste und Anhang A (Erstbewertung 13.12.2026). W = Wahrscheinlichkeit A–E (=1–5),
A = Auswirkung 1–5, Stufe = W × A (grün 1–4, gelb 5–9, rot ab 10; RM §3).

| ID | Risiko (kurz) | W | A | Stufe | Eigner:in | Zielbewertung (rote) | auch erwähnt in |
|---|---|---|---|---|---|---|---|
| R-01 | Safety-Wissen nur beim Senior-Entwickler | C | 4 | 12 rot | Technische Leitung | C/2 = 6 | ZP §5.2, Anh. B; EP §2.3 |
| R-02 | Viele Einsteiger:innen im Team | D | 3 | 12 rot | Projektleitung | C/3 = 9 | ZP §5.3, Anh. B; QM §7 |
| R-03 | Einarbeitung der Quereinsteiger | D | 2 | 8 gelb | Projektleitung | – | – |
| R-04 | Hardware-Prototyp verspätet | C | 4 | 12 rot | Technische Leitung | B/4 = 8 | ZP Anh. B; EP §3.2 |
| R-05 | Simulation ungenau | C | 3 | 9 gelb | Technische Leitung | – | EP §3.2, §5 |
| R-06 | Scanner-Software zu spät / Schnittstelle ändert sich | C | 3 | 9 gelb | Technische Leitung | – | ZP Anh. B; EP §5 |
| R-07 | Sicherheitsnachweis scheitert oder verzögert sich | B | 5 | 10 rot | Senior-Entwickler | A/5 = 5 | KM §2; ZP Anh. B; EP §3.1 |
| R-08 | Pflichtenheft lückenhaft bei Safety | C | 3 | 9 gelb | Risikomanager:in | – | EP §3.1; QM §7 |
| R-09 | Messetermin nicht zu halten | B | 4 | 8 gelb | Projektleitung | – | – |
| R-10 | Strenger Kunde bindet Zeit | D | 2 | 8 gelb | Projektleitung | – | – |
| R-11 | Manipulation über Service-Schnittstelle | B | 3 | 6 gelb | Technische Leitung | – | – |
| R-12 | Datenverlust (Repository, Testumgebung) | A | 3 | 3 grün | Konfigurationsmanager:in | – | KM §4 (Restore-Test) |

Risikoreserve 10 PM, deckt vor allem R-02 und R-04 (RM §5; ZP §3.2). Messe-Variante = Notfallplan zu R-07
(RM §5; KM §2).

## 7. Quality Gates und Qualitätsziele

**Quality Gates** (QM §5 Tab. Quality Gates; Gates/Baselines je Meilenstein auch in ZP §2)

| Gate | Zeitpunkt (QM) | Kriterien (Auszug, QM) |
|---|---|---|
| QG1 | M1, 31.03.2027 | Pflichtenheft Rev. 1.0 inspiziert; Gefährdungsanalyse fertig, SF-01–05 spezifiziert; ICD-HW, ICD-SC freigegeben; QZ-10 (S-01, S-02); Audit BL-1 |
| QG2 | M2, 05.07.2027 | Safety-Konzept inspiziert, Architektur-Walkthrough; SW 0.3.0: T1/T2 Basismodule; QZ-03, QZ-10 (Quereinsteiger); Simulation unter KM |
| QG3 | M3, 30.11.2027 | SW 0.8.0: T3/T4 Hauptablauf; QZ-01, QZ-02 (Testfälle), QZ-04, QZ-06 |
| QG4 | Freeze, 01.02.2028 (⚠ W1) | Messe-Variante 0.9.0: SF validiert, Dauerlauf 8 h, QZ-05 (kritisch) |
| QG5 | M5, 31.07.2028 | SW 1.0.0: T5; alle QZ; Sicherheitsnachweis; funktionales + physisches Audit BL-5 |

Ergebnisse: bestanden / bedingt bestanden / nicht bestanden; Safety-Kriterien nie „bedingt“ (QM §5).

**Qualitätsziele** (QM §3 Tab. Qualitätsziele): QZ-01 SF verifiziert (100 %, M3) · QZ-02 Rückverfolgbarkeit
(100 %/100 %, M3/M5) · QZ-03 MISRA-Pflichtregeln (0 Verstöße, jede BL) · QZ-04 Abdeckung (Anweisungen ≥ 90 %,
Zweige ≥ 80 %, Safety-Modul Zweige 100 %, M3) · QZ-05 offene PR (0 kritisch M4; 0 kritisch/hoch M5) ·
QZ-06 Reaktionszeit SF-01/02 ≤ 10 ms (M3) · QZ-07 Reviews (100 %) · QZ-08 Dokumente Rev. ≥ 1.0 (100 %) ·
QZ-09 Gates ≤ 1 Woche Abweichung · QZ-10 Schulungen (31.03.2027 / 30.06.2027).

**Teststufen** (EP §5 Tab. Teststufen): T1 Modultest (ab P2) · T2 Integrationstest SIL (P2) · T3
Hardware-Integration HIL (P3) · T4 Systemtest (P4) · T5 Abnahmetest beim Kunden (P6).

**Schulungen** (ZP §5.3 Tab. Schulungsplan): S-01 Safety-Grundlagen · S-02 MISRA C / Clean Code · S-03 ISTQB
Foundation · S-04 Werkzeuge und Prozesse · S-05 Einarbeitung Quereinsteiger.

**PR-Schweregrade** (KM §5): kritisch (Sicherheitsfunktion betroffen), hoch, mittel, niedrig.

## 8. Baselines und Releases

Quelle: KM §4 Tab. Baselines. Baseline wird erst nach bestandenem Quality Gate freigegeben (KM §4; ⚠ W2).

| Baseline | Meilenstein | Inhalt | Software |
|---|---|---|---|
| BL-1 Anforderungen | M1, 31.03.2027 | Lastenheft, Pflichtenheft Rev. 1.0, ICD-HW, ICD-SC, Gefährdungsanalyse, alle Pläne Rev. 1.0 | – |
| BL-2 Entwurf | M2, 05.07.2027 | Architektur, Safety-Konzept, Software, Simulation | 0.3.0 |
| BL-3 Vorführung | M3, 30.11.2027 | Software auf dem Prototyp, Testdokumente T1–T4 | 0.8.0 |
| BL-4 Messe | Freeze, 01.02.2028 (⚠ W1) | Messe-Variante | 0.9.0 |
| BL-5 Produkt | M5, 31.07.2028 | finale Software, Safety-Nachweis, Dokumentation | 1.0.0 |

Zusätzliche Baselines bei jeder Lieferung an den Kunden und bei Wechsel von Hardware/Werkzeugen (KM §4).
Releases an den Kunden: 0.8.0 (M3), 0.9.0+messe (M4), 1.0.0 (M5); 0.3.0 bleibt intern (KM §4).
Danach Wartung als 1.0.x (EP §5).

---

## Widersprüche und Unschärfen (nicht aufgelöst)

**⚠ W1 – Wann liegen QG4 und BL-4: Freeze (01.02.2028) oder Messe (15.02.2028)?**
- ZP §2, Tab. Meilensteine: Zeile **M4, 15.02.2028**, Spalte Gate/Baseline „QG4, BL-4“; Text: „Ein Meilenstein ist
  erreicht, wenn das zugehörige Quality Gate bestanden und die Baseline eingefroren ist.“
- QM §5: „Eine Ausnahme ist QG4: Es liegt auf dem Messe-Freeze am **01.02.2028**“; Tab. QG: „QG4 – Freeze, 01.02.2028“.
- KM §4, Tab. Baselines: „BL-4 Messe – Freeze, **01.02.2028**“.
- Folgefrage: QM QZ-05 nennt „Nachweis bis M4“, geprüft wird QZ-05 aber in QG4 (Freeze).
- *Vorschlag KM (Elias), noch nicht abgestimmt:* BL-4 und QG4 liegen beim Freeze am 01.02.2028; der 15.02.2028 ist nur der Messetermin.

**⚠ W2 – Reihenfolge Baseline einfrieren → Audit → Quality Gate**
- KM §4: „Zu jedem Meilenstein M1 bis M5 friere ich eine Baseline ein … Freigegeben wird die Baseline erst, wenn
  das Quality Gate bestanden ist.“ KM §6: „Vor jeder Baseline prüft ein Audit … Ohne bestandenes Audit wird das
  Quality Gate nicht bewertet.“ → einfrieren, Audit, Gate, Freigabe.
- QM §5: „Ein bestandenes Gate ist gleichzeitig das Abnahmekriterium des Meilensteins. **Erst danach** wird die
  Baseline eingefroren und freigegeben.“ → Gate vor dem Einfrieren; gleichzeitig verlangt QG1 „Audit BL-1 bestanden“.
- *Vorschlag KM (Elias), noch nicht abgestimmt:* Stand einfrieren (Kandidat) → Konfigurationsaudit → Quality Gate → Baseline freigeben.

**⚠ W3 – Sechs Implementierungs-Arbeitspakete, aber sieben Software-Bausteine**
- ZP §3.1: „Die Arbeitspakete 410 bis 460 der Implementierung entsprechen den Bausteinen der Software-Architektur.“
  Der PSP enthält sechs Pakete (410–460).
- KM §3 / EP §3.2: sieben Bausteine KE-SW-01 bis KE-SW-07. Für **KE-SW-07 Hardware-Abstraktion** gibt es kein
  eigenes Arbeitspaket.
- Zuständig für die Klärung: Simon Gans (ZP).

**⚠ W4 (Lesart) – S-03 für einen oder beide Quereinsteiger?**
- ZP §5.3, Tab. Schulungsplan: S-03 für „Junior-Tester:innen, **ein** Quereinsteiger“.
- QM §3, QZ-10: „Quereinsteiger: S-03 und S-05 laut Schulungsplan“ (lässt sich als „beide Quereinsteiger“ lesen).
- Zuständig für die Klärung: Simon Gans (ZP) und Tim Sander (QM).

**Nur abweichende Bezeichnungen (kein inhaltlicher Widerspruch):** Phasennamen P2–P6 (ZP vs. EP, siehe §2);
Bausteinnamen SW-02, SW-03, SW-05 (KM vs. EP, siehe §4); ENV-02 wird nirgends vergeben.
