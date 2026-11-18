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

# 
