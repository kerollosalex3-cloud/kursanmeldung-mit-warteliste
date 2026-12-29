# Kursanmeldung mit Warteliste

**Test vom 29.12.2026** · n8n 2.50.20 · [Workflow](kursanmeldung.json) · [Einrichtung](README.md#workflow-einrichten)

Die Tests liefen über die Production URL des veröffentlichten Formulars auf einer lokalen n8n-Instanz. Die vier Testreihen verwendeten getrennte Kopien der drei Startkurse und jeweils eine leere Tabelle `anmeldungen`.

| Testreihe | Erfolgreiche Ausführungen |
| --- | ---: |
| Anmeldung, Warteliste, Abmeldung und Berichte | 30 |
| Kursanlage, Anmelderegeln und persönliche Kursliste | 26 |
| Gesperrte Kursanlage, Klassen, Frist und Kursstatus | 7 |
| Ungültige Aktion, unbekannter Bericht, leerer Name und Klasse 0 | 4 |
| **Gesamt** | **67** |

## Einrichtung und Ausführung

- [x] **A01** Den Export importiert, veröffentlicht und das Formular aufgerufen.
- [x] **A02** Anmelden, Abmelden, Kurs anlegen und alle drei Auswertungen außerhalb des Editors durchgespielt.
- [x] **A03** Alle Testläufe endeten in n8n mit dem Status `success`, auch bei abgelehnten Anfragen.
- [x] **A04** Jede Abschlussseite zeigte ein Ergebnis. Bei Fehlern nannten Überschrift und Meldung den Vorgang und den Grund.
- [x] **A05** Die Knotennamen beschreiben ihren jeweiligen Schritt, etwa „Ältesten Warteplatz finden“.
- [x] **A06** Je eine Notiz erklärt die vier Zweige des Startformulars.
- [x] **A07** Die neun Code-Knoten haben jeweils eine Aufgabe. So sind die Prüfung auf Doppelanmeldung und die Platzvergabe getrennt.
- [x] **A08** Alle Tabellenzugriffe verwenden die Namen `kurse` oder `anmeldungen`.
- [x] **A09** `kurs_id`, `max_plaetze` und `belegt` haben in den Tabellen den Typ Number.
- [x] **A10** Nur `abgemeldet_am` blieb bei aktiven Einträgen leer. Alle vier Abmeldungen im Pflichtlauf hatten ein Datum.
- [x] **A11** Für den Test wurden erfundene Namen verwendet.
- [x] **A12** Die Datei [kursanmeldung.json](kursanmeldung.json) enthält einen Workflow. Die 59 Knoten, ihre Verbindungen und die Einstellungen wurden vor und nach dem Import abgeglichen.
- [x] **A13** Die angemeldeten Personen wurden je Kurs von Hand nachgezählt und mit `belegt` verglichen.

### Stand nach dem Pflichtlauf

| Kurs | Angemeldete Personen | Gezählt | Belegt / Plätze | Warteliste |
| --- | --- | ---: | ---: | --- |
| Robotik | Cem, Ada | 2 | 2 / 2 | leer |
| Theater | keine | 0 | 0 / 12 | leer |
| Schach | Eda, Finn, Gio, Hana, Ivo, Jule | 6 | 6 / 6 | leer |

Von den zwölf Zeilen blieben acht aktiv. Die früheren Einträge von Ada, Ben, Dina und Kai blieben als Abmeldungen erhalten.

## Anmelden und warten

- [x] **1a** Ada und Ben belegten nacheinander den ersten und zweiten Platz in Robotik.
- [x] **1b** Die Bestätigung nannte den Kurs Robotik.
- [x] **1c** Für Kurs 912 meldete das Formular, dass es den Kurs nicht gibt. Beide Tabellen blieben unverändert.
- [x] **2a** Cem und Dina kamen auf die Warteliste. Robotik blieb bei zwei belegten Plätzen.
- [x] **2b** Cem sah Platz 1, Dina Platz 2 und beide den Hinweis auf den vollen Kurs.
- [x] **3a** Das Formular lehnte sowohl Adas zweite Anmeldung als auch Cems zweiten Wartelistenplatz ab.
- [x] **3b** Beide Versuche änderten weder die Zeilenzahl noch die Belegung.
- [x] **3c** Nach der Abmeldung konnte sich Ada wieder anmelden. Sie erhielt einen neuen Eintrag.

## Abmelden und nachrücken

- [x] **4a** Adas ursprünglicher Eintrag wechselte zu `abgemeldet`.
- [x] **4b** Bei Adas zweiter Abmeldung und beim unbekannten Namen Noa erschien „Nichts gefunden“. Die Daten blieben gleich.
- [x] **5a** Kai wartete schon länger auf Schach, blieb aber bei der Platzvergabe in Robotik auf seiner Liste.
- [x] **5b** Cem wartete vor Dina und erhielt Adas Platz.
- [x] **5c** Cems bisherige Zeile wechselte zu `angemeldet`.
- [x] **5d** Robotik blieb mit 2 von 2 Plätzen voll.
- [x] **5e** Auf der Bestätigungsseite stand, dass Cem für Ada nachgerückt ist.
- [x] **6a** Als Ben ging, wartete niemand mehr auf Robotik. Die Belegung sank auf 1 von 2.
- [x] **6b** Dinas Rückzug von der Warteliste hatte zuvor keinen Platz freigegeben.
- [x] **6c** Ben sah die Bestätigung über den freien Platz, Dina die über ihre Entfernung von der Warteliste.

## Auswertungen

- [x] **7a** Nach Bens Abmeldung zeigte die Übersicht Robotik mit 1/2 (50 %) und Schach mit 6/6 (100 %).
- [x] **7b** Theater erschien auch ohne Anmeldungen mit 0/12 (0 %).
- [x] **8a** Vor Adas Abmeldung standen bei Robotik zuerst Cem, dann Dina. Bei Schach stand Kai.
- [x] **8b** Der erste Name bei Robotik stimmte mit der Person überein, die anschließend nachrückte.
- [x] **8c** Am Anfang und nach Kais Rückzug erschien „Alle Wartelisten sind leer.“

## Zusätzliche Funktionen

Für den Test der Kursanlage wurde der Prüfwert nur in der Testkopie gesetzt. Im Export bleibt das Feld leer.

- [x] **9a** Bei falschem Passwort erschien „Kein Zugriff“, selbst bei fehlerhaften Kursdaten. Es entstand kein Kurs.
- [x] **9b** Das Formular meldete eine negative Platzzahl, vertauschte Klassengrenzen und eine abgelaufene Frist zusammen in drei Sätzen. Auch null Plätze wurden abgelehnt.
- [x] **9c** Töpfern und Tanzen starteten mit null belegten Plätzen. Die Bestätigung zeigte jeweils Kursname und Nummer.
- [x] **10a** Bei einer zu niedrigen oder zu hohen Klasse erschien der gültige Klassenbereich des Kurses.
- [x] **10b** Die Anmeldung für Töpfern war am letzten Tag möglich. Bei Schach wurde eine bereits abgelaufene Frist erkannt.
- [x] **10c** Beim inaktiven Theaterkurs erklärte das Formular, dass der Kurs nicht aktiv ist.
- [x] **10d** Eli hatte einen Warteplatz und einen festen Platz. Die dritte Anmeldung scheiterte am Limit. Nach der Abmeldung von Tanzen war wieder eine Anmeldung möglich.
- [x] **10e** Bei jeder Ablehnung wurden der Grund und der unveränderte Tabellenstand geprüft.
- [x] **11a** „Meine Kurse“ zeigte für Eli den Warteplatz in Töpfern und die Anmeldung für Tanzen.
- [x] **11b** Nach der Abmeldung verschwand Tanzen aus der Liste.
- [x] **11c** Ohne aktive Einträge erschien „Du hast keine aktiven Anmeldungen.“
