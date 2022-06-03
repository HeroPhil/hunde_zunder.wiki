# Github
Dieses Github hostet das Git Repository für das "Hunde Zunder"-Projekt der Gruppe Karotten-Kameraden des DHBW Mannheim Kurses WWI19SEB - Entwicklung mobiler Applikationen.
Es dient neben der Versionskontrolle auch der Dokumentation der Software (dieses Wiki), sowie dem Projektmanagement (Kanban-board). Außerdem sorgt eine CICD Pipeline für automatisierte Builds und Deployments.

## Wiki
Dieses Wiki dient der Dokumentation des Gesamtkonzeptes als auch der Dokumentation einzelner Codeabschnitte des Front- & Backends, sowie der Datenstruktur.

## Kanban-Board
Das Kanban-Board dient der Übersicht über alle Aufgaben im Zusammenhang mit diesem Projekt. Es ist in 5 Spalten unterteilt:
1. ToDo
> Erfasst alle neuen Issues, die in Zukunft bearbeitet werden müssen.
2. In progress
>  Erfasst alle Issues, die gerade von einem Entwickler bearbeitet werden.
3. Review in progress
> Erfasst alle Issues, die bereits bearbeitet wurden allerdings noch von einem anderen Entwickler geprüft werden müssen.
4. Reviewer approved
> Erfasst alle Issues, die bereits von einem anderen Entwickler geprüft wurden und bei dem nächsten Team Meeting auf Done gesetzt werden können.
5. Done
> Erfasst alle Issues, die bearbeitet wurden und nach einem Review als erledigt eingestuft wurden.

### Issues
Issues können von jedem Teammitglied erstellt und bearbeitet werden. Jedes Issue soll dabei mindestens einer Person zugewiesen, mit entsprechende Tags versehen und einem Milestone zugewiesen sein. Außerdem sollte jedes Issue beim Erstellen eine Beschreibung der Aufgabe oder des Problems erhalten. Reviews sollten ebenfalls kommentiert werden. Die Milestones dienen dabei zum setzten von Deadlines und werden nach Absprache mit allen Teammitgliedern von der Projektleitung definiert und erstellt.

## CICD-Pipline
Die CICD-Pipeline wird mit Github-Actions durchgeführt. Durch vordefiniert Konfigurationsdateien in .github/workflows werden Dockercontainer generiert welche auf folgende 2 Trigger reagieren:
1. Pull-Requests
> Jeder Pull-Request läuft automatisch durch die CICD-Pipeline. Dabei wird das Frontend auf Firebase Hosting deployed.
2. Merge into branch/main
> Wird ein Merge-Commit in den main-branch durchgeführt wird die CICD ebenfalls ausgelöst. Dabei wird das Frontend auf Firebase Hosting deployed.

### Jobs und Steps
tbd
<!-- Auszug dem Repo KinoCinema:
(Die Pipeline besteht aus 4 Jobs, je 2 pro Front-/Backend. Jeder Job beginnt mit einem Checkout, sowie einem npm clean install.)
#### Frontend
* test_frontend
  * ESLint (Prüfung aller .js Dateien auf Form)
* deploy_frontend
  * firebase deploy hosting (preview- / main-channel je nach trigger; verwendung von Firebase API token, gespeichert als secret in Github)
#### Backend
* test_backend
  * ESLint (Prüfung aller .ts Dateien auf Form)
  * mocha (Ausführung aller Unit-Tests)
* build_and_deploy_backend
  * TSC (kompilieren aller .ts Dateien in .js Dateien)
  * firebase deploy functions (deployen aller functions)

-->




