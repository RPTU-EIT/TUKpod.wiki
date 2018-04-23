**Was ist zu tun?**
* Wikipedia Artikel zur [Frequenzweiche](https://de.wikipedia.org/wiki/Frequenzweiche_(Lautsprecher)) lesen
* Kurzes Brainstorming über vorgehen in der Gruppe
* Audio Routing 
* Code implementieren
* Spektralanalyse
<br />

**Ziel:** 
* Frequenzweiche erstellen. 
<br />
<br />
Diese soll einmal tiefe Frequenzen, hohe Frequenzen und mittlere Frequenzen filtern. Die Frequenzweiche teilt das Spektrum des Audiosignals auf die zuständigen Lautsprecher (Hoch-, Mittel-, Tieftöner) auf. Sie stellt im Aufbau im Wesentlichen eine Kombination von mehreren Bandpassfiltern (Filter für bestimmte Frequenzbereiche) dar und ist im einfachsten Fall aus mehreren Spulen und Kondensatoren aufgebaut.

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
[https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example4.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example4.ino)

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
![spektrum-lowpass-400hz.jpg](images/versuch%204/ueberlagerung/spektrum-lowpass-400hz.jpg)<br /><br />
**Highpass 5000Hz:**<br />
![Highpass-5000Hz.jpg](images/versuch%204/ueberlagerung/Highpass-5000Hz.jpg)<br /><br />
**Lowpass & Highpass:**<br />
![spektrum-lowpass-400hz-highpass-5000Hz.jpg](images/versuch%204/ueberlagerung/spektrum-lowpass-400hz-highpass-5000Hz.jpg)<br /><br />
**Graphische Überlagerung:**<br />
![uberlagerung.png](images/versuch%204/ueberlagerung/uberlagerung.png)
In der Graphischen Überlagerung wird deutlich, dass die Überlagerung des Lowpasses (grün) und Highpasses (rot) mit geringer Abweichung mit dem blauen Graphen übereinstimmt. Die Abweichnung kann durch verschiedene Achsenskalierungen erklärt werden die bei der graphischen Überlagerung entstehen. Desweiteren tragen Messungenauigkeiten bzw. Schankungen der "Messgeräte" (Handy, USB-Interface, Audacity, Teensy) zu einer Verschiebung bei.