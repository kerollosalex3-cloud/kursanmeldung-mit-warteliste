# Kursanmeldung mit Warteliste

Das n8n-Formular führt je nach Auswahl zur Anmeldung, Abmeldung oder Auswertung der Nachmittagskurse. Die Kursnummer entspricht der Zeilen-ID in `kurse`.

Die Vorschau zeigt die Eingabeseiten und liest die Kursliste. Sie speichert noch keine Anmeldungen und erstellt keine Berichte.

## Tabellen einrichten

Beide Data Tables gehören in dasselbe n8n-Projekt wie der Workflow.

1. Die Datei `kurse-start.csv` aus den Kursunterlagen als Tabelle `kurse` importieren. Die erste Zeile enthält die Spaltennamen. Für `min_klasse`, `max_klasse`, `max_plaetze` und `belegt` den Typ Number verwenden, für `anmeldeschluss` Date und für `aktiv` Boolean.
2. Eine leere Tabelle `anmeldungen` anlegen. n8n ergänzt `id`, `createdAt` und `updatedAt` automatisch.

| Spalte in `anmeldungen` | Typ | Inhalt |
| --- | --- | --- |
| `schueler` | String | Name |
| `kurs_id` | Number | ID aus `kurse` |
| `status` | String | `angemeldet`, `warteliste` oder `abgemeldet` |
| `klasse` | Number | Klassenstufe |
| `abgemeldet_am` | Date | Bleibt bis zur Abmeldung leer |

## Formular öffnen

`kursanmeldung.json` in n8n importieren, den Workflow veröffentlichen und die Production URL im Startknoten öffnen.
