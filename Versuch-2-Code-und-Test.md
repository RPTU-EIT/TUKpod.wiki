# Code
**Achtung:** _Damit die Übertragung des Codes erfolgreich ist, muss unter **Werkzeuge/"USB Type"/Audio** eingestellt werden!_<br />Für die anderen Versuche muss der USB Type wieder auf Serial eingestellt werden.<br />

[https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example2.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example2.ino)<br />
Damit wir den Poti nutzen können, werden zuerst zwei Variablen festgelegt.
* Mit `int volumePin = A12` legen wir den physischen Pin am Teensy fest (hier [A12](https://github.com/TUK-EIT/tukpod/wiki/Teensy-3.5#pin-assignment))
* Mit `float maxVolume = 0.7` setzen wir eine Lautstärken Obergrenze.<br />

Damit unser Teensy jetzt weiß, wie er mit Pin A12 arbeiten kann, setzen wir mit der Zeile `pinMode(volumePin, INPUT)` den Modus auf INPUT. D.h. wir messen die Spannung an Pin A12. <br />

In der `loop()` Funktion überprüfen wir jetzt alle 20ms, ob am Lautstärkeregler gedreht wurde. Um dies festzustellen, speichern wir den aktuellen Wert des Eingangs in einer Variable `vol = analogRead(volumePin)`. Unsere Variable sollte nun Werte im Bereich zwischen 0 und 1023 haben. Um dies zu erzwingen nutzen wir die Funktion `constrain(vol, 0, 1023)` damit wir wirklich nur Wert zwischen 0 und 1023 bekommen. [https://www.arduino.cc/reference/en/language/functions/math/constrain/](https://www.arduino.cc/reference/en/language/functions/math/constrain/)<br />

Da wir aber die Lautstärke im Bereich zwischen 0 bis 1 benötigen (nachzulesen [https://www.pjrc.com/teensy/gui/index.html?info=AudioControlSGTL5000](https://www.pjrc.com/teensy/gui/index.html?info=AudioControlSGTL5000), rechte Spalte: _volume(level)_) transformieren wir den Wert mit `(vol/1023)*maxVolume` auf den passenden Wertebereich (hier 0 bis 0.7).<br />

Anschließend setzen wir mit `audioShield.volume(vol)` die Kopfhörer Lautstärke auf den passenden Wert.