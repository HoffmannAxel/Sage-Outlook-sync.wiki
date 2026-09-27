# Sage 50 (MySQL) → Outlook Kontakte Replikation

**Version: 1.1.0**

Willkommen im Wiki des **sage-outlook-sync**-Projekts.

Dieses Tool repliziert Kunden aus einer **Sage 50 (2017) MySQL-Datenbank**
idempotent in einen **Kontaktordner eines Microsoft-365-/Outlook.com-Kontos**
(Microsoft Graph API). Wiederholtes Ausführen zieht Änderungen und Löschungen
nach. Es läuft als **Windows-Dienst auf einem MS-Server** (NSSM oder nativ per
pywin32) oder einmalig per CLI.

## Inhaltsverzeichnis

- [[Installation]] – Voraussetzungen, Azure-App-Registrierung, Konfiguration
- [[Konfiguration]] – alle Optionen der `config.toml` im Detail
- [[Betrieb-als-Windows-Dienst]] – NSSM-Variante, pywin32-Variante, Taskplaner
- [[Feld-Mapping]] – welche Sage-Felder in welche Outlook-Kontaktfelder wandern
- [[Testdokumentation]] – durchgeführte Tests und Ergebnisse (Version 1.1.0)
- [[Fehlerbehebung]] – häufige Probleme und Lösungen

## Kernfunktionen

- Automatische Erkennung der Sage-Kundentabelle und -spalten (`--discover`)
- Zielordner (z. B. „Sage Kontakte") wird angelegt, falls nicht vorhanden
- Hash-basierter Abgleich: nur geänderte Kunden werden geschrieben
- In Sage verschwundene Kunden werden im Ordner gelöscht (abschaltbar)
- Dry-Run-Modus, lokaler Zustand in `state.db`
- IBAN/Bank/Notizen landen im Feld „Notizen" des Kontakts

## Schnellstart

```bash
pip install -r requirements.txt
cp config.example.toml config.toml
python -m sage_sync config.toml --discover
python -m sage_sync config.toml --dry-run --target-mail vorname.nachname@firma.de
python -m sage_sync config.toml --target-mail vorname.nachname@firma.de
```

## Projektstruktur

```
sage_sync/
  __main__.py    Einmal-CLI (--discover, --dry-run)
  service.py    Dienstbetrieb (Konsolloop für NSSM, nativer pywin32-Dienst)
  runner.py     Gemeinsame Sync-Logik + Logging-Setup
  config.py     TOML-Konfiguration ([mysql], [graph], [sync], [contacts])
  db.py         MySQL-Zugriff + Schema-Erkennung
  graph.py      Graph-API-Client (Auth, Ordner, CRUD)
  mapping.py    Sage-Zeile → Outlook-Kontakt, Fingerprints
  sync.py       Diff-Engine + Zustands-Store (state.db)
tests/
  test_sync.py    Unit-Tests (Mapping, Diff, Store)
  test_runner.py  Integrationstests (voller Zyklus mit Fakes, Dienst-Loop)
```
