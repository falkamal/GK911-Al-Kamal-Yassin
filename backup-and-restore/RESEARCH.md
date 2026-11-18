# Datenbankanalyse – Backup and Restore

## 1. Allgemeine Datenbankinformationen

Die wiederhergestellte Datenbank heißt `venlab`.

Für die Wiederherstellung wurde PostgreSQL 17 verwendet. Die ursprüngliche Datenbank wurde laut SQL-Dump mit PostgreSQL 9.6.9 erstellt. Der Dump wurde mit `pg_dump` Version 17.11 erzeugt.

Die Datenbank wurde mithilfe von Docker Compose gestartet und anschließend über Adminer untersucht.

## 2. Datenbankschemas

Die Datenbank enthält folgende sechs Schemas:

| Schema               | Beschreibung                                                             |
| -------------------- | ------------------------------------------------------------------------ |
| `public`             | Standard-Schema von PostgreSQL                                           |
| `venlab`             | Enthält die eigentlichen Anwendungstabellen und eine View                |
| `backup`             | Enthält zusätzliche Sicherungstabellen                                   |
| `information_schema` | Enthält Informationen über die Datenbankstruktur                         |
| `pg_catalog`         | Enthält interne PostgreSQL-Systeminformationen                           |
| `pg_toast`           | Wird intern von PostgreSQL zur Speicherung größerer Datenwerte verwendet |

Für die Analyse sind hauptsächlich die Schemas `venlab` und `backup` relevant.

## 3. Tabellen und Views

In der Datenbank wurden insgesamt acht Tabellen und eine View identifiziert.

### 3.1 Tabellen im Schema venlab

| Tabelle / View  | Beschreibung                                                   |
| --------------- | -------------------------------------------------------------- |
| `analysis`      | Speichert Analyseinformationen                                 |
| `box`           | Enthält Informationen über Boxen                               |
| `boxpos`        | Speichert Positionen von Boxen                                 |
| `log`           | Enthält Protokoll- bzw. Logeinträge                            |
| `sample`        | Speichert Informationen über Samples                           |
| `threshold`     | Enthält Grenzwerte                                             |
| `sample_boxpos` | View zur Darstellung von Sample- und Boxpositionsinformationen |

### 3.2 Tabellen im Schema backup

| Tabelle    | Beschreibung                    |
| ---------- | ------------------------------- |
| `analysis` | Gesicherte Analyseinformationen |
| `sample`   | Gesicherte Sampleinformationen  |

Die Tabellen im Schema `backup` sind zusätzliche Sicherungstabellen und von den Anwendungstabellen im Schema `venlab` zu unterscheiden.

## 4. Datensatzanzahl

Aus den COPY-Anweisungen des SQL-Dumps ergeben sich folgende Datensatzanzahlen:

| Tabelle            | Datensätze |
| ------------------ | ---------- |
| `venlab.analysis`  | 1.340      |
| `venlab.box`       | 61         |
| `venlab.boxpos`    | 2.008      |
| `venlab.log`       | 9.819      |
| `venlab.sample`    | 688        |
| `venlab.threshold` | 11         |
| `backup.analysis`  | 836        |
| `backup.sample`    | 476        |

Die Datensatzanzahlen von `venlab.analysis` und `venlab.sample` wurden zusätzlich direkt mit SQL-Abfragen überprüft.

## 5. Spalten und Datentypen

Die Spalten wurden mithilfe von `information_schema.columns` untersucht. Dabei wurden die Spaltennamen, Datentypen, NULL-Eigenschaften und Standardwerte ermittelt.

### 5.1 Tabelle analysis

| Spalte          | Datentyp                    | NULL erlaubt |
| --------------- | --------------------------- | ------------ |
| `a_id`          | bigint                      | Nein         |
| `s_id`          | character varying           | Ja           |
| `s_stamp`       | timestamp with time zone    | Ja           |
| `pol`           | numeric                     | Ja           |
| `nat`           | numeric                     | Ja           |
| `kal`           | numeric                     | Ja           |
| `an`            | numeric                     | Ja           |
| `glu`           | numeric                     | Ja           |
| `dry`           | numeric                     | Ja           |
| `date_in`       | timestamp without time zone | Ja           |
| `date_out`      | timestamp without time zone | Ja           |
| `weight_mea`    | numeric                     | Ja           |
| `weight_nrm`    | numeric                     | Ja           |
| `weight_cur`    | numeric                     | Ja           |
| `weight_dif`    | numeric                     | Ja           |
| `density`       | numeric                     | Ja           |
| `a_flags`       | character varying           | Ja           |
| `lane`          | integer                     | Ja           |
| `comment`       | character varying           | Ja           |
| `date_exported` | timestamp without time zone | Ja           |

