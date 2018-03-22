In Versuch 2 soll der analoge Line-In Input an den Teensy angeschlossen werden und dann über das AudioShield augegeben werden Line-Out (Druchschleifen). Dabei werden keine Veränderungen am Signal vorgenommen.<br />
[https://www.pjrc.com/store/teensy3_audio.html](https://www.pjrc.com/store/teensy3_audio.html)<br />

![audioshield-top.jpg](https://github.com/TUK-EIT/tukpod/blob/dev/wiki/versuch%202/audioshield-top.jpg)

### Audio Routing <br />
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br /><br />
![versuch2-audio-passThroughStereo.jpg](https://github.com/TUK-EIT/tukpod/blob/dev/wiki/versuch%202/versuch2-audio-passThroughStereo.jpg)<br />
`#include <Audio.h>`<br />
`#include <Wire.h>`<br />
`#include <SPI.h>`<br />
`#include <SD.h>`<br />
`#include <SerialFlash.h>`<br />

`// GUItool: begin automatically generated code`<br />
`AudioInputI2S            lineIn;         //xy=830`<br />
`AudioOutputI2S           audioOut;       //xy=980`<br />
`AudioConnection          patchCord1(lineIn, 0, audioOut, 0);`<br />
`AudioConnection          patchCord2(lineIn, 1, audioOut, 1);`<br />
`AudioControlSGTL5000     audioShield;     //xy=830,40`<br />
`// GUItool: end automatically generated code`<br />

### Code

`#include <Audio.h>`<br />
`#include <Wire.h>`<br />
`#include <SPI.h>`<br />
`#include <SD.h>`<br />
`#include <SerialFlash.h>`<br />

`// GUItool: begin automatically generated code`<br />
`AudioInputI2S lineIn; //xy=830`<br />
`AudioOutputI2S audioOut; //xy=980`<br />
`AudioConnection patchCord1(lineIn, 0, audioOut, 0);`<br />
`AudioConnection patchCord2(lineIn, 1, audioOut, 1);`<br />
`AudioControlSGTL5000 audioShield; //xy=830,40`<br />
`// GUItool: end automatically generated code`<br />

`const int inputSource = AUDIO_INPUT_LINEIN;`<br />
`//const int inputSource = AUDIO_INPUT_MIC;`<br />

`void setup() {`<br />
  `AudioMemory(12);`<br />
  
  `audioShield.enable();`<br />
  `audioShield.inputSelect(inputSource);`<br />
  `audioShield.volume(0.5);`<br />
`}`<br />

`void loop() {`<br />
  `delay(100);`<br />
`}`<br />

 