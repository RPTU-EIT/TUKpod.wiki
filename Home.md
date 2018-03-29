
### TUKpod - Dein eigener smarter WLAN-Lautsprecher

Dieses Projekt ist im Rahmen des Orientierungsstudienprogramms [TUKzero](https://www.uni-kl.de/TUKzero/) der TU Kaiserslautern entstanden. Hier gibt es die gesamte Dokumentation dazu. Gerne bist Du dazu eingeladen Dich durch die Schritt-für-Schritt-Anleitungen durchzuarbeiten und Dir am Ende Deinen eigenen smarten Lautsprecher selbst zu designen. Alles was du zum Start benötigst haben wir in einer [Materialliste](https://github.com/TUK-EIT/tukpod/wiki/Materialliste) dokumentiert. Diese ist in der Sidebar zu finden. Wir hoffen Dir damit einen kleinen Einblick in die Welt der Elektrotechnik/Informatik bieten zu können. Falls wir Dein Interesse an einem Studium geweckt haben bist Du gerne dazu eingeladen, Dich mit uns in Verbindung zu setzen. Wir freuen uns auf Dich.<br />
Nun wünschen wir Dir eine Menge Spaß und natürlich viel Erfolg! 
<br />
<br />
#### Projektüberblick
Der TUKpod besteht im Wesentlichen aus zwei großen Komponenten, die sich die beiden Fachbereiche [Elektrotechnik](https://www.eit.uni-kl.de/startseite/) und [Informatik](https://www.informatik.uni-kl.de/) aufgeteilt haben. <br />
Die Elektrotechnik befasst sich mit der Verarbeitung der Signale in diesem Fall sind es elektrische Wellen, die durch einen Input (beispielsweise von Deinem Smartphone) zu den Lautsprechern gelangen müssen und den entsprechenden Ton ausgeben sollen. Eine Lautsprecherbox besitzt allgemein einen Hochtöner, einen Tieftöner und einen Mitteltöner. Jeder dieser drei Lautsprecher ist für einen bestimmten Frequenzbereich optimiert. Wir müssen also dafür sorgen, dass das Signal, je nach Frequenz, später zum richtigen Lautsprecher gelangt. Hierzu gibt es eine Frequenzweiche. Sie besitzt einen Tiefpassfilter, einen Hochpassfilter und einen Bandpassfilter. In einzelnen Versuchen wirst Du später ihre Funktionsweise näher kennenlernen. Um dies zu realisieren arbeiten wir mit einem [Teensy 3.5](https://github.com/TUK-EIT/tukpod/wiki/Teensy-3.5) USB Mikroconroller Entwicklungsboard und dem passenden [Audioshield](https://www.pjrc.com/store/teensy3_audio.html). Das Board lässt sich mit C++ programmieren. Zusätzlich gibt es das Audio System Design [Tool](https://github.com/TUK-EIT/tukpod/wiki/Audio-System-Design-Tool), welches die Erstellung des Codes erleichtert. Wir geben Dir zuerst einen Überblick über die Hardwarekomponenenten. Diese haben wir aus zeitlichen Gründen jedoch bereits für Dich vorbereitet. Anschließend durchläufst Du ein [Installationstutorial](https://github.com/TUK-EIT/tukpod/wiki/Teensy-Setup), sowie eine Einführung in die Entwicklungsumgebung. Nachdem Du ein erstes Testprogramm ausgeführt hast, sollst Du in mehreren Versuchen ein näheres Verständnis für einzelne Komponenten erlangen. Zuletzt werden die einzelnen Komponenten zur Lautsprecherbox zusammengesetzt. 

TODO:
* Projektüberblick
* technische Dokumentation
* Stücklisten / Materiallisten
* konkrete Aufgaben mit Schritt-für-Schritt-Anleitungen