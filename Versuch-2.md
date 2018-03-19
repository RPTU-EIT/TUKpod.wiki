### Versuch 2 
In Versuch 2 soll der analoge Line In Input an den Teensy angeschlossen werden und dann über das AudioShield augegeben werden Line Out (Druchschleifen). Dabei werden keine Veränderungen am Signal vorgenommen.

### Audio Routing <br />
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br /><br />
![Versuch2-audio-passThroughStereo.JPG](https://github.com/TUK-EIT/tukpod/blob/master/pictures/Versuch2-audio-passThroughStereo.JPG)<br />
`#include <Audio.h>`<br />
`#include <Wire.h>`<br />
`#include <SPI.h>`<br />
`#include <SD.h>`<br />
`#include <SerialFlash.h>`<br /><br />

`// GUItool: begin automatically generated code`<br />
`AudioInputI2S            lineIn;           //xy=500,150`<br />
`AudioOutputI2S           audioOut;           //xy=650,150`<br />
`AudioConnection          patchCord1(lineIn, 0, audioOut, 0);`<br />
`AudioConnection          patchCord2(lineIn, 1, audioOut, 1);`<br />
`AudioControlSGTL5000     sgtl5000_1;     //xy=500,200`<br />
`// GUItool: end automatically generated code`<br />

### Code

 