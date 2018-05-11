# Versuch 1 - Upload
Nun wollen wir unseren Code auf den Teensy hochladen. Doch bevor wir dies tun können, ist es erforderlich, dass die Arduino IDE mit Teensyduino richtig [installiert](https://github.com/TUK-EIT/tukpod/wiki/Teensy-Setup#software) worden sind!
1. Zuerst wird der Teensy über ein USB Kabel mit einem Computer verbunden. 
2. [Überprüft](https://github.com/TUK-EIT/tukpod/wiki/Teensy-Setup#einrichten-der-arduino-ide) nun, ob das richtige Board und der richtige Port (hinter dem richtigen Port steht "_Teensy_") ausgewählt sind
3. Nun kannst du auf [Hochladen](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE#kompilieren-und-hochladen) drücken
4. **ACHTUNG:** _Vorsicht beim Umgang mit Lautsprechern und Teensys. Bei einer falschen Einstellung(Lautstärke, Frequenz, etc ...) kann das Signal sehr lauter und unangenehm sein!_<br />Jetzt könnt ihr ein 3,5 mm Klinke Kabel an den Audio Ausgang des AudioShields anschließen und testen, ob das "Martinshorn" funktioniert.<br />![images/teensy%20setup/teensy-audioShield-breadboard.jpg](images/teensy%20setup/teensy-audioShield-breadboard.jpg)


Sollten beim Kompilieren Fehler aufgetreten sein, überprüft, ob alle Klammern `{`, `}` richtig gesetzt wurden und ob alle Anweisungen durch ein Semikolon `;` abgeschlossen wurden.

# Oszilloskop
Square, Sawtooth, Sine, Triangle<br />
![images/versuch%201/oscilloscope-waveforms.jpg](images/versuch%201/oscilloscope-waveforms.jpg)