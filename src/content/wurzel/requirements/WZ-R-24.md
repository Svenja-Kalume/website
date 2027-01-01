---
title:
  en: "No deploy, fault or vulnerable package costs the business its data"
  de: "Keine Auslieferung, keine Störung und kein unsicheres Paket kostet den Betrieb seine Daten"
case: wurzel
businessGoal:
  en: "The app runs at its own address and takes new versions without manual steps, and no failed release, hosting fault or mistake loses a customer, an offer or an invoice."
  de: "Die App läuft unter eigener Adresse und übernimmt neue Versionen ohne Handgriffe, und weder eine misslungene Auslieferung noch eine Störung beim Hoster noch ein Versehen kostet einen Kunden, ein Angebot oder eine Rechnung."
fitCriterion:
  en: "The production domain serves the app over HTTPS; a push to the release branch builds, tests and deploys it; data and encryption key are backed up, and one restore from that backup has been run and recorded; and the build fails on a package with a known high or critical vulnerability."
  de: "Die Produktionsdomain liefert die App über HTTPS aus; ein Push auf den Release-Branch baut, testet und veröffentlicht sie; Daten und Schlüssel sind gesichert, und eine Wiederherstellung aus dieser Sicherung wurde durchgeführt und festgehalten; und der Build schlägt bei einem Paket mit bekannter hoher oder kritischer Schwachstelle fehl."
status: in-progress
aiContribution:
  en: "Combined from the requirements of PRD 17 that this level works on. It stays in progress: the pipeline and the backup are built and tested, but nothing has been deployed and no restore has been rehearsed on a real host."
  de: "Zusammengefasst aus den Anforderungen von PRD 17, an denen dieses Level arbeitet. Sie bleibt in Arbeit: Pipeline und Sicherung sind gebaut und getestet, aber ausgeliefert wurde noch nichts, und auf einem echten Server wurde noch keine Wiederherstellung geprobt."
introducedIn: WZ-0.5.0
source: docs/prd/prd-017-production-operations.md
---
