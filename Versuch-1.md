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
`AudioSynthWaveform       waveform1;      //xy=673,216`<br />
`AudioOutputI2S           i2s;           //xy=836,215`<br />
`AudioConnection          patchCord1(waveform1, 0, i2s, 0);`<br />
`AudioConnection          patchCord2(waveform1, 0, i2s, 1);`<br />
`AudioControlSGTL5000     sgtl5000_1;     //xy=677,266`<br />
`// GUItool: end automatically generated code`<br />


### Code: