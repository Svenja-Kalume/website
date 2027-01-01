---
title:
  en: "The server works in UTC; only the browser shows local time"
  de: "Der Server rechnet in UTC; nur der Browser zeigt Ortszeit"
case: wurzel
status: accepted
date: 2026-12-22
relatedRequirements: [WZ-R-23]
context:
  en:
    - "Two stories needed today's date on the server: one to decide whether a restricted customer may be deleted, one to date the data export. The agents that built them used Berlin time. No record said which time zone server code works in, and I overruled the choice at the walk."
    - "One edge has a legal effect. Retention runs to the end of a German calendar year, and an export made in the first hour of 1 January still falls into the previous year in UTC. That customer would become deletable a year early."
  de:
    - "Zwei Stories brauchten auf dem Server das heutige Datum: eine, um zu entscheiden, ob ein eingeschränkter Kunde gelöscht werden darf, eine, um die Datenauskunft zu datieren. Die Agenten, die sie bauten, nahmen Berliner Zeit. Keine Entscheidung sagte, in welcher Zeitzone der Server arbeitet, und beim Durchgang habe ich die Wahl überstimmt."
    - "Ein Grenzfall hat rechtliche Folgen. Die Aufbewahrung läuft bis zum Ende eines deutschen Kalenderjahres, und ein Export in der ersten Stunde des 1. Januar fällt in UTC noch ins Vorjahr. Dieser Kunde wäre ein Jahr zu früh löschbar."
decision:
  en:
    - "Every check, computed date and stored value on the server uses UTC; only the browser converts to local time, for display. One named exception: the year that starts the retention period is the German calendar year."
  de:
    - "Jede Prüfung, jedes berechnete Datum und jeder gespeicherte Wert auf dem Server verwendet UTC; nur der Browser rechnet für die Anzeige in Ortszeit um. Eine benannte Ausnahme: Das Jahr, mit dem die Aufbewahrungsfrist beginnt, ist das deutsche Kalenderjahr."
consequences:
  en:
    - "Deletion is never early, at most an hour later than midnight in Berlin. A data export made shortly after midnight carries the previous day's date. Any further exception needs its own record naming the rule that forces it."
  de:
    - "Gelöscht wird nie zu früh, höchstens eine Stunde später als um Mitternacht in Berlin. Eine Datenauskunft kurz nach Mitternacht trägt das Datum des Vortags. Jede weitere Ausnahme braucht eine eigene Entscheidung, die die Regel nennt, die sie erzwingt."
introducedIn: WZ-0.5.0
source: docs/decisions/architecture/adr-0046-the-server-works-in-utc.md
---
