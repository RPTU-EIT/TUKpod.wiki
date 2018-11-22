| | |
|-|-|
|**Was ist zu tun?**|1. Erstellen des Audio Systems (Audio Routing)|
| |2. Anpassung des C++ Codes|
| |3. Testen der Funktionalität|
| | |
|**Ziel:**|Erlernen des Umgangs mit dem [_Audio System Design Tool_](https://github.com/TUK-EIT/tukpod/wiki/Audio-System-Design-Tool) und der [_Arduino IDE_](https://github.com/TUK-EIT/tukpod/wiki/Arduino-IDE)|

# Beschreibung
In Versuch 1 wollen wir uns mit den Grundlagen des Audio System Design Tools und der Arduino IDE vertraut machen. Dazu dient als erstes kleines Projekt ein "Martinshorn" (dazu muss gesagt werden, dass was wir hören werden, wird sich nicht wirklich wie ein Martinshorn anhören. Wir werden lediglich zwei unterschiedliche Töne hören).<br />
Damit unser kleines Projekt nachvollziehbar wird, gliedern wir es dazu in drei Schritte:

## 1. Erstellen des Audio Systems (Audio Routing)
Zunächst müssen wir uns Gedanken über das "Audio System" machen. Damit wir nicht von Hand den C++ Code schreiben müssen nutzen wir das [Audio System Design Tool](https://www.pjrc.com/teensy/gui/index.html). <br />
1. Wir brauchen zuerst ein Geräusch. Dies übernimmt für uns der Baustein "**waveform**" in der Kategorie _synth_. Den Namen dieses Moduls können wir so belassen, da waveform1 ausreichend beschreibend ist.<br />
2. Als nächstes benötigen wir noch einen _Ausgang_. Dafür nutzen wir "**i2s**" aus der Kategorie _output_ (Eingang macht keinen Sinn!!). [I2s](https://en.wikipedia.org/wiki/I%C2%B2S) ist ein Standart, um digitale Geräte miteinander zu verbinden. Wir verbinden damit den Teensy mit unserem AudioShield. Da ich den Namen "**i2s1**" nicht ausreichend beschreibend finde, nennen wir ihn in audioOut um.
3. Nun brauchen wir noch den Baustein "**sgtl5000**" aus der Kategorie _control_ (ganz unten). Dieser Baustein hat seinen Namen, von dem auf dem AudioShield verbauten [SGTL5000](https://www.pjrc.com/teensy/SGTL5000.pdf) Chip. Wir benötigen diesen Baustein, um das AudioShield zu kontrollieren (hier: um es zu starten, und um die Lautstärke einzustellen). Da SGTL5000_1 zwar beschreiben ist, aber audioShield klarer ist, wird dieser Baustein umbenannt.

Nachdem wir jeden dieser Bausteine per Drag'n'Drop in unseren Arbeitsbereich gezogen haben und jeden passend benannt haben (ausgewählten Baustein erneut mit der linken Maustaste anklicken), können wir nun die einzelnen Bausteine miteinander verbinden. Da wir bei einem einzelnen Ton nicht auf Stereo achten, können wir beiden Channel unseres Ausgangs (audioOut) dasselbe Signal (waveform1) zuordnen.<br />
Nun sind wir mit dem Erstellen unseres ersten Audio Systems fertig und klicken oben auf die "Export" Schaltfläche. Es öffnet sich nun ein Fenster, indem wir aufgefordet werden mit STRG+C den C++ Code zu kopieren: <br />
![versuch1-audio-routing.jpg](images/versuch%201/versuch1-audio-routing.jpg)<br />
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
Es ist ratsam, sich diesen Code zu kopieren, da wir diesen im [nächsten Schritt](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1---Code) unseres kleinen Projektes brauchen werden.