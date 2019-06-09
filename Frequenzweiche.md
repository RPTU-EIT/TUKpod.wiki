Wie Du bereits mit den vorangegangenen Versuchen gelernt hast, müssen wir die verschiedenen Frequenzen des Signals aufsplittern und am richtigen Ausgang ausgeben. Diesen Job übernimmt die Frequenzweiche. In unserem Fall übernehmen der Teensy und das AudioShield diesen Job für uns.
# Audio Routing 
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br />
![versuch4-audio-routing.jpg](images/versuch%204/versuch4-audio-routing.jpg)<br /><br />
```c++
// GUItool: begin automatically generated code
AudioInputI2S            lineIn;         //xy=525,332
AudioFilterBiquad        biquadLowpassRight; //xy=763,252
AudioFilterBiquad        biquadLowpassLeft; //xy=765,216
AudioFilterBiquad        biquadHighpassLeft; //xy=765,312
AudioFilterBiquad        biquadHighpassRight; //xy=765,351
AudioFilterBiquad        biquadBandpassLeft; //xy=767,401
AudioFilterBiquad        biquadBandpassRight; //xy=767,440
AudioMixer4              mixerRight;     //xy=1000,374
AudioMixer4              mixerLeft;      //xy=1001,284
AudioOutputI2S           lineOut;        //xy=1154,328
AudioConnection          patchCord1(lineIn, 0, biquadLowpassLeft, 0);
AudioConnection          patchCord2(lineIn, 0, biquadHighpassLeft, 0);
AudioConnection          patchCord3(lineIn, 0, biquadBandpassLeft, 0);
AudioConnection          patchCord4(lineIn, 1, biquadHighpassRight, 0);
AudioConnection          patchCord5(lineIn, 1, biquadLowpassRight, 0);
AudioConnection          patchCord6(lineIn, 1, biquadHighpassRight, 0);
AudioConnection          patchCord7(lineIn, 1, biquadBandpassRight, 0);
AudioConnection          patchCord8(biquadLowpassRight, 0, mixerRight, 0);
AudioConnection          patchCord9(biquadLowpassLeft, 0, mixerLeft, 0);
AudioConnection          patchCord10(biquadHighpassLeft, 0, mixerLeft, 1);
AudioConnection          patchCord11(biquadHighpassRight, 0, mixerRight, 1);
AudioConnection          patchCord12(biquadBandpassLeft, 0, mixerLeft, 2);
AudioConnection          patchCord13(biquadBandpassRight, 0, mixerRight, 2);
AudioConnection          patchCord14(mixerRight, 0, lineOut, 1);
AudioConnection          patchCord15(mixerLeft, 0, lineOut, 0);
AudioControlSGTL5000     audioShield;    //xy=540,446
// GUItool: end automatically generated code
```
# Code
[https://github.com/TUK-EIT/tukpod/blob/master/src/tukpod.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/tukpod.ino)