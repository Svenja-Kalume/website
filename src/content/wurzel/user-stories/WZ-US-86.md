---
title:
  en: "Customer and company data is encrypted in the database"
  de: "Kunden- und Firmendaten sind in der Datenbank verschlüsselt"
case: wurzel
asA:
  en: "a landscaping business owner"
  de: "GaLaBau-Betriebsinhaber"
iWant:
  en: "the personal data I store to be unreadable in the raw database file"
  de: "dass die gespeicherten personenbezogenen Daten in der rohen Datenbankdatei nicht lesbar sind"
soThat:
  en: "a stolen backup or a compromised hosting account exposes no names, addresses, tax or bank details"
  de: "eine gestohlene Sicherung oder ein kompromittiertes Hosting-Konto keine Namen, Adressen, Steuer- oder Bankdaten preisgibt"
requirement: WZ-R-22
acceptanceCriteria:
  en:
    - "In the raw file, none of these can be read: customer name, address, contact and notes; a project's name and site address; the subject of offers and invoices; the company settings"
    - "Every screen, preview and PDF shows these values exactly as before, and the customer list keeps its order"
    - "Numbers, dates, amounts and the other settings stay as they are"
    - "Without a valid key the app does not start, and says why"
    - "The database starts afresh with these fields encrypted; no existing data is converted"
  de:
    - "In der rohen Datei ist nichts davon lesbar: Name, Adresse, Kontakt und Notizen eines Kunden; Name und Adresse eines Projekts; der Betreff von Angeboten und Rechnungen; die Firmeneinstellungen"
    - "Jeder Bildschirm, jede Vorschau und jedes PDF zeigt diese Werte genau wie zuvor, und die Kundenliste behält ihre Reihenfolge"
    - "Nummern, Daten, Beträge und die übrigen Einstellungen bleiben, wie sie sind"
    - "Ohne gültigen Schlüssel startet die App nicht und sagt, warum"
    - "Die Datenbank beginnt neu mit verschlüsselten Feldern; vorhandene Daten werden nicht umgewandelt"
bpmn: WZ-encryption-at-rest
codeUrl: Server/Data/Encryption/EncryptedColumns.cs
status: done
aiContribution:
  en: "The AI recommended converting all existing data; I decided to start with an empty database, because nothing entered so far is kept. Otherwise the scope kept growing: company settings and site addresses came in at my decision. The last gap was found after my own walk had searched the raw file and found no customer name. The final acceptance pass noticed that a name typed into a subject line was still readable, so subjects and project names are encrypted too."
  de: "Die KI empfahl, alle vorhandenen Daten umzuwandeln; ich habe mich für eine leere Datenbank entschieden, weil nichts bisher Erfasstes behalten wird. Ansonsten wuchs der Umfang immer weiter: Firmeneinstellungen und Projektadressen kamen auf meine Entscheidung dazu. Die letzte Lücke fand sich erst, nachdem ich beim Durchgang selbst die rohe Datei durchsucht und keinen Kundennamen gefunden hatte. Die abschließende Abnahme bemerkte, dass ein in den Betreff getippter Name weiterhin lesbar war — deshalb sind jetzt auch Betreff und Projektname verschlüsselt."
introducedIn: WZ-0.5.0
source: docs/user-stories/103-customer-data-encryption-at-rest.md
---
