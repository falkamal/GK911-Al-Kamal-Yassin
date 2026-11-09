# Research

# Datenbankanalyse venlab

- Wie heißt die Datenbank?

- Welche Schemas werden erstellt?

- Welche Tabellen existieren?

- Werden Funktionen oder Prozeduren angelegt?

- Werden Daten mit `INSERT` oder `COPY` importiert?

- Werden externe Erweiterungen benötigt?

- Sind Benutzer oder Rollen definiert?

## 1. Allgemeine Informationen

Die Datenbank `venlab` wurde ursprünglich mit PostgreSQL 9.6.9 erstellt und mit pg_dump 17.11 exportiert. 

Sie besteht aus drei Schemas: `venlab`, `backup` und `public`. Das Anwendungsschema `venlab` enthält sechs Tabellen, eine View, zwei Sequenzen und 13 Funktionen.

## 2. Schemas und Tabellen

Das Schema `venlab` enthält die eigentlichen Anwendungsdaten. Dazu gehören:

- **sample:** Speichert Proben mit ID, Zeitstempel, Gewichten und weiteren Informationen.

- **analysis:** Enthält Messwerte und Analyseergebnisse zu den Proben.

- **box:** Verwaltet Boxen mit Kapazität und Typ.

- **boxpos:** Ordnet Proben bestimmten Boxpositionen zu.

- **log:** Speichert Protokolleinträge zu Proben und Analysen.

- **threshold:** Verwaltet minimale und maximale Grenzwerte.

Das Schema `backup` enthält zusätzliche Tabellen für `sample` und `analysis`, die sich teilweise in ihren Attributen von den Anwendungstabellen unterscheiden. Das Schema `public` ist das standardmäßige PostgreSQL-Schema und enthält keine eigenen Tabellen aus dem Backup.

## 3. Relationen

Die Datenbank besitzt fünf Fremdschlüsselbeziehungen:

- Eine Probe kann mehrere Analysen besitzen.

- Eine Probe kann mehreren Boxpositionen zugeordnet sein.

- Eine Box kann mehrere Positionen enthalten.

- Eine Analyse kann mehrere Logeinträge besitzen.

- Eine Probe kann mehrere Logeinträge besitzen.

Die Tabelle `sample` bildet dabei den zentralen Bestandteil des Datenbankmodells. Die Fremdschlüssel gewährleisten die referenzielle Integrität.

## 4. Funktionen

Insgesamt enthält die Datenbank 13 Funktionen:

- Fünf Funktionen finden geänderte Datensätze anhand des Zeitstempels `2000-01-01 00:00:00`.

- Fünf Funktionen ermitteln noch nicht exportierte Datensätze anhand von `date_exported IS NULL`.

- Eine Funktion findet unplausible Analysen, bei denen der Eingangszeitpunkt fehlt, aber ein Ausgangszeitpunkt vorhanden ist.

- Zwei Varianten von `get_box_positions()` ermitteln die Boxposition einer Probe.

Die Funktionen unterstützen somit insbesondere die Erkennung geänderter, nicht exportierter und unplausibler Datensätze.

## 5. Weitere Datenbankobjekte

Die View `sample_boxpos` zeigt Proben zusammen mit ihren berechneten Boxpositionen an.

Zwei Sequenzen erzeugen automatisch IDs für Analysen und Logeinträge.

Zusätzlich existieren sechs B-Tree-Indizes, die bestimmte Datenbankabfragen beschleunigen.

## 6. Trigger und Prozeduren

Im Backup wurden keine Trigger oder Prozeduren gefunden. Stattdessen wird die Datenbanklogik über gespeicherte Funktionen umgesetzt.

## 7. Erkenntnisse

Die Datenbank dient zur Verwaltung von Proben, deren Analyseergebnissen und ihrer Zuordnung zu Boxen. Ergänzend werden Logeinträge und Grenzwerte gespeichert.

Die Funktionen deuten auf einen Export- und Synchronisationsprozess hin, bei dem Änderungen und noch nicht exportierte Datensätze erkannt werden.

Für die Wiederherstellung müssen neben `restore.sql` auch die zugehörigen externen `.dat`-Dateien eingebunden werden, da diese die eigentlichen Datensätze enthalten.
