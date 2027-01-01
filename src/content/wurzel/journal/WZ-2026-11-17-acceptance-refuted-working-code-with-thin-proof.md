---
title:
  en: "The code worked, the proof did not"
  de: "Der Code funktionierte, der Beleg nicht"
date: 2026-11-17
summary:
  en: "Two of four security stories were sent back although nothing in them was broken. Their tests proved less than the stories promised."
  de: "Zwei von vier Sicherheits-Stories gingen zurück, obwohl nichts daran kaputt war. Ihre Tests belegten weniger, als die Stories versprachen."
case: wurzel
iteration: WZ-0.5.0
tags: [testing, ai-driven]
draft: false
body:
  en:
    - "Four security stories were delivered in one run: the login, the encryption of customer data, the encryption of sent documents, and a check for vulnerable packages. An AI agent builds each story. Then a second one goes through the criteria, and a third tries to disprove every “met”."
    - "The customer data story encrypted the right fields, and every test was green. It still came back. It promised that every screen and document looks the same as before, but only the data interface and the offer PDF had been tested. It promised that nothing else is encrypted, and had looked at three fields. The next round added the missing previews and screens, and a test that walks through every column of the database file."
    - "The package check had been proven once, by hand, and recorded in one sentence. A second round turned that into a self-test that runs in every build. It was still not enough, so the story was held after two attempts, as the rule says, and the open points came to me."
    - "The sent documents story passed the first time. Its agent had been told beforehand what was missing from the other two."
  de:
    - "Vier Sicherheits-Stories wurden in einem Lauf geliefert: die Anmeldung, die Verschlüsselung der Kundendaten, die Verschlüsselung verschickter Dokumente und eine Prüfung auf unsichere Pakete. Jede Story baut ein KI-Agent. Danach geht ein zweiter die Kriterien durch, und ein dritter versucht, jedes „erfüllt“ zu widerlegen."
    - "Die Story zu den Kundendaten verschlüsselte die richtigen Felder, und alle Tests waren grün. Zurück kam sie trotzdem. Sie versprach, dass jeder Bildschirm und jedes Dokument aussieht wie zuvor, getestet waren aber nur die Datenschnittstelle und das Angebots-PDF. Sie versprach, dass sonst nichts verschlüsselt wird, und hatte drei Felder angesehen. Die nächste Runde ergänzte die fehlenden Vorschauen und Bildschirme und einen Test, der jede Spalte der Datenbankdatei durchgeht."
    - "Die Paketprüfung war einmal von Hand belegt worden, festgehalten in einem Satz. Eine zweite Runde machte daraus einen Selbsttest, der in jedem Build läuft. Das reichte immer noch nicht, also wurde die Story nach zwei Versuchen zurückgehalten, wie es die Regel vorsieht, und die offenen Punkte kamen zu mir."
    - "Die Story zu den verschickten Dokumenten bestand beim ersten Mal. Ihrem Agenten war vorher gesagt worden, was bei den beiden anderen gefehlt hatte."
---
