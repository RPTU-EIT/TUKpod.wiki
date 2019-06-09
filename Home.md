
# TUKpod - Dein eigener smarter WLAN-Lautsprecher

Dieses Projekt ist im Rahmen des Orientierungsstudienprogramms [TUKzero](https://www.uni-kl.de/TUKzero/) der TU Kaiserslautern entstanden.
<br />
Hier gibt es die gesamte Dokumentation dazu. Gerne bist Du dazu eingeladen Dich durch die Schritt-für-Schritt-Anleitungen durchzuarbeiten und Dir am Ende Deinen eigenen smarten Lautsprecher selbst zu designen. 
<br />
Alles was du zum Start benötigst haben wir in einer [Materialliste](https://github.com/TUK-EIT/tukpod/wiki/Materialliste) dokumentiert. Diese ist in der Sidebar zu finden. 
<br />
Wir hoffen Dir damit einen kleinen Einblick in die Welt der Elektrotechnik/Informatik bieten zu können. 
<br />
Falls wir Dein Interesse an einem Studium geweckt haben bist Du gerne dazu eingeladen, Dich mit uns in Verbindung zu setzen. Wir freuen uns auf Dich.<br />
Nun wünschen wir Dir eine Menge Spaß und natürlich viel Erfolg! 
<br />
<br />
# Projektüberblick
<img src="https://user-images.githubusercontent.com/37539139/57985548-ba769880-7a69-11e9-9390-0f0d3dc06421.jpg" width="200"> <br />

![Aufbau_Tukpod-min.jpg](images/Home/Aufbau_Tukpod-min.jpg) <br />

Der TUKpod besteht im Wesentlichen aus zwei großen Komponenten, die sich die beiden Fachbereiche [Elektrotechnik](https://www.eit.uni-kl.de/startseite/) und [Informatik](https://www.informatik.uni-kl.de/) aufgeteilt haben. <br />
<img src="https://user-images.githubusercontent.com/37539139/57986041-12b09900-7a70-11e9-9d6e-bcc3f21e1b54.jpg" width="700">
<br />

## (Audio-)Signalverarbeitung - Elektrotechnik
Die Elektrotechnik befasst sich mit der Verarbeitung der Signale in diesem Fall sind es elektrische Wellen, die durch einen Input (beispielsweise von Deinem Smartphone) zu den Lautsprechern gelangen müssen und den entsprechenden Ton ausgeben sollen. 
<br />
Eine Lautsprecherbox besitzt allgemein einen Hochtöner, einen Tieftöner und einen Mitteltöner. 
<br />
Jeder dieser drei Lautsprecher ist für einen bestimmten Frequenzbereich optimiert. 
<br />
Wir müssen also dafür sorgen, dass das Signal, je nach Frequenz, später zum richtigen Lautsprecher gelangt. 
<br />
Hierzu gibt es eine Frequenzweiche. 
Sie besitzt einen Tiefpassfilter, einen Hochpassfilter und einen Bandpassfilter. 
<br />
In einzelnen Versuchen wirst Du später ihre Funktionsweise näher kennenlernen. 
<br />
Um dies zu realisieren arbeiten wir mit einem [Teensy 3.5](https://github.com/TUK-EIT/tukpod/wiki/Teensy-3.5) USB Mikroconroller Entwicklungsboard und dem passenden [Audioshield](https://github.com/TUK-EIT/tukpod/wiki/Audioshield). 
<br />
Das Board lässt sich mit [C++](https://github.com/TUK-EIT/tukpod/wiki/C) [programmieren](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE). 
<br />
Zusätzlich gibt es das Audio System Design [Tool](https://github.com/TUK-EIT/tukpod/wiki/Audio-System-Design-Tool), welches die Erstellung des Codes erleichtert. Wir geben Dir zuerst einen Überblick über die Hardwarekomponenenten. Diese haben wir aus zeitlichen Gründen jedoch bereits für Dich vorbereitet. 
<br />
Anschließend durchläufst Du ein [Installationstutorial](https://github.com/TUK-EIT/tukpod/wiki/Teensy-Setup), sowie eine Einführung in die Entwicklungsumgebung. Nachdem Du ein erstes Testprogramm ausgeführt hast, sollst Du in mehreren Versuchen ein näheres Verständnis für einzelne Komponenten erlangen. 
<br />
In Versuch 1 erlernst Du den Umgang mit dem Audio System Design Tool und mit der Arduino IDE, indem Du verschiedene sinusförmige Wellen darstellst.
<br />
In Versuch 2 wirst Du die Lautstärke mithilfe eines Potentiometers einstellen können und ein externes audio Signal ausgeben.
<br />
Versuch 3 befasst sich mit der Filterung der Frequenzen. Du wirst einen Tiefpass erstellen.
<br />
Diese Filter werden in Versuch 4 zu einer Frequenzweiche erweitert.
<br />
Die Zusatzversuche 5.1 und 5.2 zeigen Dir, wie Du verschiedene Aussteuerungsanzeigen erstellst.
<br />

## Mini-Computer zur Audiowiedergabe mit Sprachsteuerung - Informatik
Ein RaspberryPi ist ein Mini-Computer, der zwar die Größe einer handelsüblichen EC-Karte hat (ok, er ist etwas "dicker") aber in seiner Funktionsweise einem normal-großen PC oder Laptop ähnelt. Durch seine frei steuerbaren Pins, erlaubt er jedoch zusätzlich einfache Schaltungen, sowie komplexere Systeme zu steuern und zu kontrollieren. Nicht nur deshalb wird er häufig zur Entwicklung von Prototypen eingesetzt.

Bei eurem kurzen Ausflug in die Informatik werdet ihr den "Kleinen" kennen und schätzen lernen! Am Ende unserer Arbeit steht ein System, welches euch ermöglicht Musik und ähnliches aus unterschiedlichen Quellen abzuspielen. Außerdem werdet ihr in der Lage sein das Ganze mit Sprachbefehlen zu steuern, wie man es beispielsweise von Alexa, Google Home und Apple's HomePod bereits kennt. Bequemer geht es kaum :)

Passend zum RaspberryPi fangen wir aber erst einmal klein an. Im ersten Teil machen wir uns erst einmal mit der Hardware vertraut. Wir installieren das Betriebssystem, wir nehmen erste Einstellungen vor und lernen den
grundlegenden Umgang mit dem RaspberryPi. Wer bereits mit Linux als Betriebssystem vertraut ist findet sich hier schnell zurecht. Natürlich werden aber auch Neueinsteiger in der Lage sein unserer Anleitung zu folgen. Und wer lernt nicht gerne noch etwas dazu? Am Ende der ersten Einheit werdet ihr euch durch die Linux-welt bewegen können und über eine Weboberfläche bereits eure Lieblingsmusik auswählen und auf dem RaspberryPi abspielen können.

Als einfacher WLAN-fähiger Lautsprecher ist der "Pi" nun schon zu gebrauchen. Jedoch würden wir ihn gerne auch "hands-free" über Sprachbefehle steuern und mit ihm interagieren können. Dazu werden wir das frei verfügbare [Assistant SDK](https://developers.google.com/assistant/sdk/) von Google verwenden und ihm unsere ganz eigenen Befehle beibringen. Frei nach dem Motto: "OK, Google. Spiele Musik".
Ganz nebenbei können wir damit dann auch alle anderen Funktionen und Dienste nutzen, die uns der Google Assistant bietet und wie man sie bereits vom Android Smartphone kennt.
Ihr werdet dabei auch lernen, wie ihr eure eigenen, weiteren Befehle einprogrammieren könnt um so eine LED, eine Lampe oder die Kaffeemaschine ein- bzw. auszuschalten. Letzteres ist jedoch nicht mehr Bestandteil unseres Projektes...

Zuletzt werden die beiden Komponenten, also die Ergebnisse aus Elektrotechnik und Informatik zur Lautsprecherbox zusammengesetzt. <br/> <br/>
[Hier gehts weiter](https://github.com/TUK-EIT/tukpod/wiki/Teensy-Setup)