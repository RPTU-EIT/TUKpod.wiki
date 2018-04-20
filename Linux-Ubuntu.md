Youtube Video:<br />
[![YouTube Video Link](https://img.youtube.com/vi/ytpJh8y5u6E/0.jpg)](https://www.youtube.com/watch?v=ytpJh8y5u6E)
### Herunterladen der benötigten Dateien
* **Arduino IDE:** <br />
Lade das Programm bitte unter folgendem Link herunter: [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software) (Version: 1.8.5)
* **Teensyduino:** <br />
Lade bitte unter dem folgenden Link das Teensyduino Add-on: [https://www.pjrc.com/teensy/td_download.html](https://www.pjrc.com/teensy/td_download.html) (Version: 1.41)
* **udev Rules**<br />
Bitte speichere folgenden Inhalt unter _49-teensy.rules_ ab: [https://www.pjrc.com/teensy/49-teensy.rules](https://www.pjrc.com/teensy/49-teensy.rules)
* **Teensy Loader Programm:** <br />
Klicke bitte auf den folgenden Link und lade dir das Teenys Loader Programm herunter: [https://www.pjrc.com/teensy/loader.html](https://www.pjrc.com/teensy/loader.html) 

### Installation
Öffne bitte das Terminal und gebe folgende Befehle ein:<br />
(**aufgrund von updates können sich die Dateinamen geändert haben. Stand 29.03.2018**)<br />
* **Vorbereitungen:**<br />
Einen neuen Ordner erstellen:<br />
`mkdir Documents/teensy`<br /><br />
Die heruntergeladenen Dateien in den erstellten Ordner verschieben:<br />
`mv Downloads/49-teensy.rules Documents/teensy`<br />
`mv Downloads/arduino-1.8.5-linux64.tar.xz Documents/teensy`<br />
`mv Downloads/TeensyduinoInstall.linux64 Documents/teensy`<br />
`mv Downloads/teensy_linux64.tar.gz Documents/teensy`<br /><br />
In das erstellte Verzeichnis wechseln:<br />
`cd Documents/teensy`<br />

* **Arduino IDE installieren**<br />
Das Archiv entpacken:<br />
`tar -xf arduino-1.8.5-linux64.tar.xz`<br /><br />
Installationsscript ausführen:<br />
`cd arduino-1.8.5`<br />
`sudo ./install`<br />
`cd ..`<br />

* **Teensyduino installieren**<br />
Den Installer Ausführrechte geben:<br />
`chmod +x TeensyduinoInstall.linux64`<br /><br />
Den Installer ausführen:<br />
`./TeensyduinoInstall.linux64`<br /><br />
Als Verzeichniss _/home/USERNAME/Documents/teensy/arduino-1.8.5_

* **udev rules**<br />
`sudo cp 49-teensy.rules /etc/udev/rules.d/`