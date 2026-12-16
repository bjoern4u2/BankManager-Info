# BankManager

Windows-Programm zur privaten Verwaltung von Bankkonten: Girokonten, Tagesgeld, Festgeld, Depots und
Kryptowährungen mehrerer Personen – mit Zinsprognose, Steuerberechnung und Einlagensicherung im Blick.

Produktkategorie: Finanzverwaltungssoftware (PC-Programm für Windows) · Version 2.8.0

![Übersicht](bilder/uebersicht.png)

## Funktionen

- **Konten** – Girokonto, Tagesgeld, Festgeld, Depot und Krypto; mehrere Inhaber und Gemeinschaftskonten
- **Salden abrufen** – Kontostände direkt bei der Bank über **FinTS** (PIN/TAN mit Freigabe in der Banking-App),
  einzeln oder für alle Banken auf einmal; abgefragt werden nur die im Programm angelegten Konten
- **Konditionen** – Zinsperioden mit Aktionszins, Folgezins und Höchstbetrag; Festgeld mit Laufzeit und Fälligkeit
- **Hinweise** – auslaufende Aktionszinsen, fällige Festgelder, veraltete Kontostände
- **Depot und Krypto** – Positionen mit Einstand, aktuellem Kurs, Gewinn/Verlust und Kursverlauf; Spielwiese
  „Krypto – Was wäre wenn?“ mit Spielgeld
- **Zinsen & Steuern** – Jahresprognose brutto/netto, Abgeltungsteuer mit Kirchensteuer, Freistellungsaufträge
  mit Verteilungsvorschlag
- **Einlagensicherung** – Guthaben je Person und Banklizenz mit Warnung über 100.000 €
- **Export** – PDF-Vermögensbericht, Excel-Export, verschlüsselte Backups
- **Sprachen** – Deutsch, English, Français, Nederlands, Italiano; Hilfe mit Bildern direkt im Programm

![Konten](bilder/konten.png)

![Depot](bilder/depot.png)

![Zinsen & Steuern](bilder/steuern.png)

## Datenschutz und Sicherheit

- Alle Daten liegen **lokal** in einer verschlüsselten Datenbank (AES-256, SQLCipher-4-Format), geschützt durch ein
  Master-Passwort.
- Kein Konto, keine Cloud, keine Telemetrie.
- Online-Verbindungen: Wertpapier- und Kryptokurse (übertragen werden nur ISIN bzw. Symbol) und der Abruf der
  Kontostände – dieser läuft verschlüsselt direkt zwischen Programm und Bank, ohne Server dazwischen.
- Die PIN für den Bankabruf wird nur auf Wunsch gespeichert: in der verschlüsselten Datenbank und zusätzlich an das
  Windows-Konto des PCs gebunden.
- Automatische Sperre nach Inaktivität.

## Technik

- Windows 10/11 (x64), Setup ohne Administratorrechte; die Daten bleiben bei Updates und beim Deinstallieren erhalten
- C# / .NET 10, WPF; Bankabruf mit [libfintx](https://github.com/libfintx/libfintx) (LGPL-3.0)

## Hinweis

Privates Projekt von [bjoern4u2](https://github.com/bjoern4u2). Der Quellcode ist nicht öffentlich.
Die Screenshots zeigen erfundene Demo-Daten.
