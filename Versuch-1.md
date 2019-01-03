| | |
|-|-|
|**Was ist zu tun?**|1. Erstellen des Audio Systems (Audio Routing)|
| |2. Anpassung des C++ Codes|
| |3. Testen der Funktionalität|
| | |
|**Ziel:**|Erlernen des Umgangs mit dem [_Audio System Design Tool_](https://github.com/TUK-EIT/tukpod/wiki/Audio-System-Design-Tool) und der [_Arduino IDE_](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE)|

# Beschreibung
In Versuch 1 wollen wir uns mit den **Grundlagen des Audio System Design Tools** und der **Arduino IDE** vertraut machen. Dazu dient als erstes kleines Projekt ein "Martinshorn" (was wir hören werden, wird sich nicht wirklich wie ein Martinshorn anhören; wir werden lediglich zwei unterschiedliche Töne hören).<br />
Damit unser kleines Projekt nachvollziehbar wird, gliedern wir es dazu in drei Schritte:

## 1. Erstellen des Audio Systems (Audio Routing)
Zunächst müssen wir uns Gedanken über das "Audio System" machen. Damit wir nicht von Hand den C++ Code schreiben müssen nutzen wir das [Audio System Design Tool](https://www.pjrc.com/teensy/gui/index.html). <br />
Du erstellst mit diesem Tool nach dem Baukastensystem den Aufbau und erhältst am Ende einen passenden Quellcode. <br />
1. Wir brauchen zuerst ein Geräusch. Dies übernimmt für uns der Baustein "**waveform**" in der Kategorie _synth_. Suche in der linken Leiste des Tools den Reiter "Synth" und ziehe mit der Maus den Kasten "waveform" in den Arbeitsbereich. Durch doppelklicken auf den Namen des Kastens könnten wir eine andere Bezeichnung wählen. Diesen können wir jedoch so belassen, da waveform1 ausreichend beschreibend ist.<br />
2. Als nächstes benötigen wir noch einen _Ausgang_. Dafür nutzen wir "**i2s**" aus der Kategorie _output_ (Eingang macht keinen Sinn!!). [I2s](https://en.wikipedia.org/wiki/I%C2%B2S) ist ein Standart, um digitale Geräte miteinander zu verbinden. Wir verbinden damit den Teensy mit unserem AudioShield. Da ich den Namen "**i2s1**" nicht ausreichend beschreibend finde, nennen wir ihn "audioOut".
3. Nun brauchen wir noch den Baustein "**sgtl5000**" aus der Kategorie _control_ (ganz unten). Dieser Baustein hat seinen Namen, von dem auf dem AudioShield verbauten [SGTL5000](https://www.pjrc.com/teensy/SGTL5000.pdf) Chip. Wir benötigen diesen Baustein, um das AudioShield zu kontrollieren (hier: um es zu starten, und um die Lautstärke einzustellen). Da SGTL5000_1 zwar beschreibend ist, aber "audioShield" klarer ist, wird dieser Baustein umbenannt.

Nachdem wir jeden dieser Bausteine per Drag'n'Drop in unseren Arbeitsbereich gezogen haben und jeden passend benannt haben, können wir nun die einzelnen Bausteine miteinander verbinden. Dazu gehst du mit der Maus über den Ausgang von waveform1 und ziehst mit gedrückter Maustaste zum Eingang von audioOut. Da wir bei einem einzelnen Ton nicht auf Stereo achten, können wir beiden Channel unseres Ausgangs (audioOut) dasselbe Signal (waveform1) zuordnen. Verbinde also nun noch den Ausgang von waveform1 mit dem anderen Eingang von audioOut.<br />
Das Ganze sollte nun so aussehen: <br />
<br />
![versuch1-audio-routing.jpg](images/versuch%201/versuch1-audio-routing.jpg)<br />
Nun sind wir mit dem Erstellen unseres ersten Audio Systems fertig und klicken oben auf die "Export" Schaltfläche. Es öffnet sich nun ein Fenster, indem wir aufgefordet werden mit STRG+C den C++ Code zu kopieren: 
```c++
#include <Audio.h>
#include <Wire.h>
#include <SPI.h>
#include <SD.h>
#include <SerialFlash.h>

// GUItool: begin automatically generated code
AudioSynthWaveform       waveform1;      //xy=500,300
AudioOutputI2S           audioOut;       //xy=700,300
AudioConnection          patchCord1(waveform1, 0, audioOut, 0);
AudioConnection          patchCord2(waveform1, 0, audioOut, 1);
AudioControlSGTL5000     audioShield;    //xy=500,400
// GUItool: end automatically generated code
```
Es ist ratsam, sich diesen Code zu kopieren, da wir diesen im nächsten Schritt unseres kleinen Projektes brauchen werden.

## 2. Code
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
Im nächsten Schritt laden wir den Code unseres ersten Projektes auf den Teensy.

## 3. Upload
Nun wollen wir unseren Code auf den Teensy hochladen. Doch bevor wir dies tun können, ist es erforderlich, dass die Arduino IDE mit Teensyduino richtig [installiert](https://github.com/TUK-EIT/tukpod/wiki/Teensy-Setup#software) worden sind!
1. Zuerst wird der Teensy über ein USB Kabel mit einem Computer verbunden. 
2. [Überprüft](https://github.com/TUK-EIT/tukpod/wiki/Teensy-Setup#einrichten-der-arduino-ide) nun, ob das richtige Board und der richtige Port (hinter dem richtigen Port steht "_Teensy_") ausgewählt sind
3. Nun kannst du auf [Hochladen](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE#kompilieren-und-hochladen) drücken
4. **ACHTUNG:** _Vorsicht beim Umgang mit Lautsprechern und Teensys. Bei einer falschen Einstellung(Lautstärke, Frequenz, etc ...) kann das Signal sehr laut und unangenehm sein!_<br />Jetzt könnt ihr ein 3,5 mm Klinke Kabel an den Audio Ausgang des AudioShields anschließen und testen, ob das "Martinshorn" funktioniert.<br />![images/teensy%20setup/teensy-audioShield-breadboard.jpg](images/teensy%20setup/teensy-audioShield-breadboard.jpg)


Sollten beim Kompilieren Fehler aufgetreten sein, überprüft, ob alle Klammern `{`, `}` richtig gesetzt wurden und ob alle Anweisungen durch ein Semikolon `;` abgeschlossen wurden.

## Oszilloskop
Zum Schluss dieses Versuchs wollen wir über ein Oszilloskop verschiedene Signalformen darstellen, um ein besseres Verständnis zu erhalten.
Die Bilder unterhalb des Textes zeigen die Signale Square, Sawtooth, Sine, Triangle, welche wir im Labor näher betrachten werden.<br />
![images/versuch%201/oscilloscope-waveforms.jpg](images/versuch%201/oscilloscope-waveforms.jpg)
<br />
<br />
[Hier gehts weiter](https://github.com/TUK-EIT/tukpod/wiki/Versuch-2)