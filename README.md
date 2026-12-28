# Kursanmeldung mit Warteliste

Das n8n-Formular führt je nach Auswahl zur Anmeldung, Abmeldung oder Auswertung der Nachmittagskurse. Die Kursnummer entspricht der Zeilen-ID in `kurse`.

## Anmelden

Name, Kursnummer und Klassenstufe eingeben. Ist ein Platz frei, bestätigt das Formular den Kurs und erhöht die Belegung um eins. Bei einem vollen Kurs zeigt es den Platz auf der Warteliste dieses Kurses an.

Pro Name und Kurs ist nur ein aktiver Eintrag möglich. Groß- und Kleinschreibung und zusätzliche Leerzeichen spielen dabei keine Rolle. Nach einer Abmeldung ist eine erneute Anmeldung möglich.

## Abmelden

Name und Kursnummer eingeben. Der Eintrag bleibt mit dem Status `abgemeldet` und dem Abmeldedatum erhalten. Wer nur auf der Warteliste stand, gibt keinen Kursplatz frei.

Bei einem belegten Platz rückt die Person nach, die in diesem Kurs am längsten wartet. Bei gleicher Anmeldezeit entscheidet die kleinere Zeilen-ID. Die Bestätigung nennt die nachgerückte Person. Wartet niemand, sinkt die Belegung um eins.

Die Auswertung zeigt bisher nur die Auswahl der Berichte.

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

`kursanmeldung.json` in n8n importieren, den Workflow veröffentlichen und die Production URL im Startknoten öffnen. Die Kursnummern stehen auf der zweiten Seite des Formulars.

Die lokale Testinstanz läuft im regulären Modus mit `N8N_CONCURRENCY_PRODUCTION_LIMIT=1`. Da der Workflow die Tabellen in mehreren Schritten liest und aktualisiert, sollten An- und Abmeldungen nacheinander verarbeitet werden.
