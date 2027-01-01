---
title:
  en: "What to do in a data breach"
  de: "Was bei einer Datenpanne zu tun ist"
case: wurzel
asA:
  en: "a landscaping business owner"
  de: "GaLaBau-Betriebsinhaber"
iWant:
  en: "a written process for a personal-data breach"
  de: "einen schriftlichen Ablauf für eine Datenpanne"
soThat:
  en: "I can report it within 72 hours and inform my customers when I must"
  de: "ich sie innerhalb von 72 Stunden melden und meine Kunden informieren kann, wenn ich muss"
requirement: WZ-R-23
acceptanceCriteria:
  en:
    - "The guide says how a breach comes to light, which authority is responsible and that the report is due within 72 hours"
    - "It says when customers must be told, and what the message contains"
    - "It names which secrets to replace first, and how"
    - "Every breach is logged, reported or not, outside the repository"
  de:
    - "Die Anleitung sagt, wie eine Panne bekannt wird, welche Behörde zuständig ist und dass die Meldung innerhalb von 72 Stunden fällig ist"
    - "Sie sagt, wann Kunden informiert werden müssen und was die Nachricht enthält"
    - "Sie nennt, welche Geheimnisse zuerst zu ersetzen sind und wie"
    - "Jede Panne wird protokolliert, ob gemeldet oder nicht, und zwar außerhalb des Repositorys"
codeUrl: docs/reference/operations.md
status: done
aiContribution:
  en: "A legal duty that had been hidden inside the general compliance review, until a look over the level gave it its own story. I decided that the log lives outside the repository, because an entry may name customers. The readiness check found a missing dependency: the process names secrets that another story puts in place. How the host reports a breach can only be filled in once the agreement with it exists."
  de: "Eine gesetzliche Pflicht, die in der allgemeinen Datenschutzprüfung versteckt war, bis ein Blick über das Level ihr eine eigene Story gab. Ich habe entschieden, dass das Protokoll außerhalb des Repositorys liegt, weil ein Eintrag Kunden nennen kann. Die Readiness-Prüfung fand eine fehlende Abhängigkeit: Der Ablauf nennt Geheimnisse, die erst eine andere Story einrichtet. Wie der Hoster eine Panne meldet, lässt sich erst eintragen, wenn der Vertrag mit ihm besteht."
introducedIn: WZ-0.5.0
source: docs/user-stories/160-data-breach-response-process.md
---
