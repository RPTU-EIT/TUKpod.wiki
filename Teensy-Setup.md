# Erste Schritte
## Hardware
Dies haben wir für Dich bereits vorbereitet, wir bitten Dich jedoch Dir das trotzdem anzuschauen um ein besseres Verständnis für den Aufbau zu erlangen. <br />
[https://github.com/TUK-EIT/tukpod/wiki/Hardware](https://github.com/TUK-EIT/tukpod/wiki/Hardware)
<br />
## Software
Eine ausführliche Anleitung für dein Betriebsystem findest du auf den verlinkten Seiten: <br />
* [Windows](https://github.com/TUK-EIT/tukpod/wiki/Windows)
* [Linux/Ubuntu](https://github.com/TUK-EIT/tukpod/wiki/Linux-Ubuntu)
* [MacOS](https://github.com/TUK-EIT/tukpod/wiki/macOS)

### Einrichten der Arduino IDE
Ausführliche Anleitung: [https://www.pjrc.com/teensy/td_usage.html](https://www.pjrc.com/teensy/td_usage.html)
* Tools/Werkzeuge -> Board -> Teensy3.5 auswählen
* Tools/Werkzeuge -> Keyboard Layout -> Deutsch
* Tools/Werkzeuge -> Port auswählen

### Funktionstest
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
Nun sollte die **onboard Led** blinken