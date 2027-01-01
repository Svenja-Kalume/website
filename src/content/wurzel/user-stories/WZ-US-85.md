---
title:
  en: "One login protects the whole app"
  de: "Eine Anmeldung schützt die ganze App"
case: wurzel
asA:
  en: "a landscaping business owner"
  de: "GaLaBau-Betriebsinhaber"
iWant:
  en: "the app and every endpoint behind it to require my login"
  de: "dass die App und jeder Endpunkt dahinter meine Anmeldung verlangen"
soThat:
  en: "nobody who finds the public address can read or change my customers, offers and invoices"
  de: "niemand, der die öffentliche Adresse findet, meine Kunden, Angebote und Rechnungen lesen oder ändern kann"
requirement: WZ-R-22
acceptanceCriteria:
  en:
    - "Without a login, every page shows Anmelden and every direct call returns no data and changes nothing"
    - "A wrong name or password shows one message that does not say which was wrong; five failures in a row lock the login for 15 minutes"
    - "Abmelden saves an unsaved change first; a change that cannot be saved asks whether to leave or stay"
    - "A login lasts 30 days on its device and is renewed by use; replacing the password ends every login everywhere"
    - "Without a configured account the app does not start, and says why"
  de:
    - "Ohne Anmeldung zeigt jede Seite Anmelden, und jeder direkte Aufruf liefert keine Daten und ändert nichts"
    - "Ein falscher Name oder ein falsches Passwort zeigt eine Meldung, die nicht verrät, was falsch war; fünf Fehlversuche in Folge sperren die Anmeldung für 15 Minuten"
    - "Abmelden speichert eine ungespeicherte Änderung zuerst; lässt sie sich nicht speichern, fragt die App, ob man verlassen oder bleiben möchte"
    - "Eine Anmeldung gilt 30 Tage auf ihrem Gerät und verlängert sich durch Nutzung; ein neues Passwort beendet jede Anmeldung auf allen Geräten"
    - "Ohne eingerichtetes Konto startet die App nicht und sagt, warum"
bpmn: WZ-owner-login
codeUrl: Server/Authentication/AuthController.cs
status: done
aiContribution:
  en: "The AI had written a table claiming that every transition of this story was answered, and I had approved it. The readiness check then found two that were not: what happens at Abmelden to a change that cannot be saved, and what happens to a second open tab. The AI proposed an answer to each and I took both. In delivery, the acceptance check found that nothing proved the login survives a browser restart, and renewing the login on every single request broke eleven browser tests — it now renews once the login is an hour old."
  de: "Die KI hatte eine Tabelle geschrieben, nach der jeder Übergang dieser Story geklärt war, und ich hatte sie freigegeben. Die Readiness-Prüfung fand dann zwei ungeklärte: was beim Abmelden mit einer Änderung passiert, die sich nicht speichern lässt, und was mit einem zweiten offenen Tab. Für beide schlug die KI eine Antwort vor, und ich habe beide übernommen. Bei der Umsetzung fand die Abnahme, dass nichts belegte, dass die Anmeldung einen Browser-Neustart übersteht, und das Verlängern bei jeder einzelnen Anfrage ließ elf Browsertests scheitern — verlängert wird jetzt, sobald die Anmeldung eine Stunde alt ist."
introducedIn: WZ-0.5.0
source: docs/user-stories/155-owner-login-protects-the-api.md
---
