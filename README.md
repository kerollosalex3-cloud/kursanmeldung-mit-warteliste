# Kursanmeldung mit Warteliste

Über das n8n-Formular können Schüler ihre Nachmittagskurse verwalten. Lehrkräfte können die Belegung einsehen und Kurse anlegen. Die Kursnummer entspricht der Zeilen-ID in `kurse`.

[Workflow herunterladen](kursanmeldung.json) · [Checkliste und Testergebnisse](Checkliste.md)

## Anmelden

Name, Kursnummer und Klassenstufe eingeben. Ist ein Platz frei, bestätigt das Formular den Kurs und erhöht die Belegung um eins. Bei einem vollen Kurs zeigt es den Platz auf der Warteliste dieses Kurses an.

Pro Name und Kurs ist nur ein aktiver Eintrag möglich. Groß- und Kleinschreibung und zusätzliche Leerzeichen spielen dabei keine Rolle. Nach einer Abmeldung ist eine erneute Anmeldung möglich.

Der Kurs muss aktiv sein und zur Klassenstufe passen. Anmeldungen sind bis einschließlich zum Anmeldeschluss möglich. Es gilt die Ortszeit in Berlin. Pro Person sind höchstens zwei Kurse erlaubt, Warteplätze zählen mit.

## Abmelden

Name und Kursnummer eingeben. Der Eintrag bleibt mit dem Status `abgemeldet` und dem Abmeldedatum erhalten. Wer nur auf der Warteliste stand, gibt keinen Kursplatz frei.

Bei einem belegten Platz rückt die Person nach, die in diesem Kurs am längsten wartet. Bei gleicher Anmeldezeit entscheidet die kleinere Zeilen-ID. Die Bestätigung nennt die nachgerückte Person. Wartet niemand, sinkt die Belegung um eins.

## Auswertung

- **Kursübersicht** zeigt für jeden Kurs die belegten Plätze, die Gesamtzahl der Plätze und die Auslastung, zum Beispiel `Robotik: 1/2 (50 %)`. Auch Kurse ohne Anmeldungen stehen in der Liste.
- **Wartelisten** zeigt pro Kurs die Namen in der Reihenfolge der Anmeldung. Die erste Person rückt als Nächstes nach. Wenn niemand wartet, erscheint „Alle Wartelisten sind leer.“
- **Meine Kurse** fragt nach dem Namen und zeigt alle aktuellen Kurse dieser Person mit dem Status `angemeldet` oder `warteliste`.

Die Berichte ändern keine Einträge.

## Kurs anlegen

Nach der Passwortprüfung prüft das Formular alle Kursdaten und zeigt Fehler gemeinsam an. Die Platzzahl muss positiv sein, die erste Klassenstufe darf die letzte nicht überschreiten und der Anmeldeschluss darf nicht in der Vergangenheit liegen. Ein neuer Kurs ist aktiv, hat noch keine belegten Plätze und erhält automatisch eine Kursnummer.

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

## Workflow einrichten

1. [kursanmeldung.json](kursanmeldung.json) herunterladen und in das Projekt mit den beiden Tabellen importieren. Der Export ist inaktiv und wurde mit n8n 2.50.20 getestet.
2. Für **Kurs anlegen** ein eigenes Testpasswort einrichten. Solange das rechte Vergleichsfeld im Knoten **Passwort prüfen** leer ist, bleibt diese Funktion gesperrt. Alle anderen Funktionen sind direkt nutzbar.
3. Den Workflow veröffentlichen und die Production URL im Startknoten öffnen.

Mit Node.js lässt sich lokal ein zufälliges Testpasswort mit Prüfwert erzeugen.

```sh
node -e "const c = require('node:crypto'); const p = c.randomBytes(24).toString('base64url'); console.log(p); console.log(c.createHash('sha256').update(p).digest('hex'))"
```

Die erste Zeile ist das Testpasswort für das Formular. Nur die zweite Zeile (SHA-256-Prüfwert) in das rechte Vergleichsfeld von **Passwort prüfen** eintragen. Beide Werte lokal behalten und vor einem öffentlichen Export das Feld wieder leeren.

Für diese Übung erfundene Namen und ein eigenes Testpasswort verwenden. Bei mehrseitigen Formularen speichert n8n Eingaben zwischen den Seiten vorübergehend. Der Workflow ist für den Betrieb ohne gespeicherten Ausführungsverlauf eingerichtet.

Die lokale Testinstanz läuft im regulären Modus mit `N8N_CONCURRENCY_PRODUCTION_LIMIT=1`. Da der Workflow die Tabellen in mehreren Schritten liest und aktualisiert, sollten An- und Abmeldungen nacheinander verarbeitet werden.
