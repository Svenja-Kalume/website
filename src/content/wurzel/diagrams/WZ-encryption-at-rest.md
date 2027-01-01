---
title:
  en: "What is encrypted in the database"
  de: "Was in der Datenbank verschlüsselt ist"
case: wurzel
type: mermaid
tool: Mermaid
caption:
  en: "The first approved version covered only the customer fields. The same names and addresses are also printed in every stored PDF, and a name can be typed into a subject line — so the boundary moved three times before it held."
  de: "Die erste freigegebene Fassung umfasste nur die Kundenfelder. Dieselben Namen und Adressen stehen aber auch in jedem gespeicherten PDF, und ein Name lässt sich in einen Betreff tippen — die Grenze hat sich deshalb dreimal verschoben, bis sie hielt."
introducedIn: WZ-0.5.0
source: docs/user-stories/103-customer-data-encryption-at-rest.md
code:
  en: |
    flowchart LR
      K[Key, kept outside the repository] --> X{{Encrypt on save, decrypt on read}}
      subgraph E[Encrypted in the database file]
        C[Customer: name, address, contact, notes]
        P[Project: name and site address]
        S[Subject of offers and invoices]
        F[Company settings: contact, tax, bank]
        D[Sent documents: PDF and page images]
      end
      subgraph O[Stays readable]
        N[Numbers, dates, amounts, position texts]
      end
      X --> E
      E --> V[Screens and downloads look as before]
      O --> V
  de: |
    flowchart LR
      K[Schlüssel, außerhalb des Repositorys] --> X{{Beim Speichern ver-, beim Lesen entschlüsseln}}
      subgraph E[In der Datenbankdatei verschlüsselt]
        C[Kunde: Name, Adresse, Kontakt, Notizen]
        P[Projekt: Name und Adresse]
        S[Betreff von Angeboten und Rechnungen]
        F[Firmeneinstellungen: Kontakt, Steuer, Bank]
        D[Verschickte Dokumente: PDF und Seitenbilder]
      end
      subgraph O[Bleibt lesbar]
        N[Nummern, Daten, Beträge, Positionstexte]
      end
      X --> E
      E --> V[Bildschirme und Downloads sehen aus wie zuvor]
      O --> V
---
