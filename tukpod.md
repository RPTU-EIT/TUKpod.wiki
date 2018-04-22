
### Audio Routing
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br />
![versuch4-audio-routing.jpg](images/versuch%204/versuch4-audio-routing.jpg)<br /><br />
`// GUItool: begin automatically generated code`<br />
`AudioInputI2S            lineIn;         //xy=525,332`<br />
`AudioFilterBiquad        biquadLowpassRight; //xy=763,252`<br />
`AudioFilterBiquad        biquadLowpassLeft; //xy=765,216`<br />
`AudioFilterBiquad        biquadHighpassLeft; //xy=765,312`<br />
`AudioFilterBiquad        biquadHighpassRight; //xy=765,351`<br />
`AudioFilterBiquad        biquadBandpassLeft; //xy=767,401`<br />
`AudioFilterBiquad        biquadBandpassRight; //xy=767,440`<br />
`AudioMixer4              mixerRight;     //xy=1000,374`<br />
`AudioMixer4              mixerLeft;      //xy=1001,284`<br />
`AudioOutputI2S           lineOut;        //xy=1154,328`<br />
`AudioConnection          patchCord1(lineIn, 0, biquadLowpassLeft, 0);`<br />
`AudioConnection          patchCord2(lineIn, 0, biquadHighpassLeft, 0);`<br />
`AudioConnection          patchCord3(lineIn, 0, biquadBandpassLeft, 0);`<br />
`AudioConnection          patchCord4(lineIn, 1, biquadHighpassRight, 0);`<br />
`AudioConnection          patchCord5(lineIn, 1, biquadLowpassRight, 0);`<br />
`AudioConnection          patchCord6(lineIn, 1, biquadHighpassRight, 0);`<br />
`AudioConnection          patchCord7(lineIn, 1, biquadBandpassRight, 0);`<br />
`AudioConnection          patchCord8(biquadLowpassRight, 0, mixerRight, 0);`<br />
`AudioConnection          patchCord9(biquadLowpassLeft, 0, mixerLeft, 0);`<br />
`AudioConnection          patchCord10(biquadHighpassLeft, 0, mixerLeft, 1);`<br />
`AudioConnection          patchCord11(biquadHighpassRight, 0, mixerRight, 1);`<br />
`AudioConnection          patchCord12(biquadBandpassLeft, 0, mixerLeft, 2);`<br />
`AudioConnection          patchCord13(biquadBandpassRight, 0, mixerRight, 2);`<br />
`AudioConnection          patchCord14(mixerRight, 0, lineOut, 1);`<br />
`AudioConnection          patchCord15(mixerLeft, 0, lineOut, 0);`<br />
`AudioControlSGTL5000     audioShield;    //xy=540,446`<br />
`// GUItool: end automatically generated code`<br />


### Code
[https://github.com/TUK-EIT/tukpod/blob/master/versuche/Versuch_4/Versuch_4.ino](https://github.com/TUK-EIT/tukpod/blob/master/versuche/Versuch_4/Versuch_4.ino)