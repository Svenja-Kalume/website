---
title:
  en: "Logging in and out"
  de: "An- und Abmelden"
case: wurzel
type: mermaid
tool: Mermaid
caption:
  en: "Logging out is where the login meets autosave. The readiness check found the branch for a change that cannot be saved missing from the story I had already approved."
  de: "Beim Abmelden trifft die Anmeldung auf das automatische Speichern. Der Zweig für eine Änderung, die sich nicht speichern lässt, fehlte in der Story, die ich schon freigegeben hatte; gefunden hat ihn die Readiness-Prüfung."
introducedIn: WZ-0.5.0
source: docs/user-stories/155-owner-login-protects-the-api.md
code:
  en: |
    flowchart TD
      A[Any page or endpoint] --> B{Logged in?}
      B -- no --> C[Login page, no data]
      C --> D{Name and password right?}
      D -- no --> E{Fifth failure in a row?}
      E -- no --> C
      E -- yes --> F[Login refused for 15 minutes]
      D -- yes --> G[App opens]
      B -- yes --> G
      G --> H[Log out]
      H --> I{Unsaved change?}
      I -- no --> C
      I -- valid --> J{Save succeeds?}
      J -- yes --> C
      J -- no --> G
      I -- not valid --> K{Leave or stay?}
      K -- leave, change dropped --> C
      K -- stay --> G
  de: |
    flowchart TD
      A[Jede Seite, jeder Endpunkt] --> B{Angemeldet?}
      B -- nein --> C[Anmeldeseite, keine Daten]
      C --> D{Name und Passwort richtig?}
      D -- nein --> E{Fünfter Fehlversuch in Folge?}
      E -- nein --> C
      E -- ja --> F[Anmeldung 15 Minuten gesperrt]
      D -- ja --> G[App öffnet sich]
      B -- ja --> G
      G --> H[Abmelden]
      H --> I{Ungespeicherte Änderung?}
      I -- nein --> C
      I -- gültig --> J{Speichern gelingt?}
      J -- ja --> C
      J -- nein --> G
      I -- ungültig --> K{Verlassen oder bleiben?}
      K -- verlassen, Änderung verworfen --> C
      K -- bleiben --> G
---
