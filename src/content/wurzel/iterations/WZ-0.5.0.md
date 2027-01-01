---
title:
  en: "Level 6 — locked and encrypted before it goes public"
  de: "Level 6 — verriegelt und verschlüsselt, bevor es öffentlich wird"
case: wurzel
version: "0.5.0"
level: 6
blocks: ["1", "2", "3"]
order: 6
date: 2027-01-01
summary:
  en: "The app now asks for a login, stores customer data and sent documents encrypted, and can answer what data protection law asks of the business: show a customer everything held about them, restrict them while their invoices must be kept, and delete them afterwards. Deploy, backup and restore are built, and tested as far as a local machine allows. The app is not online yet: go-live moved to 2027, so every check that needs the real host waits for a separate go-live walk. All 17 stories are Done across three blocks, and the level was signed off on 2027-01-01 without that walk."
  de: "Die App verlangt jetzt eine Anmeldung, speichert Kundendaten und verschickte Dokumente verschlüsselt und kann beantworten, was das Datenschutzrecht vom Betrieb verlangt: einem Kunden alles zeigen, was über ihn gespeichert ist, ihn einschränken, solange seine Rechnungen aufbewahrt werden müssen, und ihn danach löschen. Auslieferung, Sicherung und Wiederherstellung sind gebaut und getestet, soweit das auf einem lokalen Rechner geht. Online ist die App noch nicht: Der Livegang wurde auf 2027 verschoben, deshalb wartet jede Prüfung, die den echten Server braucht, auf einen eigenen Durchgang zum Livegang. Alle 17 Stories sind Done, verteilt auf drei Blöcke; abgenommen wurde das Level am 01.01.2027 ohne diesen Durchgang."
processChanges:
  en:
    - "Requirements became numbered records. Each one states a need and a fit criterion, which says how we prove the need is met. Every open story must cite one, and a check fails if it doesn't. Before delivery, the acceptance check now tests the fit criterion as well as the story's own criteria. I reviewed every drafted requirement and had two groups split out of the collective briefs because they were too mixed. One limit: the stories of this level had already been groomed, so their requirements were written afterwards."
  de:
    - "Anforderungen sind jetzt nummerierte Einträge. Jede nennt einen Bedarf und ein Erfüllungskriterium, das sagt, woran wir erkennen, dass er erfüllt ist. Jede offene Story muss eine davon zitieren, sonst schlägt eine Prüfung fehl. Die Abnahme prüft jetzt vor der Lieferung neben den Kriterien der Story auch das Erfüllungskriterium. Ich habe jede entworfene Anforderung geprüft und zwei Gruppen aus den Sammel-Briefings herauslösen lassen, weil diese zu gemischt waren. Eine Grenze: Die Stories dieses Levels waren schon gegroomt, ihre Anforderungen entstanden also nachträglich."
lessons:
  en:
    - "A search only finds what you search for. At the walk I searched the raw database for customer names and found none. The final acceptance check later found a gap: a name typed into a subject line was still readable. The list of protected fields was correct, but personal data can also sit in free text."
  de:
    - "Eine Suche findet nur, wonach man sucht. Beim Durchgang habe ich die rohe Datenbank nach Kundennamen durchsucht und keinen gefunden. Die abschließende Abnahme fand später eine Lücke: Ein in den Betreff getippter Name war weiterhin lesbar. Die Liste der geschützten Felder stimmte, aber personenbezogene Daten können auch im Freitext stehen."
walkFindings: 6
walkFixed: 5
storiesDone: 17
aiContribution:
  en: "In this level I accepted most of what the AI recommended; the overrides were fewer, but they mattered. It wanted to convert all existing data for the encryption; I started with an empty database. It planned a database copy only for some releases; I wanted one for every release, which showed that the app had no version number. Its agents used Berlin time on the server; I decided on UTC, with one exception where the law counts German calendar years. It was also wrong in the open: its table said every open point of the login story was settled, and its own later check found two that were not. It was most useful when comparing one document with all the others. That is how it found a restore plan that broke four of my rules, and a restriction that could have been blocked forever. I had approved both."
  de: "In diesem Level habe ich die meisten Empfehlungen der KI angenommen; überstimmt habe ich sie seltener, aber an wichtigen Stellen. Für die Verschlüsselung wollte sie alle vorhandenen Daten umwandeln; ich habe mit einer leeren Datenbank begonnen. Eine Datenbankkopie plante sie nur für manche Releases; ich wollte eine bei jedem, und dabei zeigte sich, dass die App keine Versionsnummer hatte. Ihre Agenten nahmen auf dem Server Berliner Zeit; ich habe UTC festgelegt, mit einer Ausnahme dort, wo das Gesetz deutsche Kalenderjahre zählt. Sie lag auch nachweislich falsch: Laut ihrer Tabelle war in der Story zur Anmeldung jeder offene Punkt geklärt, und ihre eigene spätere Prüfung fand zwei, die es nicht waren. Am nützlichsten war sie beim Abgleich eines Dokuments mit allen anderen. So fand sie einen Wiederherstellungsplan, der vier meiner Regeln brach, und eine Einschränkung, die für immer hätte blockiert sein können. Beides hatte ich freigegeben."
---
