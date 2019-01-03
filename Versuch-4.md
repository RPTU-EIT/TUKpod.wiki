| | |
|-|-|
|**Was ist zu tun?**|1. Wikipedia Artikel zur [Frequenzweiche](https://de.wikipedia.org/wiki/Frequenzweiche_(Lautsprecher)) lesen|
| |2. Kurzes Brainstorming über vorgehen in der Gruppe|
| |3. Audio Routing |
| |4. Code implementieren|
| |5. Spektralanalyse|
| | |
|**Ziel:**|Das Erstellen einer Frequenzweiche|

# Beschreibung
Die Frequenzweiche soll einmal tiefe Frequenzen, hohe Frequenzen und mittlere Frequenzen filtern. Diese teilt das Spektrum des Audiosignals auf die zuständigen Lautsprecher (Hoch-, Mittel-, Tieftöner) auf. Sie stellt im Aufbau im Wesentlichen eine Kombination von mehreren Bandpassfiltern (Filter für bestimmte Frequenzbereiche) dar.<br />
Eine herkömmliche Frequenzweiche (Passiv) ist analog, d.h. diese Bestand aus [Kondensatoren](https://de.wikipedia.org/wiki/Kondensator_(Elektrotechnik)), [Spulen](https://de.wikipedia.org/wiki/Spule_(Elektrotechnik)) und [Widerständen](https://de.wikipedia.org/wiki/Elektrischer_Widerstand), die ein Netzwerk bilden.<br />
Wir bauen für den TukPod eine digitale Frequenzweiche, welche die Signale digital (durch [Algorithmen](https://de.wikipedia.org/wiki/Algorithmus)) filtert. Die analogen Signale werden zuvor mit einem [A/D-Wandler](https://de.wikipedia.org/wiki/Analog-Digital-Umsetzer) in ein digitales Signal "übersetzt".

## 1. Recherche Frequenzweiche<br/>
Informiere Dich noch einmal über die Funktion einer Frequenzweiche. Lese hierzu den [Artikel](https://de.wikipedia.org/wiki/Frequenzweiche_(Lautsprecher)) durch. Falls du vorhin die Chance zur Recherche in unserer Fachbereichsbibliothek nicht genutzt hast, so empfehlen wir dir das nun zu tun. Gerne kannst du das zusammen mit deinem Gruppenpartner erledigen. Hier noch einmal zwei Buchvorschläge zum Thema Frequenzweiche:<br/>
---------Buchvorschläge Thema Frequenzweiche-----------------

## 2. Brainstorming in der Gruppe 
Tauscht euch nun in der Gruppe über euer Vorgehen aus. Habt ihr die Funktion einer Frequenzweiche verstanden? Falls nicht, so erklärt es euch gegenseitig. Erst wenn du etwas gut und einfach erklären kannst, hast du es auch richtig verstanden.<br/> Ist dies erledigt, so könnt ihr nun mit dem Audio Routing beginnen.


## 3. Audio Routing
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

## 4. Code
Hier gibt es den Code:<br/>[https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example4.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example4.ino)<br /><br />


Im [nächsten Schritt](https://github.com/TUK-EIT/tukpod/wiki/Versuch-4---Spektralanalyse) führen wir eine Spektralanalyse durch, um zu überprüfen, ob unsere Filter ihre Funktion erfüllen.
## 5. Spektralanalyse
Um zu testen, ob unsere digitalen Filter funktioniert haben, wollen wir eine [Spektralanalyse](https://de.wikipedia.org/wiki/Spektrumanalysator) durchführen.
Mithilfe von [Audacity](https://www.audacityteam.org/) und einem Audio Interface (Focusrite Scarlett 2i2 1st gen) wird eine Spektralsanalyse durchgeführt.<br/>
In Audacity verwenden wir das Tool unter **Analayse/"Spektrum zeichenen"**.<br/> <br/>
**Methode:** 
* Aufzeichnung von demselben Liedausschnitt in drei Durchläufen:
  * Lowpass mit 400Hz und Q 0.7
  * Highpass mit 5000Hz und Q 0.7
  * Lowpass mit 400Hz, Highpass mit 5000Hz jeweils mit Q 0.7
* Spektralanalyse mit audacity für jede einzelne Aufnahme
* Graphische Überlagerung der Diagramme mithilfe von [GIMP](https://www.gimp.org/)<br/> <br/>
**Lowpass 400Hz:**<br/>
![spektrum-lowpass-400hz.jpg](images/versuch%204/ueberlagerung/spektrum-lowpass-400hz.jpg)<br/> <br/>
**Highpass 5000Hz:**<br/>
![Highpass-5000Hz.jpg](images/versuch%204/ueberlagerung/Highpass-5000Hz.jpg)<br/> <br/>
**Lowpass & Highpass:**<br/>
![spektrum-lowpass-400hz-highpass-5000Hz.jpg](images/versuch%204/ueberlagerung/spektrum-lowpass-400hz-highpass-5000Hz.jpg)<br/> <br/>
**Graphische Überlagerung:**<br/>
![uberlagerung.png](images/versuch%204/ueberlagerung/uberlagerung.png)
<br/>In der Graphischen Überlagerung wird deutlich, dass die Überlagerung des Lowpasses (grün) und Highpasses (rot) mit kleinem Fehler mit dem blauen Graphen übereinstimmt.<br />Die Abweichnung kann durch verschiedene Achsenskalierungen erklärt werden. Bei der graphischen Überlagerung können diese nicht vollständig ausgeglichen werden. Desweiteren tragen Messungenauigkeiten bzw. Schankungen der "Messgeräte" (Handy, USB-Interface, Audacity, Teensy) zu einer Verschiebung bei.<br/>
[Weiter zu den Zusatzversuchen](https://github.com/TUK-EIT/tukpod/wiki/Versuch-5.1-(Zusatz))