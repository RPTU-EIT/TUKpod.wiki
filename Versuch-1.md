**Ziel**: _Erlernen des Umgangs mit dem_ [_Audio System Design Tool_](https://github.com/TUK-EIT/tukpod/wiki/Audio-System-Design-Tool) _und der_ [_Arduino IDE_](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE) <br />

### Übersicht
* [Beschreibung](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1#beschreibung)
* [Audio Routing](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1#audio-routing)
* [C++ Code](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1#code)
* [Upload und Test](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1#upload)<br />

### Beschreibung
In Versuch 1 wollen wir uns mit den Grundlagen des Audio System Design Tools und der Arduino IDE vertraut machen. Dazu dient als erstes Projekt ein "Martinshorn" (dazu muss gesagt werden, dass was wir hören werden, wird sich nicht wirklich wie ein Martinshorn anhören. Wir werden lediglich zwei unterschiedliche Töne hören).<br />
1. Erstellung des Audio System.
2. Anpassung des C++ Codes.
3. Testen der Funktionalität

### Audio Routing
<-- Platzhalter Video -->[audio-system-design-tool-versuch1.mp4](https://github.com/TUK-EIT/tukpod/blob/master/wiki/audio-system-design-tool/audio-system-design-tool-versuch1.mp4)

Zunächst müssen wir uns Gedanken über das "Audio System" machen. Damit wir nicht von Hand den C++ Code schreiben müssen nutzen wir das [Audio System Design Tool](https://www.pjrc.com/teensy/gui/index.html). <br />
1. Wir brauchen zuerst ein Geräusch. Dies übernimmt für uns der Baustein "**waveform**" in der Kategorie _synth_. Den Namen dieses Moduls können wir so belassen, da waveform1 ausreichend beschreibend ist.<br />
2. Als nächstes benötigen wir noch einen Ausgang. Dafür nutzen wir "**i2s**" aus der Kategorie _output_ (Eingang macht keinen Sinn!!). [I2s](https://en.wikipedia.org/wiki/I%C2%B2S) ist ein Standart, um digitale Geräte mit einenander zu verbinden. Wir verbinden damit den Teensy mit unserem AudioShield. Da der Name "**i2s1**" nicht ausreichend beschreibend ist, bennen wir ihn in audioOut um.
3. Nun brauchen wir noch den Baustein "**sgtl5000**" aus der Kategorie _control_ (ganz unten). Dieser Baustein hat seinen Namen, von dem auf dem AudioShield verbauten [SGTL5000](https://www.pjrc.com/teensy/SGTL5000.pdf) Chip. Wir benötigen diesen Baustein, um das AudioShield zu kontrollieren (hier: um es zu starten, und um die Lautstärke einzustellen). Da SGTL5000_1 zwar beschreiben ist, aber audioShield klarer ist, wird dieser Baustein umbenannt.

Nachdem wir jeden dieser Bausteine per Drag'n'Drop in unseren Arbeitsbereich gezogen haben und jeden passend benannt haben, können wir nun die einzelnen Bausteine miteinander verbinden. Da wir bei einem einzelnen Ton nicht auf Stereo achten, können wir beiden Channel unseres Ausgangs (audioOut) dasselbe Signal (waveform1) zuordnen.<br />
Nun sind wir mit dem erstellen unseres ersten Audio Systems fertig und klicken oben auf Export. Es öffnet sich nun ein Fenster, indem wir aufgefordet werden mit STRG+C den C++ Code zu kopieren: <br />
![versuch1-audio-routing.jpg](https://github.com/TUK-EIT/tukpod/blob/master/wiki/versuch%201/versuch1-audio-routing.jpg)<br />
`#include <Audio.h>`<br />
`#include <Wire.h>`<br />
`#include <SPI.h>`<br />
`#include <SD.h>`<br />
`#include <SerialFlash.h>`<br /><br />

`// GUItool: begin automatically generated code`<br />
`AudioSynthWaveform       waveform1;      //xy=500,300`<br />
`AudioOutputI2S           audioOut;       //xy=700,300`<br />
`AudioConnection          patchCord1(waveform1, 0, audioOut, 0);`<br />
`AudioConnection          patchCord2(waveform1, 0, audioOut, 1);`<br />
`AudioControlSGTL5000     audioShield;    //xy=500,400`<br />
`// GUItool: end automatically generated code`<br />

### Code:<br />
Nun können wir anfangen unseren Teensy zu programmieren. Dazu öffnen wir die [Arduino IDE](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE) und erstellen eine neue Datei und speichern diese unter "Versuch_1.ino" ab.<br />
1. Nun fügen wir den vom zuvor kopieren C++ Code vom Audio System Design Tool ganz oben ein.
2. Jetzt berarbeiten wir die `setup()` Funktion. 
   1. Zuerst weisen wir den Teensy mit `AudioMemory(8)` an, 8 sample blocks zu reservieren. (Für die, die es interessiert: [https://www.pjrc.com/teensy/td_libs_AudioConnection.html](https://www.pjrc.com/teensy/td_libs_AudioConnection.html))
   2. Mit `audioShield.enable()` aktivieren wir das AudioShield
   3. Mit `audioShield.volume(0.6)` setzen wir die Lautstärke auf 0.6 (ab 0.8 wird das Signal verzerrt)
   4. Mit `waveform1.pulseWidth(0.5)` geben wir die Zeit (prozentual) an, in der das Signal aktiv ist
   5. Mit `waveform1.begin(0.4, 300, WAVEFORM_SINE)` starten wir das Sinusförmige Geräusch mit  einer Frequenz von 300 Hz und mit Sinus Form. Andere Formen sind: WAVEFORM_SINE, WAVEFORM_SAWTOOTH, WAVEFORM_SQUARE, WAVEFORM_TRIANGLE, ...<br />Änderung des Form Parameters können mithilfe eine Oszilloskops beobachtet werden.
3. In der `loop()` Funktion kümmern wir uns um unser "Martinshorn".<br /> Dazu nutzen wir den Befehl `waveform1.frequency()` und `delay()`. Mit dem Befehl `waveform1.frequency(300)` setzen wir die Frequenz auf 300 Hz und mit delay(1000) verzögern wir die Ausführung des nächsten Befehls um 1000ms. Durch Nutzung dieser zwei Befehle erhalten wir zwei abwechselnde Töne mit 300HZ und 600Hz, die nach 1 Sekunde wechselt.

Die Datei ist unter [https://github.com/TUK-EIT/tukpod/blob/master/versuche/Versuch_1/Versuch_1.ino](https://github.com/TUK-EIT/tukpod/blob/master/versuche/Versuch_1/Versuch_1.ino) gespeichert.
Das Programm sollte nun wie folgt aussehen: <br />

`//Versuch 1`<br />
`#include <Audio.h>`<br />
`#include <Wire.h>`<br />
`#include <SPI.h>`<br />
`#include <SD.h>`<br />
`#include <SerialFlash.h>`<br />

`// GUItool: begin automatically generated code`<br />
`AudioSynthWaveform waveform1; //xy=500,300`<br />
`AudioOutputI2S audioOut; //xy=700,300`<br />
`AudioConnection patchCord1(waveform1, 0, audioOut, 0);`<br />
`AudioConnection patchCord2(waveform1, 0, audioOut, 1);`<br />
`AudioControlSGTL5000 audioShield; //xy=500,400`<br />
`// GUItool: end automatically generated code`<br />

`void setup(void)`<br />
`{`
	`AudioMemory(8);`<br />
	`audioShield.enable();`<br />
	`audioShield.volume(0.6);`<br />
	`waveform1.pulseWidth(0.5);`<br />
	`waveform1.begin(0.4, 300, WAVEFORM_SINE);`<br />
`}`<br />

`void loop() {`<br />
	`waveform1.frequency(300); //set frequency to 300Hz`<br />
	`delay(1000);`<br />
	`waveform1.frequency(600); //set frequency to 600Hz`<br />
	`delay(1000);`<br />
`}`<br />

### Upload
Nun wollen wir unseren Code auf den Teensy hochladen. Doch wir dies tun können, ist es erforderlich, dass die Arduino IDE mit Teensyduino richtig [installiert](https://github.com/TUK-EIT/tukpod/wiki/Teensy-Setup#software) worden sind!
1. Zuerst wird der Teensy über ein USB Kabel mit einem Computer verbunden. 
2. [Überprüft](https://github.com/TUK-EIT/tukpod/wiki/Teensy-Setup#einrichten-der-arduino-ide) nun, ob das richtige Board und der richtige Port (hinter dem richtigen Port steht "_Teensy_") ausgewählt sind
3. Nun kannst du aus [Hochladen](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE#kompilieren-und-hochladen) drücken
4. **ACHTUNG:** _Vorsicht beim Umgang mit Lautsprechern und Teensys. Bei einer falschen Einstellung(Lautstärke, Frequenz, etc ...) kann das Signal sehr lauter und unangenehm sein!_<br />Jetzt könnt ihr ein 3,5 mm Klinke Kabel an den Audio Ausgang des AudioShields anschließen und testen, ob das "Martinshorn" funktioniert.<br />![https://raw.githubusercontent.com/TUK-EIT/tukpod/master/wiki/teensy%20setup/teensy-audioShield-breadboard.jpg](https://raw.githubusercontent.com/TUK-EIT/tukpod/master/wiki/teensy%20setup/teensy-audioShield-breadboard.jpg)


Sollten beim Kompilieren Fehler aufgetreten sein, überprüft, ob alle Klammern `{`, `}` richtig gesetzt wurden und ob alle Anweisungen durch ein Semikolon `;` abgeschlossen wurden.