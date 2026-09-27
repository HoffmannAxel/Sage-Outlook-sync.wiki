# Feld-Mapping: Sage → Outlook

**Version: 1.1.0**

Die Datei `sage_sync/mapping.py` überführt eine Sage-Kundenzeile (MySQL) in einen Microsoft-Graph-Kontakt. Spaltennamen werden automatisch erkannt oder per `[mysql.mapping]` festgelegt.

## Zuordnungstabelle

| Sage-Feld (Beispiel) | Intern | Outlook-Kontaktfeld (Graph) |
|---|---|---|
| KundenNr | `account_number` | `companyName`-Umgebung; externer Schlüssel `SAGE:<NR>` (Großbuchstaben) |
| Name1 | `name` | `companyName` |
| Abteilung | `department` | Teil von `fileAs` |
| Name2 | `name2` | Teil von `fileAs` |
| Str | `street` | `businessAddress.street` |
| Plz | `zip` | `businessAddress.postalCode` |
| Ort | `city` | `businessAddress.city` |
| Land | `country` | `businessAddress.countryOrRegion` |
| Tel | `phone` | `businessPhones[0]` |
| Fax | `fax` | `businessPhones[1]` mit Präfix „Fax: " |
| EMail | `email` | `emailAddresses[0].address` |
| Internet | `website` | `businessHomePage` |
| Bank | `bank` | `personalNotes` („Bank: …") |
| Kontoinhaber | `account_holder` | `personalNotes` |
| IBAN | `iban` | `personalNotes` („IBAN: …") |
| BIC | `bic` | `personalNotes` („BIC: …") |
| Bem | `notes` | `personalNotes` |
| Abteilung2 | `department2` | `personalNotes` |

## Regeln

- **`fileAs`** („Datei unter") = `Name1 Abteilung Name2` (nur gefüllte Teile)
- **`businessAddress`** nur wenn `with_postal_address = true` (siehe [[Konfiguration]])
- **`personalNotes`** sammelt Bankverbindung und Notizen als mehrzeiligen Text
- Kunden **ohne Kundennummer oder ohne Name1** werden verworfen
- Kunden **ohne E-Mail** nur wenn `keep_without_email = true` (Standard: `true`)
- **Fingerprint** (SHA-Hash über alle gemappten Felder) entscheidet, ob ein Kontakt geschrieben wird – unveränderte Kunden bleiben unberührt
- Leere Felder erzeugen keine leeren Array-Einträge: fehlt das Fax, enthält `businessPhones` nur ein Element

## Beispiel

Sage-Zeile:

```
KundenNr=10001, Name1=Muster GmbH, Ort=Düsseldorf, Tel=+49 211 123456, EMail=info@muster.de
```

ergibt u. a.:

```json
{
  "fileAs": "Muster GmbH",
  "companyName": "Muster GmbH",
  "businessPhones": ["+49 211 123456"],
  "emailAddresses": [{"address": "info@muster.de"}]
}
```

## Löschungen

Kunden, die in Sage verschwinden, werden im Zielordner gelöscht – jedoch nur Kontakte, die vom Sync selbst angelegt wurden (Nachweis über `state.db` bzw. externen Schlüssel). Manuell im Ordner erstellte Kontakte bleiben unberührt. Abschaltbar per `delete_missing = false`.
