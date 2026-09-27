# Betrieb als Windows-Dienst

**Version: 1.1.0**

Der Sync läuft als Dauerschleife (`python -m sage_sync.service`): Er startet sofort beim Dienststart und wiederholt den Sync alle `interval_minutes` (aus `[sync]` in der `config.toml`).

In `config.toml` dafür setzen:

```toml
[sync]
target_mail = "vorname.nachname@firma.de"
interval_minutes = 60
state_path = "state.db"
log_file = "sync.log"
```

## Variante A: NSSM (empfohlen)

Kein pywin32 nötig; NSSM überwacht den Prozess, startet ihn bei Absturz neu und kümmert sich um Windows-Dienst-Signale:

```powershell
nssm install SageOutlookSync "C:\Pfad\python.exe" "-m sage_sync.service --config C:\Pfad\config.toml"
nssm set SageOutlookSync AppStdout "C:\Pfad\sync.log"
nssm set SageOutlookSync AppStderr "C:\Pfad\sync.log"
nssm set SageOutlookSync AppRotateFiles 1
nssm start SageOutlookSync
```

## Variante B: nativer Windows-Dienst (pywin32)

```powershell
pip install pywin32
# pywin32-Dienst registrieren (einmalig, als Admin):
python C:\Pfad\Lib\site-packages\win32\pythonservice.exe --register

sc.exe create SageOutlookSync binPath= "C:\Pfad\python.exe -m sage_sync.service --config C:\Pfad\config.toml" start= auto DisplayName= "Sage Outlook Sync"
sc.exe description SageOutlookSync "Repliziert Sage-50-Kunden nach Outlook (Microsoft 365)"
sc.exe start SageOutlookSync
```

Hinweise zu Variante B:
- Konfigurationspfad wird dem Dienst über die Umgebungsvariable `SAGE_SYNC_CONFIG` übergeben (z. B. per `SAGE_SYNC_CONFIG=C:\Pfad\config.toml` vor der Installation)
- Der Dienst-Account muss auf `config.toml` und `state.db` Lesen/Schreiben dürfen
- Log-Meldungen gehen zusätzlich ins Windows-Eventlog

## Handbetrieb / Tests

```powershell
python -m sage_sync.service --config config.toml --once     # ein einzelner Lauf
python -m sage_sync.service --config config.toml           # Dauerschleife (Strg+C beendet)
```

## Alternative ohne Dienst: Taskplaner

```
schtasks /create /tn "Sage Outlook Sync" /tr "python -m sage_sync C:\pfad\config.toml" /sc hourly
```

Der Einmal-Modus (`__main__.py`) ist idempotent und eignet sich daher auch für stündliche Taskplaner-Ausführung ohne Dauerschleife.
