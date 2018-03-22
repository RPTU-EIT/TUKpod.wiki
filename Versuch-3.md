In Versuch 3 wollen wir mithilfe eines Filters einen Tiefpass erstellen. 
Dieser soll ausschließlich die tiefen Frequenzen unter einer bestimmten Grenzfrequenz passieren lassen.

### Audio Routing
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br /><br />
![versuch3-audio-routing.jpg](https://github.com/TUK-EIT/tukpod/blob/dev/wiki/versuch%203/versuch3-audio-routing.jpg)

`#include <Wire.h>`<br />
`#include <SPI.h>`<br />
`#include <SD.h>`<br />
`#include <SerialFlash.h>`<br />

`// GUItool: begin automatically generated code`<br />
`AudioInputI2S            lineIn;           //xy=204,157`<br />
`AudioFilterBiquad        biquad1;        //xy=363,136`<br />
`AudioFilterBiquad        biquad2;        //xy=363,174`<br />
`AudioOutputI2S           lineOut;           //xy=521,157`<br />
`AudioConnection          patchCord1(lineIn, 0, biquad1, 0);`<br />
`AudioConnection          patchCord2(lineIn, 1, biquad2, 0);`<br />
`AudioConnection          patchCord3(biquad1, 0, lineOut, 0);`<br />
`AudioConnection          patchCord4(biquad2, 0, lineOut, 1);`<br />
`AudioControlSGTL5000     audioShield;     //xy=215,217`<br />
`// GUItool: end automatically generated code`<br />

### Code
`#include <Wire.h>`<br />
`#include <SPI.h>`<br />
`#include <SD.h>`<br />
`#include <SerialFlash.h>`<br />

`// GUItool: begin automatically generated code`<br />
`AudioInputI2S            lineIn;           //xy=204,157`<br />
`AudioFilterBiquad        biquad1;        //xy=363,136`<br />
`AudioFilterBiquad        biquad2;        //xy=363,174`<br />
`AudioOutputI2S           lineOut;           //xy=521,157`<br />
`AudioConnection          patchCord1(lineIn, 0, biquad1, 0);`<br />
`AudioConnection          patchCord2(lineIn, 1, biquad2, 0);`<br />
`AudioConnection          patchCord3(biquad1, 0, lineOut, 0);`<br />
`AudioConnection          patchCord4(biquad2, 0, lineOut, 1);`<br />
`AudioControlSGTL5000     audioShield;     //xy=215,217`<br />
`// GUItool: end automatically generated code`<br />
`const int myInput = AUDIO_INPUT_LINEIN;  // AUDIO_INPUT_MIC;`<br />

`void setup() {`<br />
  `AudioMemory(12);`<br />

  `audioShield.enable();  `<br />
  `audioShield.inputSelect(myInput);`<br />
  `audioShield.volume(0.6);`<br />

  `// Butterworth filter, 12 db/octave`<br />
  `biquad1.setLowpass(0, 400, 0.707);`<br />
  `biquad2.setLowpass(0, 400, 0.707);`<br />
`}`<br />


`void loop() {`<br />
  `delay(100);`<br />
`}`<br />