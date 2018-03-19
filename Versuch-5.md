### Beschreibung

### Audio Routing
![Versuch6-peak-meter.JPG](https://github.com/TUK-EIT/tukpod/blob/master/pictures/Versuch6-peak-meter.JPG)<br />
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
