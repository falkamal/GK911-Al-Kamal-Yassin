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

### 
