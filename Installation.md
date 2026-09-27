# Installation

**Version: 1.1.0**

## Voraussetzungen

- Windows Server (oder Windows 10/11) mit **Python 3.10+**
- Lesezugriff auf die Sage-50-MySQL-Datenbank (empfohlen: eigener ReadOnly-User)
- Ein Microsoft-365-/Outlook.com-Konto als Sync-Ziel
- Eine Azure-App-Registrierung mit Client-Credentials (siehe unten)

## 1. Azure-App registrieren (einmalig)

1. [portal.azure.com](https://portal.azure.com) → **App registrations** → **New registration**
2. Name z. B. `sage-outlook-sync`, Konto-Typ „Accounts in this organizational directory only"
3. **Certificates & secrets** → neuen **Client secret** anlegen, **Wert** kopieren
4. **API permissions** → **Microsoft Graph** → **Application permissions**:
   - `Contacts.ReadWrite`
   - ggf. `User.Read.All` (zum Auffinden des Zielbenutzers)
5. **Admin consent** erteilen (Button auf der Berechtigungsseite)

## 2. Python-Umgebung einrichten

```powershell
cd C:\Pfad\zu\sage-outlook-sync
pip install -r requirements.txt
```

`requirements.txt` enthält: `mysql-connector-python`, `msal`, `tomli` (für Python < 3.11).

## 3. Konfiguration anlegen

```powershell
copy config.example.toml config.toml
notepad config.toml
```

Ausfüllen: MySQL-Zugang (`[mysql]`), Azure-Credentials (`[graph]`), Ziel-Postfach und Intervall (`[sync]`). Details siehe [[Konfiguration]].

## 4. Tabellenstruktur prüfen

```powershell
python -m sage_sync config.toml --discover
```

Zeigt die automatisch erkannte Kundentabelle und Spalten. Falls Felder nicht erkannt werden: Spaltennamen in `config.toml` unter `[mysql.mapping]` nachtragen.

## 5. Erster Lauf (Dry-Run)

```powershell
python -m sage_sync config.toml --dry-run --target-mail vorname.nachname@firma.de
```

Zeigt nur, wie viele Kontakte angelegt/aktualisiert/gelöscht würden – es wird nichts verändert.

## 6. Sync ausführen

```powershell
python -m sage_sync config.toml --target-mail vorname.nachname@firma.de
```

Danach ist der Zielordner (Standard: „Sage Kontakte") im Outlook-Konto befüllt. Für den Dauerbetrieb siehe [[Betrieb-als-Windows-Dienst]].
