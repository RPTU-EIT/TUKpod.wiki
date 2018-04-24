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
Nun können wir anfangen unseren Teensy zu programmieren. Dazu öffnen wir die [Arduino IDE](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE) und erstellen eine neue Datei und speichern diese unter "Versuch_1.ino" ab.<br />
1. Nun fügen wir den vom zuvor kopieren C++ Code vom Audio System Design Tool ganz oben ein.
2. Jetzt berarbeiten wir die `setup()` Funktion. 
   1. Zuerst weisen wir den Teensy mit `AudioMemory(8)` an, 8 sample blocks zu reservieren. (Für die, die es interessiert: [https://www.pjrc.com/teensy/td_libs_AudioConnection.html](https://www.pjrc.com/teensy/td_libs_AudioConnection.html))
   2. Mit `audioShield.enable()` aktivieren wir das AudioShield
   3. Mit `audioShield.volume(0.6)` setzen wir die Lautstärke auf 0.6 (ab 0.8 wird das Signal verzerrt)
   4. Mit `waveform1.pulseWidth(0.5)` geben wir die Zeit (prozentual) an, in der das Signal aktiv ist
   5. Mit `waveform1.begin(0.4, 300, WAVEFORM_SINE)` starten wir das Sinusförmige Geräusch mit  einer Frequenz von 300 Hz und mit Sinus Form. Andere Formen sind: WAVEFORM_SINE, WAVEFORM_SAWTOOTH, WAVEFORM_SQUARE, WAVEFORM_TRIANGLE, ...<br />Änderung des Form Parameters können mithilfe eine Oszilloskops beobachtet werden.
3. In der `loop()` Funktion kümmern wir uns um unser "Martinshorn".<br /> Dazu nutzen wir den Befehl `waveform1.frequency()` und `delay()`. Mit dem Befehl `waveform1.frequency(300)` setzen wir die Frequenz auf 300 Hz und mit delay(1000) verzögern wir die Ausführung des nächsten Befehls um 1000ms. Durch Nutzung dieser zwei Befehle erhalten wir zwei abwechselnde Töne mit 300HZ und 600Hz, die nach 1 Sekunde wechselt.

Die Datei ist unter [https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example1.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example1.ino) gespeichert.
Das Programm sollte nun wie folgt aussehen: <br />

```c++
//example 1
#include <Audio.h>
#include <Wire.h>
#include <SPI.h>
#include <SD.h>
#include <SerialFlash.h>

// GUItool: begin automatically generated code
AudioSynthWaveform waveform1; //xy=500,300
AudioOutputI2S audioOut; //xy=700,300
AudioConnection patchCord1(waveform1, 0, audioOut, 0);
AudioConnection patchCord2(waveform1, 0, audioOut, 1);
AudioControlSGTL5000 audioShield; //xy=500,400
// GUItool: end automatically generated code

void setup(void){
	AudioMemory(8);
	audioShield.enable();
	audioShield.volume(0.6);
	waveform1.pulseWidth(0.5);
	waveform1.begin(0.4, 300, WAVEFORM_SINE);
}

void loop() {
	waveform1.frequency(300); //set frequency to 300Hz
	delay(1000);
	waveform1.frequency(600); //set frequency to 600Hz
	delay(1000);
}
```
# Upload
Nun wollen wir unseren Code auf den Teensy hochladen. Doch wir dies tun können, ist es erforderlich, dass die Arduino IDE mit Teensyduino richtig [installiert](https://github.com/TUK-EIT/tukpod/wiki/Teensy-Setup#software) worden sind!
1. Zuerst wird der Teensy über ein USB Kabel mit einem Computer verbunden. 
2. [Überprüft](https://github.com/TUK-EIT/tukpod/wiki/Teensy-Setup#einrichten-der-arduino-ide) nun, ob das richtige Board und der richtige Port (hinter dem richtigen Port steht "_Teensy_") ausgewählt sind
3. Nun kannst du aus [Hochladen](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE#kompilieren-und-hochladen) drücken
4. **ACHTUNG:** _Vorsicht beim Umgang mit Lautsprechern und Teensys. Bei einer falschen Einstellung(Lautstärke, Frequenz, etc ...) kann das Signal sehr lauter und unangenehm sein!_<br />Jetzt könnt ihr ein 3,5 mm Klinke Kabel an den Audio Ausgang des AudioShields anschließen und testen, ob das "Martinshorn" funktioniert.<br />![images/teensy%20setup/teensy-audioShield-breadboard.jpg](images/teensy%20setup/teensy-audioShield-breadboard.jpg)


Sollten beim Kompilieren Fehler aufgetreten sein, überprüft, ob alle Klammern `{`, `}` richtig gesetzt wurden und ob alle Anweisungen durch ein Semikolon `;` abgeschlossen wurden.