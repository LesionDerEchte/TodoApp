## TodoApp - SE Übung 4 (Praktisches Arbeiten mit Git)

## Szenario 1: Ein neues Projekt erstellen

* **Unterschied zwischen Working Directory, Staging Area und Repository:**
  * **Working Directory:** Das lokale Arbeitsverzeichnis auf der Festplatte, in dem Dateien erstellt und bearbeitet werden.
  * **Staging Area (Index):** Ein Zwischenspeicher, in dem Änderungen für den nächsten Commit vorgemerkt werden.
  * **Repository (.git-Ordner):** Die lokale Datenbank, in der alle Commits, Branches und die gesamte Versionshistorie dauerhaft gespeichert sind.
* **Warum müssen Dateien vor einem Commit mit `git add` vorgemerkt werden?**
  Dadurch lässt sich gezielt auswählen, welche Änderungen in den nächsten Commit einfließen sollen. Man kann unfertige oder thematisch getrennte Änderungen aufteilen und saubere, logisch zusammenhängende Commits erstellen.
* **Welche Informationen werden in einem Commit gespeichert?**
  Ein Snapshot des aktuellen Projektzustands (veränderte Dateien), ein Verweis auf den vorherigen Commit (Parent-Commit), Autor und Commit-Ersteller (Name & E-Mail), Zeitstempel, die Commit-Nachricht sowie ein eindeutiger SHA-1-Hash zur Identifikation.

## Szenario 2: Änderungen nachvollziehen

* **Was zeigt `git diff` an?**
  `git diff` zeigt die zeilenweisen Unterschiede zwischen dem aktuellen Working Directory und der Staging Area an (also alle noch nicht gestagten Änderungen).
* **Worin unterscheiden sich `git diff` und `git diff --staged`?**
  `git diff` zeigt ungestagte Änderungen im Working Directory, während `git diff --staged` (bzw. `--cached`) die Unterschiede zwischen der Staging Area und dem letzten Commit anzeigt.
* **Warum sind aussagekräftige Commit-Nachrichten wichtig?**
  Sie machen die Projekthistorie für Teammitglieder und einen selbst nachvollziehbar, erklären das *Warum* hinter einer Änderung und erleichtern später das Auffinden von Bugs oder das Zurücksetzen bestimmter Änderungen.

## Szenario 3: Einen Fehler rückgängig machen

* **Unterschied zwischen `git restore` und `git restore --staged`:**
  `git restore <datei>` verwirft ungespeicherte Änderungen im Working Directory und setzt die Datei auf den Stand des letzten Commits (bzw. der Staging Area) zurück. `git restore --staged <datei>` entfernt die Datei lediglich aus der Staging Area, behält die Änderungen im Working Directory aber bei.
* **Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?**
  Alle lokalen Änderungen im Working Directory, die noch nicht in der Staging Area oder in einem Commit gesichert wurden, gehen unwiederbringlich verloren.

## Szenario 4: Ein neues Feature entwickeln (Branching)

* **Warum verwendet man Branches?**
  Branches ermöglichen es, neue Features, Bugfixes oder Experimente isoliert vom stabilen Hauptentwicklungszweig (`main`) zu entwickeln.
* **Was passiert mit den Dateien beim Wechsel zwischen Branches?**
  Git aktualisiert die Dateien im Working Directory automatisch so, dass sie exakt dem letzten Commit-Stand des gewählten Branches entsprechen.
* **Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?**
  Der Hauptbranch (`main`) bleibt jederzeit lauffähig und frei von unfertigem Code, mehrere Entwickler können parallel ohne gegenseitige Störungen arbeiten und Änderungen lassen sich vor dem Zusammenführen gezielt prüfen.

## Szenario 5: Das neue Feature integrieren (Merge)

* **Was passiert bei einem Merge?**
  Die Änderungen und die Commit-Historie eines Quell-Branches werden in einen Ziel-Branch (z. B. `main`) integriert.
* **Was versteht man unter einem Fast-Forward-Merge?**
  Wenn sich der Ziel-Branch seit der Abzweigung des Feature-Branches nicht weiterentwickelt hat, muss Git keinen eigenen Merge-Commit erzeugen, sondern schiebt den Zeiger des Ziel-Branches einfach direkt auf den neuesten Commit des Feature-Branches vor.
* **Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?**
  Da alle Commits des Feature-Branches nun Teil der Historie des Ziel-Branches sind, gehen beim Löschen des Branch-Zeigers keine Daten verloren und das Repository bleibt übersichtlich.

## Szenario 6: Einen Merge-Konflikt lösen

