**Ziel**: _Erlernen des Umgangs mit dem_ [_Audio System Design Tool_](https://www.pjrc.com/teensy/gui/index.html) _und der_ [_Arduino IDE_](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE) <br />
### Übersicht
* [Beschreibung](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1/_edit#audio-routing)
* [Audio Routing](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1/_edit#audio-routing)
* [Arduino IDE](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1/_edit#code)
* Upload zum Teensy<br />

### Beschreibung
In Versuch 1 wollen wir uns mit den Grundlagen des Audio System Design Tools und der Arduino IDE vertraut machen. Dazu dient als erstes Projekt ein "Martinshorn" (dazu muss gesagt werden, dass was wir hören werden, wird sich nicht wirklich wie ein Martinshorn anhören. Wir werden lediglich zwei unterschiedliche Töne hören).<br />
1. Erstellung des Audio System.
2. Anpassung des C++ Codes.
3. Testen der Funktionalität

### Audio Routing
<-- Platzhalter Video -->[audio-system-design-tool-versuch1.mp4](https://github.com/TUK-EIT/tukpod/blob/master/wiki/audio-system-design-tool/audio-system-design-tool-versuch1.mp4)

Zunächst müssen wir uns Gedanken über das "Audio System" machen. Dazu nutzen wir das [Audio System Design Tool](https://github.com/TUK-EIT/tukpod/wiki/Audio-System-Design-Tool). <br />
1. Wir brauchen zuerst ein Geräusch. Dies übernimmt für uns der Baustein "**waveform**" in der Kategorie _synth_. Den Namen dieses Moduls können wir so belassen, da waveform1 ausreichend beschreibend ist.<br />
2. Als nächstes benötigen wir noch einen Ausgang. Dafür nutzen wir "**i2s**" aus der Kategorie _output_ (Eingang macht keinen Sinn!!). [I2s](https://en.wikipedia.org/wiki/I%C2%B2S) ist ein Standart, um digitale Geräte mit einenander zu verbinden. Wir verbinden damit den Teensy mit unserem AUdioShield. Da der name i2s1 nicht ausreichend beschreibend ist, bennen wir ihn in audioOut um.
3. Nun brauchen wir noch den Baustein "**sgtl5000**" aus der Kategorie _control_ (ganz unten). Dieser Baustein hat seinen Namen, von dem auf dem AudioShield verbauten SGTL5000 Chip. Wir benötigen diesen Baustein, um das AudioShield zu kontrollieren (hier: um es zu starten, und um die Lautstärke einzustellen). Da SGTL5000_1 zwar beschreiben ist, aber audioShield klarer ist, wird dieser Baustein umbenannt.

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
[https://github.com/TUK-EIT/tukpod/blob/master/versuche/Versuch_1/Versuch_1.ino](https://github.com/TUK-EIT/tukpod/blob/master/versuche/Versuch_1/Versuch_1.ino)

* `waveform1.frequency()`: setzt die Frequenz vom Objekt waveform1
* `waveform1.begin(0.4, 300, WAVEFORM_SINE)`: setzt Amplitude auf 0.4, Startfrequenz auf 300, Wellenform auf Sinus
* `waveform1.pulseWidth(0.5)`: setzt Breite des Pulses auf 0.5
* `audioShield.volume(0.6)`: Lautstärke


### Teensy
Versuch 1 ist geeignet, um die Signale visuell mit einem Oszilloskop darzustellen.