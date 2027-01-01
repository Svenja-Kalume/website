---
title:
  en: "A customer's data — from active to deleted"
  de: "Die Daten eines Kunden — von aktiv bis gelöscht"
case: wurzel
type: uml
tool: Mermaid
caption:
  en: "Which way a customer leaves depends on one thing: whether a document was ever sent. Restricting is refused while a draft invoice is open, and every step is taken by the owner — the app never restricts or deletes on its own."
  de: "Welchen Weg ein Kunde nimmt, hängt an einer Frage: ob je ein Dokument verschickt wurde. Einschränken wird verweigert, solange ein Rechnungsentwurf offen ist, und jeden Schritt geht der Inhaber — die App schränkt nie von sich aus ein und löscht nie von sich aus."
introducedIn: WZ-0.5.0
source: docs/decisions/business/bdr-0034-exported-documents-are-kept-ten-years-and-their-customer-is-restricted-not-deleted.md
code:
  en: |
    stateDiagram-v2
      state "Restricted — read-only, hidden from lists" as Restricted
      [*] --> Active
      Active --> Deleted: no document was ever sent
      Active --> Restricted: restrict, no open draft invoice
      Restricted --> Active: lift the restriction
      Restricted --> Deleted: retention has ended, or no document sent
      Deleted --> [*]
      note right of Restricted: ten years from the end of the latest document's year
  de: |
    stateDiagram-v2
      state "Aktiv" as Aktiv
      state "Eingeschränkt — nur lesbar, in keiner Liste" as Eingeschraenkt
      state "Gelöscht" as Geloescht
      [*] --> Aktiv
      Aktiv --> Geloescht: nie ein Dokument verschickt
      Aktiv --> Eingeschraenkt: einschränken, kein offener Rechnungsentwurf
      Eingeschraenkt --> Aktiv: Einschränkung aufheben
      Eingeschraenkt --> Geloescht: Frist abgelaufen oder nie ein Dokument verschickt
      Geloescht --> [*]
      note right of Eingeschraenkt: zehn Jahre ab Ende des Jahres des letzten Dokuments
---
