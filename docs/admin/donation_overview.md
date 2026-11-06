---
layout: default
title: Spendenübersicht
nav_exclude: true
parent: System
search_exclude: true
---
# Spendenübersicht
{: .no_toc }

---

{: .intern-title }
> ☠️ Admin-Bereich ☠️
>
> Diese Seite ist für die Community-Leader\*innen und System-Admins.

Die Spendenübersicht zeigt alle Spendentransaktionen: sowohl erfolgreiche als auch fehlgeschlagene. Zuoberst siehst du drei Kennzahlen:

- **Total dieses Jahr**: Gesamtbetrag aller bestätigten Spenden im laufenden Jahr
- **Eindeutige Spender\*innen:** Anzahl verschiedener Personen, die gespendet haben
- **∅ Spende:** durchschnittlicher Spendenbetrag

![Spenenübersicht](/docs/admin/images/donations.png)
## Tabelle

Die Tabelle listet alle Transaktionen mit folgenden Spalten:

- **Datum:** Zeitpunkt der Transaktion
- **Betrag:** Spendenbetrag in CHF
- **Status:** `confirmed` (erfolgreich), `failed` (fehlgeschlagen) oder `migrated` (aus einem früheren System übernommen)
- **Zahlungsmethode:** z.B. Twint, Visa. Von Hand erfasste Spenden sind mit «(manuell erfasst)» markiert, z.B. «Banküberweisung (manuell erfasst)».
- **Spender\*in:** Name der spendenden Person
- **Anlass:** der Anlass, über den die Spende ausgelöst wurde
- **Quittungsnummer:** eindeutige Belegnummer
- **Nachricht:** optionale Nachricht der spendenden Person

Über die Toolbar kannst du die angezeigten **Spalten** anpassen, die Tabelle **filtern**, die **Zeilenhöhe** ändern und die Daten **exportieren**.

## Spende erfassen

Über `Spende erfassen` erfasst du eine Spende von Hand, z.B. eine Banküberweisung oder eine Testspende auf der Testumgebung. Das dürfen nur System-Admins.

1. Gib die **E-Mail-Adresse** der Person ein und klicke auf `Suchen`. Ihr Name erscheint zur Kontrolle.
2. Wähle einen ihrer **Anlässe** oder «Kein Anlass». Zur Auswahl stehen nur Anlässe, in denen die Person kocht.
3. Gib **Betrag**, **Bezahlt am**, **Zahlungsart** (Banküberweisung, Bar oder Test) und optional eine **Nachricht** ein.
4. Klicke auf `Erfassen`.

Die Spende ist sofort bestätigt und bekommt eine Quittungsnummer. Die Person sieht sie in ihrem Profil und kann die Quittung herunterladen. Ist ein Anlass gewählt, ist dessen Abrechnung freigeschaltet. Es geht keine E-Mail raus.

{: .warning }
Erfasste Spenden zählen zum Spendenziel und lassen sich in der App nicht bearbeiten oder löschen. Erfasse Testspenden deshalb nur auf der Testumgebung.
