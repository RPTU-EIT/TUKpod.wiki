Nun wollen wir eine Frequenzweiche erstellen. Diese soll einmal tiefe Frequenzen, hohe Frequenzen und mittlere Frequenzen filtern. Die Frequenzweiche teilt das Spektrum des Audiosignals auf die zuständigen Lautsprecher (Hoch-, Mittel-, Tieftöner) auf. Sie stellt im Aufbau im Wesentlichen eine Kombination von mehreren Bandpassfiltern (Filter für bestimmte Frequenzbereiche) dar und ist im einfachsten Fall aus mehreren Spulen und Kondensatoren aufgebaut.

### Audio Routing
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br />
![versuch4-audio-routing.jpg](https://github.com/TUK-EIT/tukpod/blob/dev/wiki/versuch%204/versuch4-audio-routing.jpg)<br /><br />
`// GUItool: begin automatically generated code`<br />
`AudioInputI2S            lineIn;         //xy=349,269`<br />
`AudioFilterBiquad        biquadLowpassRight;        //xy=587,189`<br />
`AudioFilterBiquad        biquadLowpassLeft;        //xy=589,153`<br />
`AudioFilterBiquad        biquadHighpassLeft;        //xy=589,249`<br />
`AudioFilterBiquad        biquadHighpassRight;        //xy=589,288`<br />
`AudioFilterBiquad        biquadBandpassLeft; //xy=591,338`<br />
`AudioFilterBiquad        biquadBandpassRight; //xy=591,377`<br />
`AudioMixer4              mixerRight;         //xy=824,311`<br />
`AudioMixer4              mixerLeft;         //xy=825,221`<br />
`AudioOutputI2S           lineOut;        //xy=978,265`<br />
`AudioConnection          patchCord1(lineIn, 0, biquadLowpassLeft, 0);`<br />
`AudioConnection          patchCord2(lineIn, 0, biquadHighpassLeft, 0);`<br />
`AudioConnection          patchCord3(lineIn, 0, biquadBandpassLeft, 0);`<br />
`AudioConnection          patchCord4(lineIn, 1, biquadHighpassRight, 0);`<br />
`AudioConnection          patchCord5(lineIn, 1, biquadLowpassRight, 0);`<br />
`AudioConnection          patchCord6(lineIn, 1, biquadHighpassRight, 0);`<br />
`AudioConnection          patchCord7(biquadLowpassRight, 0, mixerRight, 0);`<br />
`AudioConnection          patchCord8(biquadLowpassLeft, 0, mixerLeft, 0);`<br />
`AudioConnection          patchCord9(biquadHighpassLeft, 0, mixerLeft, 1);`<br />
`AudioConnection          patchCord10(biquadHighpassRight, 0, mixerRight, 1);`<br />
`AudioConnection          patchCord11(biquadBandpassLeft, 0, mixerLeft, 2);`<br />
`AudioConnection          patchCord12(biquadHighpassRight, 0, mixerRight, 2);`<br />
`AudioConnection          patchCord13(mixerRight, 0, lineOut, 1);`<br />
`AudioConnection          patchCord14(mixerLeft, 0, lineOut, 0);`<br />
`AudioControlSGTL5000     audioShield;     //xy=364,383`<br />
`// GUItool: end automatically generated code`<br />
