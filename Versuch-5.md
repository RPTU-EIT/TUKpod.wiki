### Beschreibung

In Versuch 5 wollen wir mittels 10 Leds die Amplitude des Line-In Signals darstellen.
Zur Vorlage der Schaltung sollte folgende Zeichnung dienen:

![ersuch5-peak-meter-circuit.jpg](https://github.com/TUK-EIT/tukpod/blob/dev/wiki/versuch%205/versuch5-peak-meter-circuit.jpg)

### Audio Routing
![versuch5-peak-meter-gui.jpg](https://github.com/TUK-EIT/tukpod/blob/dev/wiki/versuch%205/versuch5-peak-meter-gui.jpg)<br />
`#include <Audio.h>`<br />
`#include <Wire.h>`<br />
`#include <SPI.h>`<br />
`#include <SD.h>`<br />
`#include <SerialFlash.h>`<br />

`// GUItool: begin automatically generated code`<br />
`AudioInputI2S            lineIn;         //xy=325,204`<br />
`AudioMixer4              mixer1;         //xy=563,133`<br />
`AudioOutputI2S           audioOut;       //xy=564,204`<br />
`AudioAnalyzePeak         peak1;          //xy=684,133`<br />
`AudioConnection          patchCord1(lineIn, 0, audioOut, 0);`<br />
`AudioConnection          patchCord2(lineIn, 0, mixer1, 0);`<br />
`AudioConnection          patchCord3(lineIn, 1, audioOut, 1);`<br />
`AudioConnection          patchCord4(lineIn, 1, mixer1, 3);`<br />
`AudioConnection          patchCord5(mixer1, peak1);`<br />
`AudioControlSGTL5000     audioShield;    //xy=340,265`<br />
`// GUItool: end automatically generated code`<br />

### Code
`#include <Audio.h>`<br />
`#include <Wire.h>`<br />
`#include <SPI.h>`<br />
`#include <SD.h>`<br />
`#include <SerialFlash.h>`<br />

`// GUItool: begin automatically generated code`<br />
`AudioInputI2S            lineIn;         //xy=345,223`<br />
`AudioMixer4              mixer1;         //xy=583,127`<br />
`AudioOutputI2S           audioOut;       //xy=598,221`<br />
`AudioAnalyzePeak         peak1;          //xy=747,122`<br />
`AudioConnection          patchCord1(lineIn, 0, audioOut, 0);`<br />
`AudioConnection          patchCord2(lineIn, 0, mixer1, 0);`<br />
`AudioConnection          patchCord3(lineIn, 1, audioOut, 1);`<br />
`AudioConnection          patchCord4(lineIn, 1, mixer1, 3);`<br />
`AudioConnection          patchCord5(mixer1, peak1);`<br />
`AudioControlSGTL5000     audioShield;    //xy=345,263`<br />
`// GUItool: end automatically generated code`<br />

`int leds[] = {A13, A14, A15, A16, A17, A18, A19, A20, A21, A22};`<br />
`const int ledAnzahl = 10;`<br />

`void setPeak (int);`<br />

`const int inputSource = AUDIO_INPUT_LINEIN;`<br />
`//const int inputSource = AUDIO_INPUT_MIC;`<br />

`void setup() {`<br />
  `AudioMemory(12);`<br />
  `audioShield.enable();`<br />
  `audioShield.inputSelect(inputSource);`<br />
  `audioShield.volume(0.60);`<br />
  `int i;`<br />
  `for (i=0; i<ledAnzahl; i++){`<br />
    `pinMode(leds[i], OUTPUT);`<br />
  `}`<br />
`}`<br />

`void loop() {`<br />
  `if (peak1.available()){`<br />
    `int monoPeak = (int) (peak1.read()*10.0);`<br />
    `setPeak(monoPeak);`<br />
  `}`<br />
  `delay(75); //fps 50`<br />
`}`<br />

`void setPeak (int level){`<br />
  `int i;`<br />
  `if (level<=ledAnzahl && level>=0){`<br />
    `for (i=0; i<ledAnzahl; i++){`<br />
      `if (i<=level){`<br />
        `analogWrite(leds[i], 255);`<br />
      `}`<br />
      `else{`<br />
        `analogWrite(leds[i], 0);`<br />
      `}`<br />
    `}`<br />
  `}`<br />
`}`<br />