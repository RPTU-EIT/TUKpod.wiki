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
In Versuch 4 bauen wir eine Frequenzweiche mit einem Highpass und Lowpass. Da wir nur ein AudioShield zur Verfügung haben, werden wir auf den Stereo Sound verzichten müssen.<br />
_(Es gibt auch einen Ansatz für Quad Channel I2S Audio unter https://www.pjrc.com/store/teensy3_audio.html : Schematic, Version 2 oder https://www.sparkfun.com/news/2055)_<br /><br />
Damit sich das Hochpass Signal später nicht mit dem des Lowpass Signals vermischt, wird das Signal für den **Highpass auf den linken Channel** und das für dem **Lowpass auf dem rechten Channel** ausgegeben. Die Grenzfrequenz der jeweiligen Hoch-/oder Tieftönern muss auf diesen abgelesen werden.<br />
![versuch4-audio-routing.jpg](images/versuch%204/versuch4-audio-routing.jpg)<br />
```c++
// GUItool: begin automatically generated code
AudioInputI2S            lineIn;         //xy=185,291
AudioMixer4              mixer;         //xy=332,304
AudioFilterBiquad        biquadHighpass; //xy=545,284
AudioFilterBiquad        biquadLowpass; //xy=546,324
AudioOutputI2S           lineOut;        //xy=759,306
AudioConnection          patchCord1(lineIn, 0, mixer, 0);
AudioConnection          patchCord2(lineIn, 1, mixer, 1);
AudioConnection          patchCord3(mixer, biquadLowpass);
AudioConnection          patchCord4(mixer, biquadHighpass);
AudioConnection          patchCord5(biquadHighpass, 0, lineOut, 0);
AudioConnection          patchCord6(biquadLowpass, 0, lineOut, 1);
AudioControlSGTL5000     audioShield;    //xy=200,381
// GUItool: end automatically generated code
```

# Code
[https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example4.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example4.ino)<br /><br />


Im [nächsten Schritt](https://github.com/TUK-EIT/tukpod/wiki/Versuch-4---Spektralanalyse) führen wir eine Spektralanalyse durch, um zu überprüfen, ob unsere Filter ihre Funktion erfüllen.