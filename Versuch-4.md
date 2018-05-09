| | |
|-|-|
|**Was ist zu tun?**|Wikipedia Artikel zur [Frequenzweiche](https://de.wikipedia.org/wiki/Frequenzweiche_(Lautsprecher)) lesen|
| |Kurzes Brainstorming über vorgehen in der Gruppe|
| |Audio Routing |
| |Code implementieren|
| |Spektralanalyse|
| | |
|**Ziel:**|Frequenzweiche erstellen|

Die Frequenzweiche soll einmal tiefe Frequenzen, hohe Frequenzen und mittlere Frequenzen filtern. Diese teilt das Spektrum des Audiosignals auf die zuständigen Lautsprecher (Hoch-, Mittel-, Tieftöner) auf. Sie stellt im Aufbau im Wesentlichen eine Kombination von mehreren Bandpassfiltern (Filter für bestimmte Frequenzbereiche) dar.<br />
Eine herkömmliche Frequenzweiche (Passiv) ist analog, d.h. diese Bestand aus [Kondensatoren](https://de.wikipedia.org/wiki/Kondensator_(Elektrotechnik)), [Spulen](https://de.wikipedia.org/wiki/Spule_(Elektrotechnik)) und [Widerständen](https://de.wikipedia.org/wiki/Elektrischer_Widerstand), die ein Netzwerk bilden.<br />
Wir bauen für den TukPod eine digitale Frequenzweiche, welche die Signale digital (durch [Algorithmen](https://de.wikipedia.org/wiki/Algorithmus)) filtert. Die analogen Signale werden zuvor mit einem [A/D-Wandler](https://de.wikipedia.org/wiki/Analog-Digital-Umsetzer) in ein digitales Signal "übersetzt".


# Audio Routing
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br />
![versuch4-audio-routing.jpg](images/versuch%204/versuch4-audio-routing.jpg)<br />
```c++
// GUItool: begin automatically generated code
AudioInputI2S            lineIn;           //xy=336,301
AudioFilterBiquad        biquadLowpassRight; //xy=592,225
AudioFilterBiquad        biquadLowpassLeft; //xy=594,189
AudioFilterBiquad        biquadHighpassLeft; //xy=594,285
AudioFilterBiquad        biquadHighpassRight; //xy=594,324
AudioFilterBiquad        biquadBandpassLeft; //xy=596,374
AudioFilterBiquad        biquadBandpassRight; //xy=596,413
AudioMixer4              mixerRight;     //xy=829,347
AudioMixer4              mixerLeft;      //xy=830,257
AudioOutputI2S           lineOut;        //xy=983,301
AudioConnection          patchCord1(lineIn, 0, biquadLowpassLeft, 0);
AudioConnection          patchCord2(lineIn, 0, biquadHighpassLeft, 0);
AudioConnection          patchCord3(lineIn, 0, biquadBandpassLeft, 0);
AudioConnection          patchCord4(lineIn, 1, biquadLowpassRight, 0);
AudioConnection          patchCord5(lineIn, 1, biquadHighpassRight, 0);
AudioConnection          patchCord6(lineIn, 1, biquadBandpassRight, 0);
AudioConnection          patchCord7(biquadLowpassRight, 0, mixerRight, 0);
AudioConnection          patchCord8(biquadLowpassLeft, 0, mixerLeft, 0);
AudioConnection          patchCord9(biquadHighpassLeft, 0, mixerLeft, 1);
AudioConnection          patchCord10(biquadHighpassRight, 0, mixerRight, 1);
AudioConnection          patchCord11(biquadBandpassLeft, 0, mixerLeft, 2);
AudioConnection          patchCord12(biquadBandpassRight, 0, mixerRight, 2);
AudioConnection          patchCord13(mixerRight, 0, lineOut, 1);
AudioConnection          patchCord14(mixerLeft, 0, lineOut, 0);
AudioControlSGTL5000     audioShield;    //xy=351.,461
// GUItool: end automatically generated code
```

# Code
[https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example4.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example4.ino)<br /><br />


Im [nächsten Schritt](https://github.com/TUK-EIT/tukpod/wiki/Versuch-4---Spektralanalyse) führen wir eine Spektralanalyse durch, um zu überprüfen, ob unsere Filter ihre Funktion erfüllen.