* **Wann entsteht ein Merge-Konflikt?**
  Wenn zwei zusammenzuführende Branches dieselben Zeilen in derselben Datei unterschiedlich geändert haben (oder eine Datei in einem Branch geändert und im anderen gelöscht wurde) und Git nicht automatisch entscheiden kann, welche Version gültig ist.
* **Wie kennzeichnet Git widersprüchliche Änderungen?**
  Git fügt Konflikt-Marker direkt in die betroffene Datei ein: `<<<<<<< HEAD` markiert den Stand des aktuellen Branches, `=======` trennt die beiden Versionen und `>>>>>>> <branch-name>` markiert den Stand des einzubindenden Branches.
* **Wie kann ein Merge-Konflikt aufgelöst werden?**
  Man öffnet die Datei, entscheidet sich für eine der Versionen (oder kombiniert beide), entfernt alle Konflikt-Marker (`<<<<<<<`, `=======`, `>>>>>>>`), markiert die Datei mit `git add` als gelöst und schließt den Vorgang mit `git commit` ab.

## Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren

* **Wie funktioniert `git revert`?**
  `git revert` analysiert die Änderungen eines bestimmten Commits, kehrt diese genau um und erstellt daraus einen neuen Commit.
* **Warum wird beim Revert ein neuer Commit erzeugt?**
  Dadurch bleibt die bisherige Commit-Historie vollständig erhalten und unverändert, was besonders bei bereits geteilten Remote-Repositories wichtig ist, um Konflikte bei anderen Entwicklern zu vermeiden.
* **Unterschied zwischen `git revert` und `git reset`:**
  `git revert` macht Änderungen sicher durch einen neuen Gegen-Commit rückgängig, ohne die Historie umzuschreiben. `git reset` hingegen setzt den Branch-Zeiger zurück und löscht nachfolgende Commits aus der Historie (sollte nur lokal verwendet werden).

## Szenario 8: Änderungen vorübergehend sichern (Stashing)

* **Wozu dient `git stash`?**
  `git stash` legt unfertige, noch nicht committete Änderungen aus dem Working Directory und der Staging Area vorübergehend auf einem Zwischenspeicher-Stapel ab und stellt ein sauberes Working Directory her.
* **Wann ist Stashing sinnvoll?**
  Wenn man mitten in einer unfertigen Aufgabe steckt, aber sofort auf einen anderen Branch wechseln muss (z. B. für einen dringenden Bugfix) und keinen halbfertigen Zwischen-Commit erstellen möchte.
* **Unterschied zwischen `git stash apply` und `git stash pop`:**
  Beide wenden die gesicherten Änderungen wieder auf das Working Directory an. `git stash pop` löscht den Eintrag anschließend aus dem Stash-Speicher, während `git stash apply` ihn im Stash behält (z. B. um ihn auf mehreren Branches anzuwenden).

## Szenario 9: Mit einem Remote-Repository arbeiten

* **Unterschied zwischen einem lokalen und einem Remote-Repository:**
  Das lokale Repository liegt direkt auf dem eigenen Rechner und ermöglicht schnelles, offline-fähiges Arbeiten. Das Remote-Repository liegt auf einem zentralen Server (z. B. GitHub/GitLab) und dient als gemeinsame Austauschplattform für das Team.
* **Worin unterscheiden sich `git fetch` und `git pull`?**
  `git fetch` lädt neue Commits und Branches vom Remote-Repository herunter, ohne sie mit dem lokalen Arbeitsstand zu verschmelzen. `git pull` führt `git fetch` und direkt danach `git merge` aus, übernimmt die Änderungen also sofort in den aktuellen Branch.
* **Was passiert bei `git push`?**
  Lokale Commits und Branches, die auf dem Server noch fehlen, werden an das Remote-Repository übertragen und der Remote-Branch-Zeiger wird aktualisiert.

## Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Requests)

* **Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?**
  Jeder Entwickler klont das zentrale Remote-Repository, entwickelt seine Aufgaben isoliert auf eigenen Feature-Branches und synchronisiert fertige Änderungen über Push, Pull Requests und Pull mit dem Team.
* **Welche Aufgabe haben Pull Requests bzw. Merge Requests?**
  Sie dienen als strukturierter Übergabe- und Prüfprozess vor dem Mergen in den Hauptbranch: Teammitglieder können den Code einsehen (Code Review), kommentieren, automatisierte Tests abwarten und die Änderungen gezielt freigeben.
* **Warum sollte der Hauptbranch (`main`) möglichst stabil bleiben?**
  Weil `main` die produktive bzw. jederzeit auslieferbare Referenzversion des Projekts darstellt und alle Teammitglieder ihre neuen Feature-Branches von einem funktionierenden Stand abzweigen müssen.
