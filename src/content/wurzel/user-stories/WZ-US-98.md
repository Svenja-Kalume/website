---
title:
  en: "The first document of a project carries the privacy notice"
  de: "Das erste Dokument eines Projekts trägt den Datenschutzhinweis"
case: wurzel
asA:
  en: "a landscaping business owner"
  de: "GaLaBau-Betriebsinhaber"
iWant:
  en: "the first offer or invoice of every project to carry my privacy notice"
  de: "dass das erste Angebot oder die erste Rechnung jedes Projekts meinen Datenschutzhinweis trägt"
soThat:
  en: "each customer is told how their data is handled, even when work starts without an offer"
  de: "jeder Kunde erfährt, wie mit seinen Daten umgegangen wird, auch wenn die Arbeit ohne Angebot beginnt"
requirement: WZ-R-23
acceptanceCriteria:
  en:
    - "The first document exported in a project ends with a page Datenschutzhinweise; later ones do not"
    - "What counts is the moment of export, not an earlier preview: of two documents, only the one exported first carries the page"
    - "The document keeps the page, also when it is cancelled or replaced by a newer version"
    - "A switch in Einstellungen turns the notice off, with a hint that it can be published on the website instead"
  de:
    - "Das erste exportierte Dokument eines Projekts endet mit einer Seite Datenschutzhinweise; spätere nicht"
    - "Es zählt der Moment des Exports, nicht eine frühere Vorschau: Von zwei Dokumenten trägt nur das zuerst exportierte die Seite"
    - "Das Dokument behält die Seite, auch wenn es storniert oder durch eine neuere Version ersetzt wird"
    - "Ein Schalter in den Einstellungen schaltet den Hinweis ab, mit dem Vermerk, dass er stattdessen auf der Website stehen kann"
codeUrl: Server/Documents/PrivacyNotice/PrivacyNoticeClaim.cs
status: done
aiContribution:
  en: "The readiness check asked what happens when the preview and the export disagree. My answer became the design: the export decides, and the project remembers which document carried the notice — a reference, not just a flag. Reviewing its own first draft of the technical spec, the AI found that two exports at the same moment would both have printed the page, and closed that gap before any code was written."
  de: "Die Readiness-Prüfung fragte, was gilt, wenn Vorschau und Export voneinander abweichen. Meine Antwort wurde zum Entwurf: Der Export entscheidet, und das Projekt merkt sich, welches Dokument den Hinweis trug — als Verweis, nicht bloß als Kennzeichen. Beim Prüfen ihres eigenen ersten Entwurfs der technischen Spezifikation fand die KI, dass zwei gleichzeitige Exporte beide die Seite gedruckt hätten, und schloss die Lücke, bevor Code geschrieben wurde."
introducedIn: WZ-0.5.0
source: docs/user-stories/165-first-document-of-a-project-carries-the-privacy-notice.md
---
