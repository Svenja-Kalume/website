---
title:
  en: "A customer is restricted first, and deleted after retention"
  de: "Ein Kunde wird erst eingeschränkt und nach Ablauf der Frist gelöscht"
case: wurzel
asA:
  en: "a landscaping business owner"
  de: "GaLaBau-Betriebsinhaber"
iWant:
  en: "to restrict a customer's data once it is no longer needed, and delete it when retention ends"
  de: "die Daten eines Kunden einschränken, sobald sie nicht mehr gebraucht werden, und löschen, wenn die Aufbewahrungsfrist endet"
soThat:
  en: "I can meet an erasure request without breaking the duty to keep my invoices"
  de: "ich ein Löschersuchen erfüllen kann, ohne die Aufbewahrungspflicht für meine Rechnungen zu verletzen"
requirement: WZ-R-23
acceptanceCriteria:
  en:
    - "Einschränken hides the customer from every list and choice and makes their data read-only; the page shows from when they may be deleted"
    - "It is refused while a draft invoice is open, with a message naming it; an offer that was never sent does not hold it up"
    - "The restriction can be lifted, and the customer is back everywhere"
    - "A customer with no sent document is deleted at once; any other only when restricted and past the date"
    - "Every blocked action says why, and a save from another open tab is refused with a message"
    - "After a restore, every restriction, lifting and deletion since the backup is redone"
  de:
    - "Einschränken nimmt den Kunden aus jeder Liste und Auswahl und macht seine Daten schreibgeschützt; die Seite zeigt, ab wann er gelöscht werden darf"
    - "Es wird verweigert, solange ein Rechnungsentwurf offen ist, und die Meldung nennt ihn; ein nie verschicktes Angebot hält es nicht auf"
    - "Die Einschränkung lässt sich aufheben, und der Kunde ist überall wieder da"
    - "Ein Kunde ohne verschicktes Dokument wird sofort gelöscht; jeder andere nur eingeschränkt und nach Ablauf des Datums"
    - "Jede blockierte Aktion nennt ihren Grund, und ein Speichern aus einem anderen offenen Tab wird mit einer Meldung verweigert"
    - "Nach einer Wiederherstellung wird jede Einschränkung, Aufhebung und Löschung seit der Sicherung nachgeholt"
bpmn: WZ-customer-retention
adr: [WZ-BDR-34, WZ-ADR-015]
codeUrl: Shared/Customers/CustomerDeletionRule.cs
status: done
aiContribution:
  en: "The rule I had approved could have blocked a restriction forever: it waited for offers that can neither be sent nor deleted. The readiness check found it the same day; the AI recommended that such offers do not count, and I agreed. At the walk I overruled the agent's use of Berlin time on the server, keeping one exception where the law counts German calendar years. I also found four buttons hidden that should have been visible but disabled, with their reason beside them. The story took three rounds to pass, and the final acceptance pass still found refused actions that did not name their reason."
  de: "Die Regel, die ich freigegeben hatte, hätte eine Einschränkung für immer blockieren können: Sie wartete auf Angebote, die sich weder verschicken noch löschen lassen. Die Readiness-Prüfung fand das am selben Tag; die KI empfahl, solche Angebote nicht zu zählen, und ich war einverstanden. Beim Durchgang habe ich die Berliner Zeit auf dem Server überstimmt, mit einer Ausnahme dort, wo das Gesetz deutsche Kalenderjahre zählt. Außerdem fand ich vier Schaltflächen ausgeblendet, die sichtbar, aber deaktiviert sein sollten, mit dem Grund daneben. Die Story brauchte drei Runden, und selbst die abschließende Abnahme fand noch verweigerte Aktionen, die ihren Grund nicht nannten."
introducedIn: WZ-0.5.0
source: docs/user-stories/157-customer-data-blocking-and-deletion.md
---
