# Erste Schritte
## Hardware
Teensy 3.5 ([https://www.pjrc.com/store/teensy35.html](https://www.pjrc.com/store/teensy35.html))<br />
* Anlöten der Pin Header (Teensy und AudioShield)<br />
  ![pin-header.jpg](https://github.com/TUK-EIT/tukpod/blob/dev/wiki/teensy%20setup/pin-header.jpg)
![teensy3_5-top.jpg](https://github.com/TUK-EIT/tukpod/blob/dev/wiki/teensy%20setup/teensy3_5-top.jpg)<br />
![audioshield-bottom.jpg](https://github.com/TUK-EIT/tukpod/blob/dev/wiki/teensy%20setup/audioshield-bottom.jpg)
* Teensy und AudioShield auf Steckboard befestigen<br />
![teensy-audioShield-breadboard.jpg](https://github.com/TUK-EIT/tukpod/blob/dev/wiki/teensy%20setup/teensy-audioShield-breadboard.jpg)
* Teensy mit einem micro USB Kabel anschließen

## Software
### Herunterladen der benötigten Dateien
* Teensy Loader Programm [https://www.pjrc.com/teensy/loader.html](https://www.pjrc.com/teensy/loader.html)
* Arduino IDE [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software) (Version: 1.8.5)
* Teensyduino [https://www.pjrc.com/teensy/td_download.html](https://www.pjrc.com/teensy/td_download.html) (Version: 1.41)
### Installation
* Arduino IDE installieren
* Teensyduino installieren
  * Windows: 
    * Bei “Select Arduino Folder” das Arduino Installations Verzeichniss angeben<br />
      (z.B: „C:/Program Files (x86)/Arduino/“)
    * Alle Libraries installieren lassen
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
`const int LED = 13;`<br /><br />
`void setup() {`<br />
`   delay(1000);`<br />
`   pinMode(LED, OUTPUT);`<br />
`}`<br /><br />
`void loop() {`<br />
   `digitalWrite(LED, HIGH);`<br />
   `delay(1000);`<br />
   `digitalWrite(LED, LOW);`<br />
   `delay(500);`<br />
`}`<br /><br />
* Program Loader (teensy.exe) auf auto stellen
* Bootloader Button drücken (auf Teensy)
* In der Arduino IDE auf Hochladen klicken<br />
Nun sollte die **onboard Led** blinken
