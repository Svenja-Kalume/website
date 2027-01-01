---
title:
  en: "Sent offers and invoices are encrypted too"
  de: "Auch verschickte Angebote und Rechnungen sind verschlüsselt"
case: wurzel
asA:
  en: "a landscaping business owner"
  de: "GaLaBau-Betriebsinhaber"
iWant:
  en: "the stored PDFs and page images of sent documents encrypted"
  de: "dass die gespeicherten PDFs und Seitenbilder verschickter Dokumente verschlüsselt sind"
soThat:
  en: "a leaked database file does not expose my customers through the documents I sent them"
  de: "eine geleakte Datenbankdatei meine Kunden nicht über die Dokumente preisgibt, die ich ihnen geschickt habe"
requirement: WZ-R-22
acceptanceCriteria:
  en:
    - "The PDF and the page images of an exported offer or invoice cannot be read in the raw database file"
    - "The app shows the same pages as at export, also for a cancelled invoice"
    - "The downloaded PDF is byte for byte the one made at export"
  de:
    - "PDF und Seitenbilder eines exportierten Angebots oder einer Rechnung sind in der rohen Datenbankdatei nicht lesbar"
    - "Die App zeigt dieselben Seiten wie beim Export, auch bei einer stornierten Rechnung"
    - "Das heruntergeladene PDF ist Byte für Byte das beim Export erzeugte"
bpmn: WZ-encryption-at-rest
codeUrl: Server/Data/Encryption/EncryptedBytesConverter.cs
status: done
aiContribution:
  en: "This story exists because of a question. The story for encrypting customer data was approved and did not mention the PDFs. I asked whether personal data was covered at all; checking that, the AI found that every sent document is stored in plain form with the same names and addresses on it. It offered to widen the story or to add one. I did both: the company settings went into the existing story, the documents became this one."
  de: "Diese Story gibt es wegen einer Rückfrage. Die Story zur Verschlüsselung der Kundendaten war freigegeben und erwähnte die PDFs nicht. Ich fragte, ob personenbezogene Daten überhaupt abgedeckt sind; beim Nachsehen fand die KI, dass jedes verschickte Dokument unverschlüsselt gespeichert wird, mit denselben Namen und Adressen darauf. Sie bot an, die Story zu erweitern oder eine neue anzulegen. Ich habe beides getan: Die Firmeneinstellungen kamen in die bestehende Story, die Dokumente wurden diese hier."
introducedIn: WZ-0.5.0
source: docs/user-stories/164-exported-document-encryption-at-rest.md
---
