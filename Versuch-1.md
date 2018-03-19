## Versuch 1
### Beschreibung
Im Versuch 1 wird mithilfe des Teensy's ein einfacher Signalgenerator erstellt.

### Audio Routing
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br />
`#include <Audio.h>`<br />
`#include <Wire.h>`<br />
`#include <SPI.h>`<br />
`#include <SD.h>`<br />
`#include <SerialFlash.h>`<br /><br />

`// GUItool: begin automatically generated code`<br />
`AudioSynthWaveform       waveform1;      //xy=509,292`<br />
`AudioOutputI2S           audioOut;            //xy=672,291`<br />
`AudioConnection          patchCord1(waveform1, 0, audioOut, 0);`<br />
`AudioConnection          patchCord2(waveform1, 0, audioOut, 1);`<br />
`AudioControlSGTL5000     sgtl5000_1;     //xy=513,342`<br />
`// GUItool: end automatically generated code`<br />



### Code: