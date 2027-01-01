---
title:
  en: "After a restore — what has to be redone by hand"
  de: "Nach einer Wiederherstellung — was von Hand nachgeholt wird"
case: wurzel
type: mermaid
tool: Mermaid
caption:
  en: "A backup brings back the data, not what happened since. Two consistency checks found the gaps: numbers a customer already holds, and restrictions that would have been lost without a trace. The procedure is written; rehearsing it on the host belongs to go-live."
  de: "Eine Sicherung bringt die Daten zurück, nicht das, was seither geschah. Zwei Konsistenzprüfungen fanden die Lücken: Nummern, die ein Kunde schon hat, und Einschränkungen, die spurlos verloren gegangen wären. Der Ablauf ist geschrieben; ihn auf dem Server zu proben, gehört zum Livegang."
introducedIn: WZ-0.5.0
source: docs/decisions/business/bdr-0033-after-a-restore-sent-documents-are-re-entered-against-their-pdfs.md
code:
  en: |
    flowchart TD
      A[Close every open tab, take the app offline] --> B[Put the backup in place]
      B --> C[App online again]
      C --> D[Re-enter every offer and invoice sent since, in order]
      D --> E{Number matches the PDF the customer holds?}
      E -- no --> F[Repeat the deleted draft or the cancellation that is missing]
      F --> D
      E -- yes --> G[Redo every restriction and deletion from the request log]
      G --> H[Only now write a new document]
  de: |
    flowchart TD
      A[Alle offenen Tabs schließen, App offline nehmen] --> B[Sicherung einspielen]
      B --> C[App wieder online]
      C --> D[Seither verschickte Angebote und Rechnungen der Reihe nach neu erfassen]
      D --> E{Nummer gleich der im PDF des Kunden?}
      E -- nein --> F[Fehlenden gelöschten Entwurf oder fehlende Stornierung wiederholen]
      F --> D
      E -- ja --> G[Jede Einschränkung und Löschung aus dem Anfragen-Log nachholen]
      G --> H[Erst jetzt ein neues Dokument schreiben]
---
