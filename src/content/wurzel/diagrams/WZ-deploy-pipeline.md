---
title:
  en: "How a new version will reach the host"
  de: "Wie eine neue Version auf den Server kommen wird"
case: wurzel
type: mermaid
tool: Mermaid
caption:
  en: "Production keeps its database as a file inside the app folder, so a deploy that mirrors the build would delete every customer. The steps are built and checked by tests; the first real run waits for go-live."
  de: "Die Datenbank liegt in Produktion als Datei im App-Ordner; eine Auslieferung, die nur den Build spiegelt, würde deshalb jeden Kunden löschen. Die Schritte sind gebaut und durch Tests geprüft; der erste echte Lauf wartet auf den Livegang."
introducedIn: WZ-0.5.0
source: docs/user-stories/101-github-actions-deploy-pipeline.md
code:
  en: |
    flowchart TD
      A[I move a release to the release branch] --> B{Build and all tests green?}
      B -- no --> C[Nothing is deployed]
      B -- yes --> D[Update page goes up]
      D --> E[Upload the new version]
      E --> F[Database, secrets, login keys and backups stay untouched]
      F --> G[Update page comes down]
      G --> H{First start of this version?}
      H -- yes --> I[Copy the database, keep the newest five]
      H -- no --> J[App runs]
      I --> K[Apply schema changes]
      K --> J
  de: |
    flowchart TD
      A[Ich übernehme ein Release in den Release-Branch] --> B{Build und alle Tests grün?}
      B -- nein --> C[Nichts wird ausgeliefert]
      B -- ja --> D[Wartungsseite erscheint]
      D --> E[Neue Version hochladen]
      E --> F[Datenbank, Geheimnisse, Anmeldeschlüssel und Sicherungen bleiben unberührt]
      F --> G[Wartungsseite verschwindet]
      G --> H{Erster Start dieser Version?}
      H -- ja --> I[Datenbank kopieren, die neuesten fünf behalten]
      H -- nein --> J[App läuft]
      I --> K[Schemaänderungen anwenden]
      K --> J
---
