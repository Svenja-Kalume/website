---
title:
  en: "Backup, and a restore that keeps the numbers right"
  de: "Sicherung und eine Wiederherstellung, bei der die Nummern stimmen"
case: wurzel
asA:
  en: "a landscaping business owner"
  de: "GaLaBau-Betriebsinhaber"
iWant:
  en: "the data and its key backed up, and a written way to restore them"
  de: "dass die Daten und ihr Schlüssel gesichert sind und es einen schriftlichen Weg zur Wiederherstellung gibt"
soThat:
  en: "a broken release, a hosting fault or a mistake never loses my customers, offers and invoices"
  de: "ein misslungenes Release, eine Störung beim Hoster oder ein Versehen mich nie Kunden, Angebote und Rechnungen kostet"
requirement: WZ-R-24
acceptanceCriteria:
  en:
    - "Once a month an encrypted copy of the database is stored apart from the host; it opens only with the owner's own key and is gone after 90 days"
    - "After a restore the records of the backup's moment are readable, and sent documents open and download"
    - "The guide has every document sent since the backup re-entered against its PDF, with the same number"
    - "A restore is tried once on the host before real customer data is entered"
  de:
    - "Einmal im Monat wird eine verschlüsselte Kopie der Datenbank getrennt vom Server abgelegt; sie lässt sich nur mit dem eigenen Schlüssel des Inhabers öffnen und ist nach 90 Tagen weg"
    - "Nach einer Wiederherstellung sind die Daten vom Zeitpunkt der Sicherung lesbar, und verschickte Dokumente lassen sich öffnen und herunterladen"
    - "Die Anleitung lässt jedes seit der Sicherung verschickte Dokument anhand seines PDFs neu erfassen, mit derselben Nummer"
    - "Eine Wiederherstellung wird einmal auf dem Server geprobt, bevor echte Kundendaten erfasst werden"
bpmn: WZ-restore
adr: [WZ-BDR-33]
codeUrl: Server/Backup/MonthlyBackupService.cs
status: done
aiContribution:
  en: "The plan I had approved a day earlier contradicted four standing rules about sent invoices, and it had no rule at all for offers, so a number a customer already holds could have been used again. The consistency check found both. The AI recommended writing the exception down, matching the numbers and treating offers alike, and I accepted; what makes it workable is that I keep the sent PDFs anyway. The last criterion is open: the rehearsal needs the real host and belongs to go-live."
  de: "Der Plan, den ich einen Tag zuvor freigegeben hatte, widersprach vier geltenden Regeln zu verschickten Rechnungen und hatte für Angebote gar keine, sodass eine Nummer, die ein Kunde schon hat, erneut hätte vergeben werden können. Beides fand die Konsistenzprüfung. Die KI empfahl, die Ausnahme aufzuschreiben, die Nummern abzugleichen und Angebote genauso zu behandeln, und ich habe zugestimmt; praktikabel ist das, weil ich die verschickten PDFs ohnehin aufbewahre. Das letzte Kriterium ist offen: Die Probe braucht den echten Server und gehört zum Livegang."
introducedIn: WZ-0.5.0
source: docs/user-stories/156-production-backup-and-restore.md
---
