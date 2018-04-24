**Was ist zu tun?**
* Erstellen des Audio Systems
* Audio Routing
* Anpassung des C++ Codes
* Testen der Funktionalität
<br />

**Ziel**:
* Erlernen des Umgangs mit dem [_Audio System Design Tool_](https://github.com/TUK-EIT/tukpod/wiki/Audio-System-Design-Tool) und der [_Arduino IDE_](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE) <br />

# Übersicht
* [Beschreibung](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1#beschreibung)
* [Audio Routing](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1#audio-routing)
* [C++ Code](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1#code)
* [Upload und Test](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1#upload)<br />

# Beschreibung
In Versuch 1 wollen wir uns mit den Grundlagen des Audio System Design Tools und der Arduino IDE vertraut machen. Dazu dient als erstes Projekt ein "Martinshorn" (dazu muss gesagt werden, dass was wir hören werden, wird sich nicht wirklich wie ein Martinshorn anhören. Wir werden lediglich zwei unterschiedliche Töne hören).<br />
1. Erstellen des Audio Systems
2. Anpassung des C++ Codes
3. Testen der Funktionalität
# Audio Routing
# Code

# Upload
Nun wollen wir unseren Code auf den Teensy hochladen. Doch wir dies tun können, ist es erforderlich, dass die Arduino IDE mit Teensyduino richtig [installiert](https://github.com/TUK-EIT/tukpod/wiki/Teensy-Setup#software) worden sind!
1. Zuerst wird der Teensy über ein USB Kabel mit einem Computer verbunden. 
2. [Überprüft](https://github.com/TUK-EIT/tukpod/wiki/Teensy-Setup#einrichten-der-arduino-ide) nun, ob das richtige Board und der richtige Port (hinter dem richtigen Port steht "_Teensy_") ausgewählt sind
3. Nun kannst du aus [Hochladen](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE#kompilieren-und-hochladen) drücken
4. **ACHTUNG:** _Vorsicht beim Umgang mit Lautsprechern und Teensys. Bei einer falschen Einstellung(Lautstärke, Frequenz, etc ...) kann das Signal sehr lauter und unangenehm sein!_<br />Jetzt könnt ihr ein 3,5 mm Klinke Kabel an den Audio Ausgang des AudioShields anschließen und testen, ob das "Martinshorn" funktioniert.<br />![images/teensy%20setup/teensy-audioShield-breadboard.jpg](images/teensy%20setup/teensy-audioShield-breadboard.jpg)


Sollten beim Kompilieren Fehler aufgetreten sein, überprüft, ob alle Klammern `{`, `}` richtig gesetzt wurden und ob alle Anweisungen durch ein Semikolon `;` abgeschlossen wurden.