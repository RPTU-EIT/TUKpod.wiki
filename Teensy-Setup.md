# Hardware
Der Teensy wird mit dem AudioShield über sogenannte Pin Header verbunden. Durch die Pins sind wir in der Lage den Teensy mit dem AudioShield auf einem Breadboard (Steckbrett für die Pins) zu befestigen, damit wir Versuchsaufbauten schnell und einfach aufbauen können. Um den späteren Aufbau zu erleichtern, haben wir die Pins bereits an das AudioShield, sowie an den Teensy gelötet.<br />


* Anlöten der Pin Header ([Teensy 3.5](https://github.com/TUK-EIT/tukpod/wiki/Teensy-3.5) und [AudioShield](https://github.com/TUK-EIT/tukpod/wiki/Audioshield))<br />
![pin-header.jpg](images/teensy%20setup/pin-header.jpg)
![teensy3_5-top.jpg](images/teensy%20setup/teensy3_5-top.jpg)<br />
![audioshield-bottom.jpg](images/teensy%20setup/audioshield-bottom.jpg) <br/>
Befestige bitte nun den Teensy und das AudioShield, wie auf dem folgenden Bild gezeigt, auf dem Steckbrett. <br/>
* Teensy und AudioShield auf Steckboard befestigen<br />
![teensy-audioShield-breadboard.jpg](images/teensy%20setup/teensy-audioShield-breadboard.jpg) <br />
Um einen Überblick über die Belegung der einzelnen Pins am Mikrocontroller zu erhalten, schaue dir bitte [hier](https://github.com/TUK-EIT/tukpod/wiki/Teensy-3.5) die Pin Assignment an. Anschließend kannst du den Teensy mit einem micro USB Kabel an den Pc anschließen. <br/>
Im nächsten Schritt geht es um die Installation der Software. Wähle hierzu bitte das passende Tutorial aus und installiere die Software. <br />

# Software
Eine ausführliche Anleitung für dein Betriebsystem findest du auf den verlinkten Seiten: <br />
* [Windows](https://github.com/TUK-EIT/tukpod/wiki/Windows)
* [Linux/Ubuntu](https://github.com/TUK-EIT/tukpod/wiki/Linux-Ubuntu)
* [MacOS](https://github.com/TUK-EIT/tukpod/wiki/macOS) <br />
<br />
Im nächsten Schritt richtest du die Arduino IDE ein.

# Einrichten der Arduino IDE
Ausführliche Anleitung: [https://www.pjrc.com/teensy/td_usage.html](https://www.pjrc.com/teensy/td_usage.html)
* Tools/Werkzeuge -> Board -> Teensy3.5 auswählen
* Tools/Werkzeuge -> Keyboard Layout -> Deutsch
* Tools/Werkzeuge -> Port auswählen
<br />
<br />
Jetzt noch ein kleiner Funktionstest. Hierzu bitte in den folgenden Schritten das Programm auf den Teensy spielen.<br />
Wenn alle funktioniert, sollte die LED auf dem Board blinken. 

# Funktionstest
* Arduino IDE öffnen
* Teensy Program Loader starten
* Neues Programm erzeugen:<br />
**blink-1000-500.ino**<br /><br />
```c++
const int LED = 13;
void setup() {
   delay(1000);
   pinMode(LED, OUTPUT);
}

void loop() {
   digitalWrite(LED, HIGH);
   delay(1000);
   digitalWrite(LED, LOW);
   delay(500);
}
```
* Program Loader (teensy.exe) auf auto stellen
* Bootloader Button drücken (auf Teensy)
* In der Arduino IDE auf Hochladen klicken<br />
Nun sollte die **onboard Led** blinken <br/>
<br/>
<br/>
[Hier gehts weiter](https://github.com/TUK-EIT/tukpod/wiki/Versuche)