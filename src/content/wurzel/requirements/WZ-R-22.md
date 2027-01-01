---
title:
  en: "Only the owner can read the business's data"
  de: "Nur der Inhaber kann die Daten des Betriebs lesen"
case: wurzel
businessGoal:
  en: "Before the first real customer is entered on a public server, nobody but the owner can read or change customers, offers and invoices — not through the app, not from a stolen database file, and not from a leaked repository or build log."
  de: "Bevor der erste echte Kunde auf einem öffentlichen Server erfasst wird, kann niemand außer dem Inhaber Kunden, Angebote und Rechnungen lesen oder ändern — nicht über die App, nicht aus einer gestohlenen Datenbankdatei und nicht aus einem geleakten Repository oder Build-Protokoll."
fitCriterion:
  en: "Without a login every page and every endpoint refuses access; the raw database file shows no customer name, address or contact field and no readable exported document; in production an http:// request is redirected to https:// and the app's responses carry HSTS and the standard browser security headers; and neither the repository nor the build logs hold a production secret."
  de: "Ohne Anmeldung verweigern jede Seite und jeder Endpunkt den Zugriff; die rohe Datenbankdatei zeigt weder Namen, Adresse oder Kontaktdaten eines Kunden noch ein lesbares exportiertes Dokument; in Produktion wird eine http://-Anfrage auf https:// umgeleitet, und die Antworten der App tragen HSTS und die üblichen Sicherheits-Header; und weder Repository noch Build-Protokolle enthalten ein Produktionsgeheimnis."
status: in-progress
aiContribution:
  en: "Combined from six numbered requirements of the project's own brief on production data protection, PRD 10. It stays in progress: the parts that only a live host can show are open until the go-live walk."
  de: "Zusammengefasst aus sechs nummerierten Anforderungen des projekteigenen Briefings zum Datenschutz in Produktion, PRD 10. Sie bleibt in Arbeit: Was nur ein laufender Server zeigen kann, ist bis zum Durchgang zum Livegang offen."
introducedIn: WZ-0.5.0
source: docs/prd/prd-010-production-data-protection.md
---
