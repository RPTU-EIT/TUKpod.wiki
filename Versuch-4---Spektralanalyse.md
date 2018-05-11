# Spektralanalyse
Um zu testen, ob unsere digitalen Filter funktioniert haben, wollen wir eine [Spektralanalyse](https://de.wikipedia.org/wiki/Spektrumanalysator) durchführen.
Mithilfe von [Audacity](https://www.audacityteam.org/) und einem Audio Interface (Focusrite Scarlett 2i2 1st gen) wird eine Spektralsanalyse durchgeführt.<br />
Die Spektralanalyse führen wir dann in Audacity durch, mit dem Tool unter **Analayse/"Spektrum zeichenen"**.

## Methode: 
* Aufzeichnung von demselben Liedausschnitt in drei Durchläufen:
  * Lowpass mit 400Hz und Q 0.7
  * Highpass mit 5000Hz und Q 0.7
  * Lowpass mit 400Hz, Highpass mit 5000Hz jeweils mit Q 0.7
* Spektralanalyse mit audacity für jede einzelne Aufnahme
* Graphische Überlagerung der Diagramme mithilfe von [GIMP](https://www.gimp.org/)

**Lowpass 400Hz:**<br />
![spektrum-lowpass-400hz.jpg](images/versuch%204/ueberlagerung/spektrum-lowpass-400hz.jpg)<br /><br />
**Highpass 5000Hz:**<br />
![Highpass-5000Hz.jpg](images/versuch%204/ueberlagerung/Highpass-5000Hz.jpg)<br /><br />
**Lowpass & Highpass:**<br />
![spektrum-lowpass-400hz-highpass-5000Hz.jpg](images/versuch%204/ueberlagerung/spektrum-lowpass-400hz-highpass-5000Hz.jpg)<br /><br />
**Graphische Überlagerung:**<br />
![uberlagerung.png](images/versuch%204/ueberlagerung/uberlagerung.png)
In der Graphischen Überlagerung wird deutlich, dass die Überlagerung des Lowpasses (grün) und Highpasses (rot) mit kleinem Fehler mit dem blauen Graphen übereinstimmt.<br />Die Abweichnung kann durch verschiedene Achsenskalierungen erklärt werden. Bei der graphischen Überlagerung können diese nicht vollständig ausgeglichen werden. Desweiteren tragen Messungenauigkeiten bzw. Schankungen der "Messgeräte" (Handy, USB-Interface, Audacity, Teensy) zu einer Verschiebung bei.