# Befunde aus dem Abgleich der Pläne (Stand 12.12.2026)

Verglichen wurden:

- KM-Plan (Sehmsdorf), aktueller Stand auf dem Branch `km-ki-angabe`
- ZP-Plan (Gans), finale Fassung `referenz/WrapIt_ZP-Plan_Gans_Rev1.0.pdf`
- PO-Plan (Burkhardt) und SM-Plan (Winter) von Gruppe 5a, `referenz/`
- EP, QM, RM nur im Stand Rev. 1.0 aus `kapitel/*.tex`, weil ihre finalen Fassungen hier noch nicht liegen

Die Nummern W1–W4 beziehen sich auf [eckdaten.md](eckdaten.md). Neue Befunde haben die Nummern B1, B2 usw.

## 1. Offene Widersprüche

| Nr. | Worum es geht | Wo | Zuständig |
|---|---|---|---|
| **B1** | **CR-0012 zeitlich verdreht.** Im KM-Plan wird CR-0012 (Zähler und Zeitstempel im Scan-Datensatz) am 14.05.2027 beantragt und hebt das ICD-SC von Rev. 1.0 auf 2.0. Zu M1 fehlen die Felder also noch. Im PO-Plan sind sie aber schon in PBI-011 enthalten: Release R0, also vor M1, Stand „nach Sprint 2“ (Ende Januar 2027), mit AK3 „vgl. CR-0012 von 5b“. Auch das Ziel Z4 enthält Zähler und Zeitstempel von Anfang an. Zusätzlich steht CR-0012 im PO-Plan in §8 bei Epic E7 (Release R2), im Anhang aber bei E1 (R0). | PO §3 Tab. 4, §8, Anhang A/B ↔ KM Anhang A | Burkhardt (5a) |
| W1 | **QG4/BL-4 am Freeze oder an der Messe?** Im finalen ZP steht „QG4, BL-4“ weiterhin in der Zeile M4 (15.02.2028), die Zeile heißt jetzt aber „M4 Messe (Freeze am 01.02.2028)“. KM und QM legen beides auf den Freeze am 01.02.2028. | ZP §2 Tab. 1 ↔ KM §4, QM §5 | Gans |
| W2 | **Reihenfolge Einfrieren → Audit → Quality Gate → Freigabe.** Der KM-Plan sagt jetzt ausdrücklich „vor der Freigabe jeder Baseline“. QM §5 lässt die Baseline weiterhin erst nach dem Gate einfrieren. | QM §5 ↔ KM §4, §6 | Sander |
| W3 | **Sechs Implementierungs-Pakete (410–460), aber sieben Software-Bausteine.** Für KE-SW-07 Hardware-Abstraktion gibt es kein Paket. Im finalen ZP unverändert. | ZP §3.1 ↔ KM §3, EP §3 | Gans |
| W4 | **S-03 für einen oder beide Quereinsteiger?** Im finalen ZP unverändert („ein Quereinsteiger“). | ZP §5.3 ↔ QM QZ-10 | Gans, Sander |

**Vorschlag zu B1:** Am einfachsten lässt es sich im PO-Plan beheben: In PBI-011 die AK3 und den Verweis auf CR-0012 streichen und Zähler/Zeitstempel nur über E7/R2 einplanen, also nach CR-0012. Wenn das PDF von 5a schon abgegeben ist, bleibt der Widerspruch stehen. Er betrifft nur Beispiele im Anhang. Im KM-Plan lässt sich CR-0012 nicht sauber vor M1 verlegen, weil das ICD-SC laut ZP §7 bis M1 noch ohne CCB festgelegt wird.

## 2. Im KM-Plan schon angepasst

| Nr. | Befund | Änderung im KM-Plan |
|---|---|---|
| B2 | Laut ZP §6 entscheidet bei Änderungen an Meilensteinen der Lenkungsausschuss. Der KM-Plan nannte bei Klasse 1 nur „CCB und Kunde“. | Tab. 3, Klasse 1: „bei Meilensteinen der Lenkungsausschuss“ |
| B3 | ZP §7 und SM §8 sehen einen Scanner-Stub von 5a für die Tests in der Simulation vor. Im Produktbaum fehlte er, die Nummer ENV-02 war nicht vergeben. | Produktbaum: **ENV-02 Scanner-Stub (5a)**. §3 „Gelieferte KE“ erwähnt ihn. |
| B4 | 5a liefert die Scanner-Software als **Release R2** am 15.09.2027, mit Nachweisen aus der Definition of Done für die Eingangsprüfung (CI-Bericht, Messprotokoll, ICD-SC-Schnittstellentest). | §3: Ein Release kommt erst nach bestandener Eingangsprüfung bei T3 in die Konfigurationsliste. Tab. 2: BL-3 enthält „Scanner-Software R2 (EXT-01)“. |
| B5 | Der PO von 5a vertritt das Scanner-Team im CCB von 5b (ZP §7, PO §8, SM §8). | §2 Änderungsausschuss: bei Themen zum ICD-SC der PO von 5a |
| B6 | 5a führt die Revisionen des ICD-SC im eigenen Git (SM, Definition of Done). Bei 5b liegen Dokumente in SharePoint. | §7 Zulieferer: bearbeitet im Git von 5a, gültig ist nur die freigegebene Revision in unserer Dokumentenablage |
| B7 | Laut ZP §5.2 lernt ein Quereinsteiger beim Konfigurationsmanagement. | §2 Verantwortung: ab März Mitarbeit eines Quereinsteigers, der KM-Vertretung wird |
| B8 | Der PSP hat das Arbeitspaket 140 Konfigurationsmanagement. | §1.2: Bezug auf AP-140 |
| – | Eigene Punkte: Das Präfix „KE“ war nicht genannt. Im Produktbaum fehlte „DOC-“. Die Reihenfolge in §2 passte nicht zur Kapitelfolge. Es hieß „zwei Zahlen“ statt „zwei Kennzahlen“. | Alles korrigiert. Angabe zur KI-Nutzung (Anhang B) um die sprachliche Überarbeitung ergänzt. |

## 3. Hinweise für die anderen 5b-Pläne

- **QM §7 (Sander):** Dort steht noch „welche Qualitätsnachweise sie mitliefert … stimmen wir mit ihr ab“. 5a nennt die Nachweise jetzt konkret (SM §8, PO §8): CI-Bericht, Messprotokoll gegen Referenzdatensätze, ICD-SC-Schnittstellentest mit Fehlerfällen. Die könnte man übernehmen.
- **QM, RM, EP §7:** Alle drei schreiben „liefert die Parallelgruppe 5a bis 15.09.2027“. Passend zu 5a und ZP §7 ginge auch „mit ihrem Release R2 am 15.09.2027“. Das ist optional.
- **EP (Reber, Technische Leitung):** Laut SM §8 lädt 5a die Technische Leitung von 5b zu einem **wöchentlichen Scrum of Scrums** ein (Di, 30 min). Jede zweite Runde soll mit der Schnittstellenrunde von 5b und dem Ingenieurbüro zusammengelegt werden. Im EP kommt keins von beiden vor.

## 4. Gemeinsame Dateien und Form

- **Verzeichnisse nicht mehr gleich:** Im finalen ZP-PDF ist das Begriffsverzeichnis nicht gegendert („Risikoeigner“, „verhindert, dass sich ein Bediener verletzt“, „bei der der Autor“). In `verzeichnisse.tex` und damit in KM, QM, RM und EP ist es gegendert. Die Rollen auf den Deckblättern sind ebenfalls gemischt („Projektleiter:in“ in `kapitel/zp.tex`, „Projektleiter“ im ZP-PDF). Die Gruppe sollte sich auf eine Form einigen, sonst sind die „gemeinsamen“ Verzeichnisse nicht gleich.
- **Änderungshistorie:** Alle fünf 5b-Pläne haben wortgleich dieselben drei Einträge (0.1 am 03.12., 0.9 am 09.12., 1.0 am 13.12.). Das ist so gewollt, sollte aber zum tatsächlichen Ablauf passen.
- **Angabe zur KI-Nutzung uneinheitlich:** PO und SM (5a) haben denselben Hinweis („Claude Opus 5.5 … zur Strukturierung und sprachlichen Überarbeitung“). Der KM-Plan hat Anhang B. Der finale ZP-Plan hat keinen Hinweis. Was in einen Plan gehört, entscheidet jede Person nach ihrer tatsächlichen Nutzung und den Vorgaben der Vorlesung. Wer KI genutzt hat, sollte es angeben.

## 5. Ohne Befund

Diese Punkte stimmen zwischen KM, ZP final, PO und SM überein:

- Meilensteine M0–M5 und Freeze
- CCB alle zwei Wochen am Mittwoch
- ICD-SC ab M1 in BL-1
- Softwareversionen 0.3.0 / 0.8.0 / 0.9.0 / 1.0.0
- Schulung S-04 am 15.01. und 15.03.2027
- Liefertermin der Scanner-Software am 15.09.2027
- Risiko R-06 (verspätete Scanner-Software), das 5a verfolgt
- Nutzung von Jira auf beiden Seiten
