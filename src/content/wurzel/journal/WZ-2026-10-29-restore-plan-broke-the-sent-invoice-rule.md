---
title:
  en: "The restore plan I approved broke my own invoice rule"
  de: "Der freigegebene Wiederherstellungsplan brach meine eigene Rechnungsregel"
date: 2026-10-29
summary:
  en: "One day after I approved the plan for restoring a backup, a check against all earlier decisions found that it contradicted four of them, and that offers had been forgotten."
  de: "Einen Tag nachdem ich den Plan zur Wiederherstellung einer Sicherung freigegeben hatte, fand eine Prüfung gegen alle früheren Entscheidungen, dass er vier davon widersprach — und dass die Angebote vergessen worden waren."
case: wurzel
iteration: WZ-0.5.0
tags: [discovery, decision, bdr, invoices, offers]
draft: false
body:
  en:
    - "If the database has to be restored from a backup, every invoice sent since then is missing from the app, while the customers still hold their PDFs. The plan I had approved was to enter those invoices again, in their original order and dated on the day of the restore, so that no number is used twice."
    - "The next day the readiness check compared the plan with the whole project. It contradicted four decisions that still applied, among them that a sent invoice is always shown exactly as the customer received it. After a restore, the app would have shown a newly generated document with a different date. Offers had no rule at all, so a new offer could have taken a number a customer already has. Even the right order would not have brought back the right numbers if a draft had been deleted or an invoice cancelled in between."
    - "The AI recommended writing the exception down, matching the numbers and treating offers like invoices. I accepted all three. What makes it workable is something I do anyway: I keep every PDF I send. So each document is entered again by hand and checked against its PDF, and the PDF stays the valid document. This is now a business decision record (BDR), and the one written exception to the rule."
    - "The app itself does not change. But neither my approval nor the review before it had noticed that the plan went against rules I had set myself."
  de:
    - "Muss die Datenbank aus einer Sicherung wiederhergestellt werden, fehlt in der App jede seither verschickte Rechnung, während die Kunden ihre PDFs weiter haben. Der Plan, den ich freigegeben hatte: diese Rechnungen in der ursprünglichen Reihenfolge neu erfassen, datiert auf den Tag der Wiederherstellung, damit keine Nummer doppelt vergeben wird."
    - "Am nächsten Tag verglich die Readiness-Prüfung den Plan mit dem gesamten Projekt. Er widersprach vier geltenden Entscheidungen, darunter der, dass eine verschickte Rechnung immer genau so gezeigt wird, wie der Kunde sie erhalten hat. Nach einer Wiederherstellung hätte die App ein neu erzeugtes Dokument mit anderem Datum gezeigt. Für Angebote gab es gar keine Regel, ein neues Angebot hätte also eine Nummer bekommen können, die ein Kunde schon hat. Und selbst die richtige Reihenfolge hätte nicht die richtigen Nummern ergeben, wenn zwischendurch ein Entwurf gelöscht oder eine Rechnung storniert worden war."
    - "Die KI empfahl, die Ausnahme aufzuschreiben, die Nummern abzugleichen und Angebote wie Rechnungen zu behandeln. Ich habe alle drei Vorschläge angenommen. Praktikabel wird das durch etwas, das ich ohnehin tue: Ich bewahre jedes verschickte PDF auf. Jedes Dokument wird also von Hand neu erfasst und gegen sein PDF geprüft, und gültig bleibt das PDF. Das ist jetzt als Geschäftsentscheidung (Business Decision Record, BDR) festgehalten, als die eine schriftliche Ausnahme von der Regel."
    - "Die App selbst ändert sich nicht. Aber weder meine Freigabe noch die Prüfung davor hatte bemerkt, dass der Plan Regeln widersprach, die ich selbst aufgestellt hatte."
---
