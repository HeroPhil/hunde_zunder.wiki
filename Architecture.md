![Architecture](https://user-images.githubusercontent.com/57496457/171849499-5f145cf6-3aac-4600-b109-500e59045412.png)



Bei unserer Lösung haben wir auf die Synergieeffekte der beiden Google Produkte "Firebase" und "Flutter" gesetzt ("FireFlutter"). Unser Frontend wird über "Firebase Hosting" bereitgestellt. Bei der Entwicklung haben wir darauf geachtet, dass unser Dienst primär mobil erreichbar ist. Die Webseite kann später auf einfachste Weise durch Flutter erstellt werden. Hierzu sind keine großen Code-Anpassungen notwendig! Unser Backend läuft bei Amazon Web Services auf einem "AWS Elastic Beanstalk".

Alle Zugriffe auf Business-Logik sind über API Endpoints abgebildet. Eine [genauere Dokumentation der einzelnen API Endpoints](https://github.com/HeroPhil/hunde_zunder/wiki/API-Endpoints) ist dem Wiki zu entnehmen. 

Um unsere Daten abzulegen benutzen wir eine SQL Datenbank. Hier haben wir uns für eine Lösung von AWS entschieden. Wir nutzen das Produkt "Relational Database Service" (RDS). Eine [genauere Erläuterung des Datenmodells](https://github.com/HeroPhil/hunde_zunder/wiki/Datamodel) kann dem Wiki entnommen werden.

Die Bilder der Haustiere werden im Datenformat MEDIUMTEXT in der Datenbank gespeichert. Auf eine Storage-Lösung für die Dateien wurde zu Gunsten einer schlichten Architektur verzichtet.

Damit sich unsere Nutzer auf unserer Seite registrieren können haben wir noch den "Authentication" Dienst von Firebase eingebunden. 