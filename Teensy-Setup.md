# Erste Schritte
## Hardware
Dies haben wir für Dich bereits vorbereitet, wir bitten Dich jedoch Dir das trotzdem anzuschauen um ein besseres Verständnis für den Aufbau zu erlangen. <br />
<br />
Teensy 3.5 ([https://www.pjrc.com/store/teensy35.html](https://www.pjrc.com/store/teensy35.html))<br />
* Anlöten der Pin Header (Teensy und AudioShield)<br />
  ![pin-header.jpg](https://github.com/TUK-EIT/tukpod/blob/master/wiki/teensy%20setup/pin-header.jpg)
![teensy3_5-top.jpg](https://github.com/TUK-EIT/tukpod/blob/master/wiki/teensy%20setup/teensy3_5-top.jpg)<br />
![audioshield-bottom.jpg](https://github.com/TUK-EIT/tukpod/blob/master/wiki/teensy%20setup/audioshield-bottom.jpg)
* Teensy und AudioShield auf Steckboard befestigen<br />
![teensy-audioShield-breadboard.jpg](https://github.com/TUK-EIT/tukpod/blob/master/wiki/teensy%20setup/teensy-audioShield-breadboard.jpg)
* Teensy mit einem micro USB Kabel anschließen

## Software
### Herunterladen der benötigten Dateien
* **Teensy Loader Programm:** <br />
Klicke bitte auf den folgenden Link und lade dir das Teenys Loader Programm herunter: [https://www.pjrc.com/teensy/loader.html](https://www.pjrc.com/teensy/loader.html) 
* **Arduino IDE:** <br />
Lade das Programm bitte unter folgendem Link herunter: [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software) (Version: 1.8.5)
* **Teensyduino:** <br />
Lade bitte unter dem folgenden Link das Teensyduino Add-on: [https://www.pjrc.com/teensy/td_download.html](https://www.pjrc.com/teensy/td_download.html) (Version: 1.41)
### Installation
* **Arduino IDE:** <br />
Zuerst musst Du die Arduino IDE installieren. Hierzu öffnest Du bitte das geladene Programm und befolgst anschließend die Vorgaben des Installationsprogramms.
* **Teensyduino installieren:**
  * Windows: 
    *   -------Bilder einfügen-------

Bei “Select Arduino Folder” das Arduino Installations Verzeichniss angeben<br />
      (z.B: „C:/Program Files (x86)/Arduino/“)
    * Alle Libraries installieren lassen

        -------zusätzlich für Mac---------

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