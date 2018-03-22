### Beschreibung
Versuch 5.2. Wir versuchen nun die Amplitude des Line-In Signals digital darzustellen.

### Audio Routing

### Code
Code von: [https://github.com/PaulStoffregen/Audio/blob/master/examples/Analysis/PeakMeterStereo/PeakMeterStereo.ino](https://github.com/PaulStoffregen/Audio/blob/master/examples/Analysis/PeakMeterStereo/PeakMeterStereo.ino)

/* Stereo peak meter example, assumes Audio adapter but just uses terminal so no more parts required.

This example code is in the public domain
*/

`#include <Audio.h>`<br />
`#include <Wire.h>`<br />
`#include <SPI.h>`<br />
`#include <SD.h>`<br />
`#include <SerialFlash.h>`<br />

`const int myInput = AUDIO_INPUT_LINEIN;`<br />
`// const int myInput = AUDIO_INPUT_MIC;`<br />

`AudioInputI2S        audioInput;         // audio shield: mic or line-in`<br />
`AudioAnalyzePeak     peak_L;`<br />
`AudioAnalyzePeak     peak_R;`<br />
`AudioOutputI2S       audioOutput;        // audio shield: headphones & line-out`<br />

`AudioConnection c1(audioInput,0,peak_L,0);`<br />
`AudioConnection c2(audioInput,1,peak_R,0);`<br />
`AudioConnection c3(audioInput,0,audioOutput,0);`<br />
`AudioConnection c4(audioInput,1,audioOutput,1);`<br />

`AudioControlSGTL5000 audioShield;`<br />

`void setup() {`<br />
  `AudioMemory(6);`<br />
  `audioShield.enable();`<br />
  `audioShield.inputSelect(myInput);`<br />
  `audioShield.volume(0.5);`<br />
  `Serial.begin(9600);`<br />
`}`<br />

`// for best effect make your terminal/monitor a minimum of 62 chars wide and as high as you can.`<br />

`elapsedMillis fps;`<br />
`uint8_t cnt=0;`<br />

`void loop() {`<br />
  `if(fps > 24) {`<br />
    `if (peak_L.available() && peak_R.available()) {`<br />
      `fps=0;`<br />
      `uint8_t leftPeak=peak_L.read() * 30.0;`<br />
      `uint8_t rightPeak=peak_R.read() * 30.0;`<br />

      `for(cnt=0;cnt<30-leftPeak;cnt++) {`<br />
        `Serial.print(" ");`
      `}`
      `while(cnt++<30) {`
        `Serial.print("<");`
      `}`
      `Serial.print("||");`
      `for(cnt=0;cnt<rightPeak;cnt++) {`
        `Serial.print(">");`
      `}`
      `while(cnt++<30) {`
        `Serial.print(" ");`
      `}`
      `Serial.println();`
    `}`
  `}`<br />
`}`<br />