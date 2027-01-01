---
title:
  en: "After a restore, every sent document is re-entered against its PDF"
  de: "Nach einer Wiederherstellung wird jedes verschickte Dokument anhand seines PDFs neu erfasst"
case: wurzel
status: accepted
date: 2026-10-29
relatedRequirements: [WZ-R-24]
context:
  en:
    - "Restoring a backup removes every invoice and offer sent since it was made, while the customers still hold their PDFs. The next new document would then reuse a number a customer already has."
    - "The plan I had approved was to re-enter the invoices and date them on the restore day. The consistency check showed that this contradicted four accepted rules, among them that a sent invoice is always shown as the customer received it. It also had no rule for offers."
  de:
    - "Eine Wiederherstellung entfernt jede Rechnung und jedes Angebot, die seit der Sicherung verschickt wurden, während die Kunden ihre PDFs weiter in der Hand haben. Das nächste neue Dokument bekäme dann eine Nummer, die ein Kunde schon hat."
    - "Der Plan, den ich freigegeben hatte, war, die Rechnungen neu zu erfassen und auf den Tag der Wiederherstellung zu datieren. Die Konsistenzprüfung zeigte, dass das vier geltenden Regeln widersprach, darunter der, dass eine verschickte Rechnung immer so gezeigt wird, wie der Kunde sie erhalten hat. Für Angebote fehlte außerdem jede Regel."
decision:
  en:
    - "Before anything new is written, I re-enter every invoice and offer sent since the backup by hand, in the original order, each checked against its downloaded PDF. The numbers must match, so a deleted draft is created and deleted again, and a cancellation is repeated. The downloaded PDF stays the valid document."
  de:
    - "Bevor etwas Neues geschrieben wird, erfasse ich jede seit der Sicherung verschickte Rechnung und jedes Angebot von Hand neu, in der ursprünglichen Reihenfolge und jeweils gegen das heruntergeladene PDF geprüft. Die Nummern müssen übereinstimmen, deshalb wird ein gelöschter Entwurf erneut angelegt und gelöscht und eine Stornierung wiederholt. Gültig bleibt das heruntergeladene PDF."
consequences:
  en:
    - "No number a customer holds is used twice, and the app needs no extra feature for a restore. For these documents the app's copy is a re-entry, not the sent document — the one written exception to the rule that a frozen invoice is shown as it was sent."
  de:
    - "Keine Nummer, die ein Kunde hat, wird zweimal vergeben, und die App braucht für eine Wiederherstellung keine eigene Funktion. Für diese Dokumente ist die Kopie in der App eine Neuerfassung und nicht das verschickte Dokument — die eine schriftliche Ausnahme von der Regel, dass eine eingefrorene Rechnung so gezeigt wird, wie sie verschickt wurde."
introducedIn: WZ-0.5.0
source: docs/decisions/business/bdr-0033-after-a-restore-sent-documents-are-re-entered-against-their-pdfs.md
---
