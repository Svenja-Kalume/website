---
title:
  en: "Sent documents are kept ten years; their customer is restricted, not deleted"
  de: "Verschickte Dokumente bleiben zehn Jahre; ihr Kunde wird eingeschränkt, nicht gelöscht"
case: wurzel
status: accepted
date: 2026-10-29
relatedRequirements: [WZ-R-23]
context:
  en:
    - "Two duties collide. Data protection law lets a customer ask for erasure; tax and commercial law require sent invoices and business letters to be kept unaltered. Every exported document prints the customer's name and address."
    - "The statutory periods differ by document type — eight years for invoices, six for business letters — and were not legally verified while grooming."
  de:
    - "Zwei Pflichten stoßen aufeinander. Nach dem Datenschutzrecht kann ein Kunde die Löschung verlangen; Steuer- und Handelsrecht verlangen, verschickte Rechnungen und Geschäftsbriefe unverändert aufzubewahren. Jedes exportierte Dokument trägt Namen und Adresse des Kunden."
    - "Die gesetzlichen Fristen unterscheiden sich je nach Dokument — acht Jahre für Rechnungen, sechs für Geschäftsbriefe — und wurden beim Grooming nicht juristisch geprüft."
decision:
  en:
    - "One period for every exported document: ten years from the end of its calendar year. A customer with such a document is restricted (Eingeschränkt) instead of deleted, and may be deleted once the period of the latest document has ended. A customer without one is deleted at once. The owner does both by hand; the app never does it alone."
  de:
    - "Eine Frist für jedes exportierte Dokument: zehn Jahre ab Ende seines Kalenderjahres. Ein Kunde mit einem solchen Dokument wird eingeschränkt statt gelöscht und darf gelöscht werden, sobald die Frist des letzten Dokuments abgelaufen ist. Ein Kunde ohne exportiertes Dokument wird sofort gelöscht. Beides tut der Inhaber von Hand; die App tut es nie von sich aus."
consequences:
  en:
    - "One date per customer decides, and the app can show it. Documents are kept longer than the legal minimum, which is defensible only because the restriction keeps the data out of every other use. I rejected two shorter periods in favour of one simple rule, and automatic deletion in favour of a deliberate step."
  de:
    - "Ein Datum je Kunde entscheidet, und die App kann es anzeigen. Dokumente werden länger als das gesetzliche Minimum aufbewahrt, was nur vertretbar ist, weil die Einschränkung die Daten aus jeder anderen Nutzung heraushält. Zwei kürzere Fristen habe ich zugunsten einer einfachen Regel verworfen, automatisches Löschen zugunsten eines bewussten Schritts."
introducedIn: WZ-0.5.0
source: docs/decisions/business/bdr-0034-exported-documents-are-kept-ten-years-and-their-customer-is-restricted-not-deleted.md
---
