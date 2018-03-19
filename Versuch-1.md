## Versuch 1
### Beschreibung
Im Versuch 1 wird mithilfe des Teensy's ein einfacher Signalgenerator erstellt.<br />
Es werden zwei sinusförmige Signale mit den Frequenzen 300Hz und 600Hz vom Teensy Board an den Line Out vom AudioShield geschickt. Beim Anschließen von Lautpsrechern, hört man abwechselnd zwei verschiedene Töne mit den jeweiligen Frequenzen 300Hz und 600Hz.<br />

Versuch 1 ist geeignet, um die Signale visuell mit einem Oszilloskop darzustellen.
### Audio Routing
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br />
![https://github.com/TUK-EIT/tukpod/blob/master/pictures/Versuch1-audio-routing.JPG](https://github.com/TUK-EIT/tukpod/blob/master/pictures/Versuch1-audio-routing.JPG)<br />
`#include <Audio.h>`<br />
`#include <Wire.h>`<br />
`#include <SPI.h>`<br />
`#include <SD.h>`<br />
`#include <SerialFlash.h>`<br />

`// GUItool: begin automatically generated code`<br />
`AudioSynthWaveform       waveform1;      //xy=500,300`<br />
`AudioOutputI2S           audioOut;       //xy=700,300`<br />
`AudioConnection          patchCord1(waveform1, 0, audioOut, 0);`<br />
`AudioConnection          patchCord2(waveform1, 0, audioOut, 1);`<br />
`AudioControlSGTL5000     audioShield;    //xy=500,400`<br />
`// GUItool: end automatically generated code`<br />

### Code:<br />

`//Versuch 1`<br />
`#include <Audio.h>`<br />
`#include <Wire.h>`<br />
`#include <SPI.h>`<br />
`#include <SD.h>`<br />
`#include <SerialFlash.h>`<br />

`// GUItool: begin automatically generated code`<br />
`AudioSynthWaveform       waveform1;      //xy=500,300`<br />
`AudioOutputI2S           audioOut;       //xy=700,300`<br />
`AudioConnection          patchCord1(waveform1, 0, audioOut, 0);`<br />
`AudioConnection          patchCord2(waveform1, 0, audioOut, 1);`<br />
`AudioControlSGTL5000     audioShield;    //xy=500,400`<br />
`// GUItool: end automatically generated code`<br />

`void setup(void)`<br />
`{`<br />
  `AudioMemory(8);`<br />
  `audioShield.enable();`<br />
  `audioShield.volume(0.6);`<br />

  `waveform1.pulseWidth(0.5);`<br />
  `waveform1.begin(0.4, 300, WAVEFORM_SINE);`<br />
`}`<br />

`void loop() {`<br />
  `waveform1.frequency(300); //set frequency to 300Hz`<br />
  `delay(1000);`<br />
  `waveform1.frequency(600);	//set frequency to 600Hz`<br />
  `delay(1000);`<br />
`}`<br />

* `waveform1.frequency()`: setzt die Frequenz vom Objekt waveform1
* `waveform1.begin(0.4, 300, WAVEFORM_SINE)`: setzt Amplitude auf 0.4, Startfrequenz auf 300, Wellenform auf Sinus
* `waveform1.pulseWidth(0.5)`: setzt Breite des Pulses auf 0.5
* `audioShield.volume(0.6)`: Lautstärke