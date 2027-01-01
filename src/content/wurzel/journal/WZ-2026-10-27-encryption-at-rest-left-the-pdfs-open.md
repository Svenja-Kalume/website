---
title:
  en: "Encrypting the customer table would have left every PDF open"
  de: "Die Kundentabelle zu verschlüsseln hätte jedes PDF offen gelassen"
date: 2026-10-27
summary:
  en: "The approved story for encrypting customer data covered the customer fields, but not the stored offers and invoices that print the same names and addresses. One question while planning the next level brought it up."
  de: "Die freigegebene Story zur Verschlüsselung der Kundendaten umfasste die Kundenfelder, aber nicht die gespeicherten Angebote und Rechnungen, auf denen dieselben Namen und Adressen stehen. Eine Rückfrage bei der Planung des nächsten Levels brachte es ans Licht."
case: wurzel
iteration: WZ-0.5.0
tags: [discovery, decision, offers, invoices]
draft: false
body:
  en:
    - "The story for encrypting customer data was groomed and approved. It would have made names, addresses and contact details unreadable in the database file, so that a stolen copy gives nothing away."
    - "While putting the next level in order, I asked whether there was a story about encrypting personal data at all. To answer, the AI checked what the database really holds. Every offer and invoice I send is stored there as a finished PDF, along with images of its pages. Each one prints the customer's name and address, and my own tax number and bank account. None of it was covered, and the story did not mention it."
    - "The AI offered two options: widen the story or write a new one. I did both. My company settings went into the existing story, and the stored documents got a story of their own, directly after it. I also took back my approval of the first story, because its scope had grown since I gave it."
    - "Nothing had been built yet, so the gap cost nothing. But the story had been checked only against the table I had named, not against every place where the same data is stored."
  de:
    - "Die Story zur Verschlüsselung der Kundendaten war gegroomt und freigegeben. Sie hätte Namen, Adressen und Kontaktdaten in der Datenbankdatei unlesbar gemacht, damit eine gestohlene Kopie nichts verrät."
    - "Beim Ordnen des nächsten Levels fragte ich, ob es überhaupt eine Story zur Verschlüsselung personenbezogener Daten gibt. Um das zu beantworten, sah die KI nach, was wirklich in der Datenbank liegt. Jedes Angebot und jede Rechnung, die ich verschicke, ist dort als fertiges PDF gespeichert, dazu Bilder der Seiten. Auf jedem stehen Name und Adresse des Kunden sowie meine eigene Steuernummer und Bankverbindung. Nichts davon war abgedeckt, und die Story erwähnte es nicht."
    - "Die KI bot zwei Wege an: die Story erweitern oder eine neue schreiben. Ich habe beides getan. Meine Firmeneinstellungen kamen in die bestehende Story, die gespeicherten Dokumente bekamen direkt danach eine eigene. Die Freigabe der ersten Story habe ich zurückgenommen, weil ihr Umfang seither gewachsen war."
    - "Gebaut war noch nichts, die Lücke hat also nichts gekostet. Geprüft worden war die Story aber nur gegen die Tabelle, die ich genannt hatte, und nicht gegen jeden Ort, an dem dieselben Daten liegen."
---
