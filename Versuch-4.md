**Ziel:** _Frequenzweiche erstellen._ 
<br />
<br />
Diese soll einmal tiefe Frequenzen, hohe Frequenzen und mittlere Frequenzen filtern. Die Frequenzweiche teilt das Spektrum des Audiosignals auf die zuständigen Lautsprecher (Hoch-, Mittel-, Tieftöner) auf. Sie stellt im Aufbau im Wesentlichen eine Kombination von mehreren Bandpassfiltern (Filter für bestimmte Frequenzbereiche) dar und ist im einfachsten Fall aus mehreren Spulen und Kondensatoren aufgebaut.

### Audio Routing
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br />
![versuch4-audio-routing.jpg](https://github.com/TUK-EIT/tukpod/blob/master/wiki/versuch%204/versuch4-audio-routing.jpg)<br /><br />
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

### Code
[https://github.com/TUK-EIT/tukpod/blob/master/versuche/Versuch_4/Versuch_4.ino](https://github.com/TUK-EIT/tukpod/blob/master/versuche/Versuch_4/Versuch_4.ino)

### Spektralanalyse
Um zu testen, ob unsere digitalen Filter funktioniert haben, wollen wir eine [Spektralanalyse](https://de.wikipedia.org/wiki/Spektrumanalysator) durchführen.
Mithilfe von [Audacity](https://www.audacityteam.org/) und einem Audio Interface (Focusrite Scarlett 2i2 1st gen) wird eine Spektralsanalyse durchgeführt (Analayse/Spektrum zeichenen).

Methode: 
* Aufzeichnung von demselben Liedausschnitt in drei Durchläufen:
  * Lowpass mit 400Hz und Q 0.7
  * Highpass mit 5000Hz und Q 0.7
  * Lowpass mit 400Hz, Highpass mit 5000Hz jeweils mit Q 0.7
* Spektralanalyse mit audacity für jede aufnahme
* Graphische Überlagerung der Diagramme mithilfe von [GIMP](https://www.gimp.org/)

**Lowpass 400Hz:**<br />
![spektrum-lowpass-400hz.jpg](https://github.com/TUK-EIT/tukpod/blob/master/wiki/versuch%204/ueberlagerung/spektrum-lowpass-400hz.jpg)<br /><br />
**Highpass 5000Hz:**<br />
![Highpass-5000Hz.jpg](https://github.com/TUK-EIT/tukpod/blob/master/wiki/versuch%204/ueberlagerung/Highpass-5000Hz.jpg)<br /><br />
**Lowpass & Highpass:**<br />
![spektrum-lowpass-400hz-highpass-5000Hz.jpg](https://github.com/TUK-EIT/tukpod/blob/master/wiki/versuch%204/ueberlagerung/spektrum-lowpass-400hz-highpass-5000Hz.jpg)<br /><br />
**Graphische Überlagerung:**<br />
![uberlagerung.png](https://github.com/TUK-EIT/tukpod/blob/master/wiki/versuch%204/ueberlagerung/uberlagerung.png)
In der Graphischen Überlagerung wird deutlich, dass die Überlagerung des Lowpasses (grün) und Highpasses (rot) mit geringer Abweichung mit dem blauen Graphen übereinstimmt. Die Abweichnung kann durch verschiedene Achsenskalierungen erklärt werden die bei der graphischen Überlagerung entstehen. Desweiteren tragen Messungenauigkeiten bzw. Schankungen der "Messgeräte" (Handy, USB-Interface, Audacity, Teensy) zu einer Verschiebung bei.