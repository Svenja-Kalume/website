---
title:
  en: "A release is published without manual steps"
  de: "Ein Release geht ohne Handgriffe online"
case: wurzel
asA:
  en: "the operator of the app"
  de: "Betreiber der App"
iWant:
  en: "a release to be built, tested and deployed automatically"
  de: "dass ein Release automatisch gebaut, getestet und ausgeliefert wird"
soThat:
  en: "I publish a new version without touching the host, and without losing data"
  de: "ich eine neue Version veröffentliche, ohne den Server anzufassen und ohne Daten zu verlieren"
requirement: WZ-R-24
acceptanceCriteria:
  en:
    - "A push to the release branch deploys; if the build or a test fails, nothing is deployed"
    - "Every customer, offer, invoice and the logo are still there afterwards, and the login still works"
    - "While files are replaced, the app shows a German update page"
    - "Every new version first leaves a copy of the database, named with version and date; the newest five are kept"
    - "A written guide explains how to return to the previous version"
  de:
    - "Ein Push auf den Release-Branch liefert aus; scheitert der Build oder ein Test, wird nichts ausgeliefert"
    - "Alle Kunden, Angebote, Rechnungen und das Logo sind danach noch da, und die Anmeldung funktioniert weiter"
    - "Während Dateien ersetzt werden, zeigt die App eine deutsche Wartungsseite"
    - "Jede neue Version legt zuerst eine Kopie der Datenbank an, benannt nach Version und Datum; die neuesten fünf bleiben erhalten"
    - "Eine schriftliche Anleitung erklärt den Weg zurück zur vorherigen Version"
bpmn: WZ-deploy-pipeline
codeUrl: .github/workflows/deploy.yml
status: done
aiContribution:
  en: "The AI planned a database copy only when a release changes the schema, and never to delete one. I asked for a copy at every release, named by version. That exposed something nobody had noticed: the app had no version number, although an accepted decision had settled how to give it one. This story builds the part it needs. A second round corrected the rollback guide, which named the wrong copy to restore. The pipeline is checked by tests that read its definition; it has not deployed anything yet."
  de: "Die KI plante eine Datenbankkopie nur dann, wenn ein Release das Schema ändert, und wollte nie eine löschen. Ich verlangte eine Kopie bei jedem Release, benannt nach der Version. Dabei kam heraus, was niemandem aufgefallen war: Die App hatte keine Versionsnummer, obwohl eine angenommene Entscheidung längst festlegte, wie sie eine bekommt. Diese Story baut den Teil, den sie braucht. Eine zweite Runde korrigierte die Rollback-Anleitung, die die falsche Kopie nannte. Die Pipeline wird durch Tests geprüft, die ihre Definition lesen; ausgeliefert hat sie noch nichts."
introducedIn: WZ-0.5.0
source: docs/user-stories/101-github-actions-deploy-pipeline.md
---
