# GK911 – Backup and Restore PostgreSQL

## 1. Projektbeschreibung

In dieser Übung wird eine bestehende PostgreSQL-Datenbank mithilfe von Docker Compose wiederhergestellt. Die Datenbank wird in einem Docker-Container betrieben. Die Zugangsdaten werden über eine `.env`-Datei verwaltet.

## 2. Voraussetzungen

- Docker Desktop

- Docker Compose

- PostgreSQL-Backup (`restore.sql` und zugehörige `.dat`-Dateien)

- PowerShell oder eine andere Shell

## 3. Projekt starten

Zuerst muss Docker Desktop gestartet werden.

Anschließend im Projektverzeichnis folgenden Befehl ausführen:

```
docker compose up -d
```

Dadurch werden die benötigten Container im Hintergrund gestartet.

Den Status der Container kann man mit folgendem Befehl überprüfen:

```
docker compose ps
```

## 4. Backup wiederherstellen

Die Backup-Dateien werden über ein Volume in den PostgreSQL-Container eingebunden.

Vor dem Restore kann überprüft werden, ob die Dateien im Container vorhanden sind:

```
docker compose exec db ls -la /backup
```

Anschließend wird das SQL-Skript ausgeführt:

```
docker compose exec -T db psql -v ON_ERROR_STOP=1 -U admin -d backupdb -f /backup/restore.sql
```

Die Option `-v ON_ERROR_STOP=1` sorgt dafür, dass die Ausführung bei einem SQL-Fehler abgebrochen wird.

# 5.Datenbank überprüfen

Nach erfolgreichem Restore kann eine Verbindung zur Datenbank hergestellt werden:

```
docker compose exec db psql -U admin -d venlab
```

Innerhalb der PostgreSQL-Shell können folgende SQL-Kommandos verwendet werden:

| Kommando                              | Beschreibung                             |
| ------------------------------------- | ---------------------------------------- |
| `\l`                                  | Alle Datenbanken anzeigen                |
| `\dn`                                 | Alle Schemas anzeigen                    |
| `\dt venlab.*`                        | Tabellen des Schemas venlab anzeigen     |
| `\dv venlab.*`                        | Views anzeigen                           |
| `\df venlab.*`                        | Funktionen anzeigen                      |
| `\d+ venlab.sample`                   | Struktur einer Tabelle anzeigen          |
| `SELECT COUNT(*) FROM venlab.sample;` | Anzahl der Datensätze in sample anzeigen |
| `\q`                                  | PostgreSQL-Shell verlassen               |

## 6. Container verwalten

| Kommando                      | Beschreibung                                 |
| ----------------------------- | -------------------------------------------- |
| `docker compose up -d`        | Container im Hintergrund starten             |
| `docker compose ps`           | Status der Container anzeigen                |
| `docker compose logs db`      | Datenbank-Logs anzeigen                      |
| `docker compose logs -f db`   | Datenbank-Logs live verfolgen                |
| `docker compose exec db bash` | Shell im Datenbankcontainer öffnen           |
| `docker compose down`         | Container und Netzwerk stoppen und entfernen |
| `docker compose down -v`      | Zusätzlich die persistenten Volumes löschen  |

**Achtung:** `docker compose down -v` löscht auch die gespeicherten PostgreSQL-Daten. Daher nur verwenden, wenn die Datenbank bewusst zurückgesetzt werden soll.

## 7. Verwendete Kommandos und Dokumentationen

- [Docker Compose – CLI Reference](https://docs.docker.com/reference/cli/docker/compose/) – Übersicht der Docker-Compose-Kommandos.

- [docker compose up](https://docs.docker.com/reference/cli/docker/compose/up/) – Container erstellen und starten.

- [docker compose exec](https://docs.docker.com/reference/cli/docker/compose/exec/) – Kommandos innerhalb eines Containers ausführen.

- [docker compose logs](https://docs.docker.com/reference/cli/docker/compose/logs/) – Container-Logs anzeigen.

- [docker compose down](https://docs.docker.com/reference/cli/docker/compose/down/) – Container und Netzwerke entfernen.

- [PostgreSQL – psql](https://www.postgresql.org/docs/current/app-psql.html) – Dokumentation des PostgreSQL-Kommandozeilenwerkzeugs.

- [PostgreSQL – SQL Commands](https://www.postgresql.org/docs/current/sql-commands.html) – Übersicht der PostgreSQL-SQL-Kommandos.

## 8. Verwendete Technologien

- Docker und Docker Compose

- PostgreSQL 17

- PowerShell

- SQL / psql