### 5.2 Tabelle box

| Spalte          | Datentyp                    | NULL erlaubt |
| --------------- | --------------------------- | ------------ |
| `b_id`          | bigint                      | Nein         |
| `name`          | character varying           | Ja           |
| `num_max`       | integer                     | Ja           |
| `type`          | integer                     | Ja           |
| `comment`       | character varying           | Ja           |
| `date_exported` | timestamp without time zone | Ja           |

### 5.3 Tabelle boxpos

| Spalte          | Datentyp                    | NULL erlaubt |
| --------------- | --------------------------- | ------------ |
| `b_id`          | character varying           | Nein         |
| `bpos_id`       | integer                     | Nein         |
| `s_id`          | character varying           | Ja           |
| `s_stamp`       | timestamp with time zone    | Ja           |
| `date_exported` | timestamp without time zone | Ja           |

### 5.4 Tabelle log

| Spalte          | Datentyp                    | NULL erlaubt |
| --------------- | --------------------------- | ------------ |
| `log_id`        | bigint                      | Nein         |
| `date_created`  | timestamp without time zone | Ja           |
| `level`         | character varying           | Ja           |
| `info`          | character varying           | Ja           |
| `s_id`          | character varying           | Ja           |
| `s_stamp`       | timestamp with time zone    | Ja           |
| `a_id`          | bigint                      | Ja           |
| `date_exported` | timestamp without time zone | Ja           |

### 5.5 Tabelle sample

| Spalte          | Datentyp                    | NULL erlaubt |
| --------------- | --------------------------- | ------------ |
| `s_id`          | character varying           | Nein         |
| `s_stamp`       | timestamp with time zone    | Nein         |
| `name`          | character varying           | Ja           |
| `weight_net`    | numeric                     | Ja           |
| `weight_bru`    | numeric                     | Ja           |
| `weight_tar`    | numeric                     | Ja           |
| `quantity`      | integer                     | Ja           |
| `distance`      | numeric                     | Ja           |
| `date_crumbled` | timestamp without time zone | Ja           |
| `s_flags`       | character varying           | Ja           |
| `lane`          | integer                     | Ja           |
| `comment`       | character varying           | Ja           |
| `date_exported` | timestamp without time zone | Ja           |

### 5.6 Tabelle threshold

| Spalte         | Datentyp                    | NULL erlaubt |
| -------------- | --------------------------- | ------------ |
| `th_id`        | character varying           | Nein         |
| `value_min`    | numeric                     | Ja           |
| `value_max`    | numeric                     | Ja           |
| `date_changed` | timestamp without time zone | Ja           |

### 5.7 View sample_boxpos

Die View `sample_boxpos` enthält folgende Spalten:

| Spalte    | Datentyp                 |
| --------- | ------------------------ |
| `s_id`    | character varying        |
| `s_stamp` | timestamp with time zone |
| `boxpos`  | character varying        |

## 6. Primärschlüssel

Im SQL-Dump wurden folgende Primärschlüssel definiert:

| Tabelle     | Primärschlüssel   |
| ----------- | ----------------- |
| `analysis`  | `a_id`            |
| `box`       | `b_id`            |
| `boxpos`    | `bpos_id`, `b_id` |
| `log`       | `log_id`          |
| `sample`    | `s_id`, `s_stamp` |
| `threshold` | `th_id`           |

Bei `boxpos` und `sample` handelt es sich um zusammengesetzte Primärschlüssel. Das bedeutet, dass mehrere Spalten gemeinsam einen Datensatz eindeutig identifizieren.

## 7. Fremdschlüssel und Beziehungen

Die Fremdschlüssel wurden mithilfe einer SQL-Abfrage über die PostgreSQL-Systeminformationen untersucht.

Folgende Beziehungen wurden identifiziert:

