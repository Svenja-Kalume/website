---
title:
  en: "Foreign pages and scripts stay out"
  de: "Fremde Seiten und Skripte bleiben draußen"
case: wurzel
asA:
  en: "a landscaping business owner"
  de: "GaLaBau-Betriebsinhaber"
iWant:
  en: "the app to send the standard browser security headers"
  de: "dass die App die üblichen Sicherheits-Header an den Browser sendet"
soThat:
  en: "a malicious page cannot embed my app or run a script inside it"
  de: "eine bösartige Seite meine App nicht einbetten und kein Skript darin ausführen kann"
requirement: WZ-R-22
acceptanceCriteria:
  en:
    - "Another website that embeds the app shows an empty or blocked frame"
    - "A script that does not come from the app does not run on any page"
    - "Every screen still works with the headers in place"
    - "A link to another site does not pass on the app's page address"
  de:
    - "Eine andere Website, die die App einbettet, zeigt einen leeren oder blockierten Rahmen"
    - "Ein Skript, das nicht von der App stammt, läuft auf keiner Seite"
    - "Jeder Bildschirm funktioniert mit den Headern weiterhin"
    - "Ein Link zu einer anderen Website gibt die Seitenadresse der App nicht weiter"
codeUrl: Server/Security/SecurityHeaders.cs
status: done
aiContribution:
  en: "This story passed its own check and failed the next one. “Every screen still works” rested on a browser test that never opened the two create screens and, on three lists, waited only for the heading. The review across the whole block found it, only because a later story had touched the same file. The acceptance pass also corrected the requirement itself: the update page shown during a deploy comes from the host, not from the app, so it gets its own rule."
  de: "Diese Story bestand ihre eigene Prüfung und fiel bei der nächsten durch. „Jeder Bildschirm funktioniert weiterhin“ stützte sich auf einen Browsertest, der die beiden Anlegen-Seiten nie öffnete und auf drei Listen nur auf die Überschrift wartete. Gefunden hat das die Prüfung über den ganzen Block, und nur, weil eine spätere Story dieselbe Datei berührt hatte. Die Abnahme korrigierte außerdem die Anforderung selbst: Die Wartungsseite während einer Auslieferung kommt vom Hoster, nicht von der App, und bekam deshalb eine eigene Regel."
introducedIn: WZ-0.5.0
source: docs/user-stories/159-http-security-headers.md
---
