---
title:
  en: "The build stops on a vulnerable package"
  de: "Der Build stoppt bei einem unsicheren Paket"
case: wurzel
asA:
  en: "the operator of the app"
  de: "Betreiber der App"
iWant:
  en: "every build to check all packages for known vulnerabilities, and updates to arrive as pull requests"
  de: "dass jeder Build alle Pakete auf bekannte Schwachstellen prüft und Updates als Pull Requests ankommen"
soThat:
  en: "the public app never runs on a dependency with a published exploit"
  de: "die öffentliche App nie auf einer Abhängigkeit mit veröffentlichter Schwachstelle läuft"
requirement: WZ-R-24
acceptanceCriteria:
  en:
    - "A high or critical vulnerability turns the check red, including in packages that other packages pull in"
    - "A low or moderate one is listed and the check stays green"
    - "One without a fix may pass only with the owner's approval and a recorded reason"
    - "Update pull requests run the same checks and are never merged automatically"
  de:
    - "Eine hohe oder kritische Schwachstelle färbt die Prüfung rot, auch in Paketen, die andere Pakete mitbringen"
    - "Eine niedrige oder mittlere wird aufgeführt, und die Prüfung bleibt grün"
    - "Eine ohne verfügbare Korrektur darf nur mit Freigabe des Inhabers und festgehaltener Begründung durch"
    - "Update-Pull-Requests durchlaufen dieselben Prüfungen und werden nie automatisch übernommen"
codeUrl: .github/scripts/dependency-audit.sh
status: done
aiContribution:
  en: "The readiness check showed that one criterion was simply false: an update that only touches a build step would not have run the checks the story promised. I had the checks widened rather than the promise weakened. The first proof of the audit was one sentence about a manual try, and the story was held twice until a self-test with deliberately vulnerable sample projects ran in every build. Update pull requests from the real service are not proven yet; at the walk, installing it was still my task."
  de: "Die Readiness-Prüfung zeigte, dass ein Kriterium schlicht falsch war: Ein Update, das nur einen Build-Schritt betrifft, hätte die versprochenen Prüfungen gar nicht ausgelöst. Ich ließ die Prüfungen erweitern, statt das Versprechen abzuschwächen. Der erste Beleg für die Paketprüfung war ein Satz über einen Versuch von Hand, und die Story wurde zweimal zurückgehalten, bis ein Selbsttest mit absichtlich unsicheren Beispielprojekten in jedem Build lief. Update-Pull-Requests des echten Dienstes sind noch nicht belegt; beim Durchgang stand dessen Installation durch mich noch aus."
introducedIn: WZ-0.5.0
source: docs/user-stories/162-dependency-vulnerability-scanning.md
---
