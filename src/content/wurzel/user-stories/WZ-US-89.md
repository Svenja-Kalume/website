---
title:
  en: "Production secrets stay out of the repository"
  de: "Produktionsgeheimnisse bleiben aus dem Repository"
case: wurzel
asA:
  en: "the operator of the app"
  de: "Betreiber der App"
iWant:
  en: "every production secret kept out of the repository and set in one documented way"
  de: "dass jedes Produktionsgeheimnis außerhalb des Repositorys liegt und auf einem dokumentierten Weg gesetzt wird"
soThat:
  en: "a leaked repository or build log never exposes my data"
  de: "ein geleaktes Repository oder Build-Protokoll nie meine Daten preisgibt"
requirement: WZ-R-22
acceptanceCriteria:
  en:
    - "The repository holds no production secret, and a local settings file with one is not picked up"
    - "A written guide names every secret, where it lives and how it is replaced"
    - "A deploy leaves the secrets untouched, and the owner stays logged in"
    - "The deploy log shows no secret in readable form"
  de:
    - "Das Repository enthält kein Produktionsgeheimnis, und eine lokale Einstellungsdatei mit einem wird nicht aufgenommen"
    - "Eine schriftliche Anleitung nennt jedes Geheimnis, wo es liegt und wie es ersetzt wird"
    - "Eine Auslieferung lässt die Geheimnisse unberührt, und der Inhaber bleibt angemeldet"
    - "Das Protokoll der Auslieferung zeigt kein Geheimnis im Klartext"
codeUrl: Server/Configuration/RequiredConfiguration.cs
status: done
aiContribution:
  en: "The checks found two stories contradicting each other about where the backup is encrypted; I chose the server, so the code host never holds a key. The story was then held after two attempts, although nothing was wrong with the code: some criteria can only be proven by a real deploy. I decided that such criteria are carried to the walk and stay open there, instead of being argued away. The deploy log and the guide have not been tried on a real host yet."
  de: "Die Prüfungen fanden zwei Stories, die sich darin widersprachen, wo die Sicherung verschlüsselt wird; ich habe mich für den Server entschieden, sodass der Code-Hoster nie einen Schlüssel besitzt. Danach wurde die Story nach zwei Versuchen zurückgehalten, obwohl am Code nichts falsch war: Manche Kriterien lassen sich nur durch eine echte Auslieferung belegen. Ich habe entschieden, dass solche Kriterien in den Durchgang mitgenommen werden und dort offen bleiben, statt sie wegzuargumentieren. Protokoll und Anleitung sind noch nicht auf einem echten Server erprobt."
introducedIn: WZ-0.5.0
source: docs/user-stories/158-production-secrets-handling.md
---
