# Konfiguration (config.toml)

**Version: 1.1.0**

Die Konfiguration erfolgt in einer TOML-Datei (Vorlage: `config.example.toml`). Alle Pfadangaben (`state_path`, `log_file`) sind relativ zum Speicherort der `config.toml`.

## `[mysql]` – Sage-Datenbank

| Option | Bedeutung |
|---|---|
| `host` | MySQL-Host (z. B. `127.0.0.1`) |
| `port` | MySQL-Port (Standard 3306) |
| `user` | MySQL-Benutzer (empfohlen: ReadOnly) |
| `password` | MySQL-Passwort |
| `database` | Sage-50-Datenbankname |
| `charset` | Zeichensatz (Standard `utf8mb4`) |

### `[mysql.mapping]` – Spaltenzuordnung

Leere Werte = automatische Erkennung (siehe `--discover`). Abweichende Sage-Spaltennamen hier eintragen:

`account_number_column`, `name_column`, `department_column`, `name2_column`, `street_column`, `zip_column`, `city_column`, `country_column`, `phone_column`, `fax_column`, `email_column`, `website_column`, `bank_column`, `account_holder_column`, `iban_column`, `bic_column`, `notes_column`, `department2_column`, `customer_table`

Siehe auch [[Feld-Mapping]].

## `[graph]` – Microsoft Graph / Azure AD

| Option | Bedeutung |
|---|---|
| `tenant_id` | Azure-Tenant-ID |
| `client_id` | App-Registrierungs-ID (Client) |
| `client_secret` | Geheimer Clientschlüssel (**Value**, nicht die Secret-ID) |

Authentifizierung per Client-Credentials-Flow (App-Permissions, kein User-Login).

## `[sync]` – Synchronisation

| Option | Bedeutung |
|---|---|
| `target_mail` | Ziel-Postfach (UPN), dessen Kontaktordner befüllt wird |
| `interval_minutes` | Sync-Intervall im Dauerbetrieb (Standard 60) |
| `state_path` | Datei für lokalen Zustand (`state.db`) |
| `log_file` | Logfile im Dienstbetrieb; leer = nur Konsole/Eventlog |

## `[contacts]` – Outlook-Kontakte

| Option | Bedeutung |
|---|---|
| `folder_name` | Ziel-Kontaktordner im Outlook-Konto (wird bei Bedarf angelegt) |
| `keep_without_email` | `true` = Kunden ohne E-Mail trotzdem übertragen (Sage-Adressen haben oft keine E-Mail) |
| `delete_missing` | `true` = in Sage gelöschte Kunden auch in Outlook löschen |
| `with_postal_address` | `true` = Firmenanschrift als Geschäftsadresse übernehmen |

## Sicherheitshinweise

- `config.toml` enthält Zugangsdaten – Dateiberechtigungen einschränken (nur Dienst-Account), **nicht committen** (steht in `.gitignore`)
- Für MySQL einen dedizierten ReadOnly-User verwenden: `GRANT SELECT ON sage50.* TO 'sage_readonly'@'...';`
- Azure-Secret regelmäßig rotieren; nur die benötigten Graph-Berechtigungen vergeben
