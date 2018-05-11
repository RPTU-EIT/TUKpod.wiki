# Versuch 1 - Code
Nun können wir anfangen unseren Teensy zu programmieren. Dazu öffnen wir die [Arduino IDE](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE) und erstellen eine neue Datei und speichern diese unter "Versuch_1.ino" ab.<br />
1. Nun fügen wir den vom zuvor kopieren C++ Code vom Audio System Design Tool **ganz oben** ein.
2. Jetzt bearbeiten wir die `setup()` Funktion. 
   1. Zuerst sagen wir dem Teensy mit `AudioMemory(8)`, 8 sample blocks zu reservieren (Für die, die es interessiert: [https://www.pjrc.com/teensy/td_libs_AudioConnection.html](https://www.pjrc.com/teensy/td_libs_AudioConnection.html))
   2. Mit `audioShield.enable()` aktivieren wir das AudioShield
   3. Mit `audioShield.volume(0.6)` setzen wir die Lautstärke auf 0.6 (ab 0.8 wird das Signal verzerrt)
   4. Mit `waveform1.pulseWidth(0.5)` geben wir die Zeit (prozentual) an, in der das Signal aktiv ist
   5. Mit `waveform1.begin(0.4, 300, WAVEFORM_SINE)` starten wir das Sinusförmige Geräusch mit  einer Frequenz von 300 Hz und mit Sinus Form. Andere Formen sind: `WAVEFORM_SINE`, `WAVEFORM_SAWTOOTH`, `WAVEFORM_SQUARE`, `WAVEFORM_TRIANGLE`, ... .<br />Änderung des Form Parameters können mithilfe eine [Oszilloskops](https://en.wikipedia.org/wiki/Oscilloscope) [beobachtet](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1---Upload#oszilloskop) werden.
3. In der `loop()` Funktion kümmern wir uns um unser "Martinshorn".<br /> Dazu nutzen wir den Befehl `waveform1.frequency()` und `delay()`. Mit dem Befehl `waveform1.frequency(300)` setzen wir die Frequenz auf 300 Hz und mit delay(1000) verzögern wir die Ausführung des nächsten Befehls um 1000ms. Durch Nutzung dieser zwei Befehle erhalten wir abwechselnde zwei Töne mit 300HZ und 600Hz, die nach 1 Sekunde geändert werden.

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
Im [nächsten Schritt](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1---Upload) laden wir den Code unseres ersten Projektes auf den Teensy und hoffen, dass wir keinen Fehler gemacht haben.