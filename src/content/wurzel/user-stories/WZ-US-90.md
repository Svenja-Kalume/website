---
title:
  en: "The app only speaks HTTPS in production"
  de: "In Produktion spricht die App nur HTTPS"
case: wurzel
asA:
  en: "a landscaping business owner"
  de: "GaLaBau-Betriebsinhaber"
iWant:
  en: "every request redirected to HTTPS in production"
  de: "dass in Produktion jede Anfrage auf HTTPS umgeleitet wird"
soThat:
  en: "customer data never crosses the network in plain text"
  de: "Kundendaten nie im Klartext durchs Netz gehen"
requirement: WZ-R-22
acceptanceCriteria:
  en:
    - "Any page opened with http:// lands on the same page over https://"
    - "After one visit the browser uses HTTPS on its own for at least a year"
    - "On the developer's machine the app runs without a certificate"
  de:
    - "Jede mit http:// geöffnete Seite landet auf derselben Seite über https://"
    - "Nach einem Besuch verwendet der Browser mindestens ein Jahr lang von sich aus HTTPS"
    - "Auf dem Entwicklungsrechner läuft die App ohne Zertifikat"
codeUrl: Server/Program.cs
status: done
aiContribution:
  en: "Little to override here. I narrowed the story to what the app itself does; the certificate belongs to the hosting. The final acceptance pass found that a server error in production dropped the HTTPS instruction and the security headers, and that was fixed. The redirect is tested inside the app; on the real address it is checked at go-live."
  de: "Hier gab es wenig zu überstimmen. Ich habe die Story auf das begrenzt, was die App selbst tut; das Zertifikat gehört zum Hosting. Die abschließende Abnahme fand, dass bei einem Serverfehler in Produktion die HTTPS-Anweisung und die Sicherheits-Header fehlten; das ist behoben. Die Umleitung ist innerhalb der App getestet; unter der echten Adresse wird sie zum Livegang geprüft."
introducedIn: WZ-0.5.0
source: docs/user-stories/108-https-tls-in-production.md
---
