# Fehlerbehebung

**Version: 1.1.0**

## MySQL-Verbindung schlägt fehl

- Host/Port/User/Passwort in `[mysql]` prüfen; Test: `python -m sage_sync config.toml --discover`
- Firewall des MySQL-Servers: Port 3306 für den MS-Server freigeben
- Sage-MySQL läuft ggf. nur im lokalen Netz / mit Bindung an `127.0.0.1` – dann Host entsprechend setzen
- Benutzerrechte: es genügt `SELECT` auf der Sage-Datenbank

## `--discover` findet Tabelle/Spalten nicht

Sage 50 speichert Daten je nach Installation in unterschiedlichen Schemata. Die automatische Erkennung deckt gängige deutsche/englische Tabellen- und Spaltennamen ab (kunden/kunde/customer/adressen etc.). Falls Felder leer bleiben:

1. Mit `--discover` die erkannte Struktur anzeigen
2. Abweichende Spaltennamen in `config.toml` unter `[mysql.mapping]` explizit eintragen (siehe [[Konfiguration]], [[Feld-Mapping]])

## Graph-API: 401/403 (Authentifizierung)

- `tenant_id`, `client_id`, `client_secret` in `[graph]` prüfen; beim Secret den **Value** verwenden, nicht die Secret-ID
- App-Registrierung: **Admin consent** für die Berechtigungen erteilt?
- Benötigte Application-Permissions: `Contacts.ReadWrite`, ggf. `User.Read.All`
- Secret abgelaufen? In Azure neue Secrets anlegen und rotieren

## Graph-API: 429 (Throttling)

Bei sehr vielen Kunden kann Graph throtteln. Der Sync ist idempotent – der nächste Lauf (bzw. das nächste Intervall im Dienstbetrieb) holt die Restmenge nach. Bei großen Beständen `interval_minutes` nicht zu klein wählen.

## Zielordner wird nicht befüllt

- `target_mail` muss das echte Postfach (UPN) sein, dessen Kontakte synchronisiert werden sollen
- `folder_name` prüfen (Standard „Sage Kontakte") – der Ordner wird beim ersten Lauf angelegt
- Kunden ohne E-Mail werden nur bei `keep_without_email = true` übertragen
- Erst mit `--dry-run` prüfen, was der Sync tun würde

## Kontakte verschwinden nicht, obwohl in Sage gelöscht

- `delete_missing = true` gesetzt?
- Löschung betrifft nur vom Sync verwaltete Kontakte (externer Schlüssel `SAGE:<KundenNr>`); manuell erstellte Kontakte bleiben erhalten

## state.db / Logfile

- `state_path` und `log_file` sind relativ zur `config.toml`
- Der Dienst-Account (Variante B: pywin32) braucht Schreibrechte auf beide Dateien
- `state.db` löschen = voller Neuabgleich (alle Kunden werden neu angelegt/aktualisiert, Bestehende erkannt über externen Schlüssel)

## Dienst startet nicht / stürzt ab

- Variante A (NSSM): `AppStdout`/`AppStderr` zeigen Python-Fehlermeldungen
- Erst manuell testen: `python -m sage_sync.service --config config.toml --once`
- Variante B: `SAGE_SYNC_CONFIG` muss auf die `config.toml` zeigen; pythonservice.exe registriert?

## Tests ausführen

```bash
python -m unittest discover -s tests
```

Ergebnisse der letzten Testläufe: siehe [[Testdokumentation]].
