---
title:
  en: "Everything about one customer, in one download"
  de: "Alles über einen Kunden in einem Download"
case: wurzel
asA:
  en: "a landscaping business owner"
  de: "GaLaBau-Betriebsinhaber"
iWant:
  en: "to export everything the app holds about one customer"
  de: "alles exportieren, was die App über einen Kunden gespeichert hat"
soThat:
  en: "I can answer an access request within the legal month"
  de: "ich ein Auskunftsersuchen innerhalb der gesetzlichen Monatsfrist beantworten kann"
requirement: WZ-R-23
acceptanceCriteria:
  en:
    - "Datenauskunft on the customer page gives one download with the customer's data, projects, positions, offers and invoices in a machine-readable file"
    - "It includes the stored PDF of every offer and invoice that has one, whatever its state now"
    - "Field names and states are German, as the app shows them, and the contents are readable"
    - "An edit still being saved is saved first; if that fails, no download starts"
  de:
    - "Datenauskunft auf der Kundenseite liefert einen Download mit Stammdaten, Projekten, Positionen, Angeboten und Rechnungen in einer maschinenlesbaren Datei"
    - "Er enthält das gespeicherte PDF jedes Angebots und jeder Rechnung, die eines hat, unabhängig vom heutigen Status"
    - "Feldnamen und Status sind deutsch, wie die App sie zeigt, und der Inhalt ist lesbar"
    - "Eine Änderung, die gerade gespeichert wird, wird zuerst fertig gespeichert; scheitert das, beginnt kein Download"
adr: [WZ-ADR-015]
codeUrl: Server/Customers/DataExport/CustomerDataExportReader.cs
status: done
aiContribution:
  en: "“Everything” turned out to be the hard word. The acceptance check found that a position's working time was missing. Later another story added the date a customer was restricted, and the export did not know about it until the final pass compared it with every stored field. I also overruled how it was dated: the agent had used Berlin time on the server."
  de: "Das schwierige Wort war „alles“. Die Abnahme fand, dass die Arbeitszeit einer Position fehlte. Später ergänzte eine andere Story das Datum, an dem ein Kunde eingeschränkt wurde, und der Export kannte es nicht, bis die abschließende Prüfung ihn mit jedem gespeicherten Feld verglich. Überstimmt habe ich außerdem die Datierung: Der Agent hatte auf dem Server Berliner Zeit verwendet."
introducedIn: WZ-0.5.0
source: docs/user-stories/161-customer-data-export-for-access-requests.md
---