| Tabelle    | Spalte(n)         | Referenzierte Tabelle | Referenzierte Spalte(n) |
| ---------- | ----------------- | --------------------- | ----------------------- |
| `analysis` | `s_id`, `s_stamp` | `sample`              | `s_id`, `s_stamp`       |
| `boxpos`   | `b_id`            | `box`                 | `b_id`                  |
| `boxpos`   | `s_id`, `s_stamp` | `sample`              | `s_id`, `s_stamp`       |
| `log`      | `a_id`            | `analysis`            | `a_id`                  |
| `log`      | `s_id`, `s_stamp` | `sample`              | `s_id`, `s_stamp`       |

Die Beziehungen zeigen, dass mehrere Tabellen miteinander verbunden sind.

Beispielsweise verweist `analysis` auf einen bestimmten Datensatz in `sample`. Auch `log` ist sowohl mit `analysis` als auch mit `sample` verbunden.

## 8. Funktionen

Im Schema `venlab` wurden insgesamt 13 Funktionen identifiziert. Davon gibt es elf unterschiedliche Funktionsnamen. Die Funktion `get_box_positions` existiert in zwei Varianten mit unterschiedlichen Zeitstempel-Datentypen.

### 8.1 Funktionen für geänderte Datensätze

Folgende Funktionen suchen nach geänderten Datensätzen:

- `find_all_modified_analysis()`

- `find_all_modified_box()`

- `find_all_modified_boxpos()`

- `find_all_modified_log()`

- `find_all_modified_sample()`

Diese Funktionen liefern Datensätze zurück, bei denen `date_exported` den Zeitstempel `2000-01-01 00:00:00` besitzt.

### 8.2 Funktionen für nicht exportierte Datensätze

Folgende Funktionen suchen nach noch nicht exportierten Datensätzen:

- `find_all_not_exported_analysis()`

- `find_all_not_exported_box()`

- `find_all_not_exported_boxpos()`

- `find_all_not_exported_log()`

- `find_all_not_exported_sample()`

Diese Funktionen überprüfen, ob die Spalte `date_exported` den Wert `NULL` enthält.

### 8.3 Funktion für nicht plausible Analysen

`find_all_not_plausible_analysis()`

Diese Funktion sucht nach Analyse-Datensätzen, bei denen:

- `date_in` den Wert `NULL` hat.

- `date_out` nicht `NULL` ist.

- `date_exported` entweder `NULL` oder der Zeitstempel `2000-01-01 00:00:00` ist.

Damit können bestimmte unplausible Analyse-Datensätze gefunden werden.

### 8.4 Funktionen für Boxpositionen

Es gibt zwei Varianten der Funktion `get_box_positions`:

- `get_box_positions(varchar, timestamp)`

- `get_box_positions(varchar, timestamptz)`

Beide Varianten liefern einen Wert vom Datentyp `character varying` zurück.

Die Funktionen suchen anhand einer Sample-ID und eines Zeitstempels nach den zugehörigen Boxpositionen in der Tabelle `boxpos`.

Je nach Anzahl der gefundenen Positionen wird ein unterschiedlicher Rückgabewert erzeugt:

- Bei mehreren Positionen werden die Informationen mit `|` verbunden.

- Bei genau einer Position werden die Informationen mit `/` verbunden.

- Wenn keine Position gefunden wird, wird ein leerer String zurückgegeben.

## 9. View

In der Datenbank existiert eine View namens `sample_boxpos`.

Eine View ist eine virtuelle Tabelle, die auf einer SQL-Abfrage basiert. Sie speichert normalerweise nicht selbst die Datensätze, sondern stellt Informationen aus anderen Tabellen dar.

Die View `sample_boxpos` verwendet Informationen aus `sample` und die Funktion `get_box_positions`, um zugehörige Boxpositionsinformationen darzustellen.

## 10. Zusammenfassung

Die Datenbank `venlab` enthält mehrere miteinander verbundene Tabellen zur Speicherung von Samples, Analysen, Boxen, Boxpositionen, Logs und Grenzwerten.

Die Beziehungen zwischen den Tabellen werden durch Primär- und Fremdschlüssel definiert. Zusätzlich existieren mehrere Funktionen zur Suche nach geänderten, nicht exportierten oder nicht plausiblen Datensätzen.

Die Datenbank wurde erfolgreich in einer Docker-basierten PostgreSQL-Umgebung wiederhergestellt und mithilfe von Adminer untersucht.

Die Datenbankstruktur wurde anhand der PostgreSQL-Systeminformationen und der SQL-Funktionsdefinitionen analysiert.
