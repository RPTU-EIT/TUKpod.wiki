| | |
|-|-|
|**Was ist zu tun?**|Schaltung nach Plan auf Breadboard erstellen|
|                   |Audio Routing|
| |Code implementieren|
| |Eingabegerät anschließen und Lautstärke über Potentiometer steuern|
| | |
|**Ziel**:|Ausgabe eines externen audio Signals und Verwendung eines Poti zu Steuerung der Lautstärke|
# Beschreibung
In Versuch 2 möchten wir ein externes audio Signal (z.b. Klinke, USB, i2s, ...) an unseren Teensy anschließen und das Signal ohne Veränderung am Kopfhörer Ausgang ausgeben. Zudem möchten wir ein [Potentiometer](https://github.com/TUK-EIT/tukpod/wiki/Potentiometer) nutzen, um die Lautstärke am Kopfhörer Ausgang zu steuern.<br />

## 1. Funktion eines Potentiometers <br/>
<img src="https://user-images.githubusercontent.com/37539139/57986133-404a1200-7a71-11e9-81c5-d4e9fcd16f6b.jpg" width="200"><br/>
Ein Potentiometer ist ein elektrisches Bauelement mit einem Widerstand, dessen Werte mechanisch einstellbar sind.
Wie auf dem Bild oben zu sehen ist hat er drei Anschlüsse und wird als einstellbarer Spannungsteiler eingesetzt. Im folgenden ein Bild eines Spannungsteilers:<br/>
<img src="https://user-images.githubusercontent.com/37539139/57986255-f9f5b280-7a72-11e9-9d7f-dc7e57c83878.jpg" width="400"><br/>
Ein Spannungsteiler ist eine Reihenschaltung aus zwei elektrischen passiven Bauelementen (z.B. Widerstand, Kondensator oder Spule). Durch diese wird die Spannung aufgeteilt. Die jeweiligen Werte kann man über die Verhältnisse von<br/> **Teilspannung/Gesamtspannung = Teilwiderstand/Gesamtwiderstand** <br/>berechnen. 

## 2. Erstellen des Audio Systems (Audio Routing) <br/>
Im folgenden verwenden wir den USB Eingang. Das bedeutet unser Teensy wird uns als USB-Ausgabegerät in unserem Betriebssystem angezeigt. Lese bitte in der [PJRC Dokumentation](https://www.pjrc.com/teensy/gui/index.html?info=AudioInputUSB) im Fenster Info, um zu verstehen wie es funktioniert.<br />
Es ist **wichtig** das "Digital Audio Interface (Teensy Audio)" als Wiedergabegerät auszuwählen, wie es in der PJRC Dokumentation beschrieben ist. <br/>
Wir verwenden einen ähnlichen Aufbau, wie in Versuch 1. Das heißt du kannst entweder den Aufbau aus Versuch verwenden und statt "waveform" "usbIn" einbauen oder du baust es im Audio System Design Tool noch einmal selbst nach. Den Aufbau siehst du auf dem folgenden Bild.
 <br/> <br/>
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br/>
![versuch2-audio-passThroughStereo.jpg](images/versuch%202/versuch2-audio-passThroughStereo.jpg)<br/>
```c++
// GUItool: begin automatically generated code
AudioInputUSB            usbIn;           //xy=488,247`
AudioOutputI2S           audioOut;       //xy=648,247
AudioConnection          patchCord1(usbIn, 0, audioOut, 0);
AudioConnection          patchCord2(usbIn, 1, audioOut, 1);
AudioControlSGTL5000     audioShield;    //xy=501,286
// GUItool: end automatically generated code
```
<br />


## 3. Anpassung des C++ Codes und Test 
**Achtung:** Damit die Übertragung des Codes erfolgreich ist, muss unter **Werkzeuge/"USB Type"/Audio** eingestellt werden! <br/>
Für die anderen Versuche muss der USB Type wieder auf Serial eingestellt werden. <br/>
Um das Ganze übersichtlich zu halten haben wir dir den Code unter folgendem Link bereitgestellt:<br/>
[https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example2.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example2.ino) <br/> <br/>
Damit wir den Poti nutzen können, werden zuerst zwei Variablen festgelegt.
* Mit `int volumePin = A12` legen wir den physischen Pin am Teensy fest (hier [A12](https://github.com/TUK-EIT/tukpod/wiki/Teensy-3.5#pin-assignment))
* Mit `float maxVolume = 0.7` setzen wir eine Lautstärken Obergrenze.<br/>
* Damit unser Teensy jetzt weiß, wie er mit Pin A12 arbeiten kann, setzen wir mit der Zeile `pinMode(volumePin, INPUT)` den Modus auf INPUT. D.h. wir messen die Spannung an Pin A12. <br/>
* In der `loop()` Funktion überprüfen wir jetzt alle 20ms, ob am Lautstärkeregler gedreht wurde. Um dies festzustellen, speichern wir den aktuellen Wert des Eingangs in einer Variable `vol = analogRead(volumePin)`. Unsere Variable sollte nun Werte im Bereich zwischen 0 und 1023 haben. Um dies zu erzwingen nutzen wir die Funktion `constrain(vol, 0, 1023)` damit wir wirklich nur Wert zwischen 0 und 1023 bekommen. Lese bitt kurz unter folgendem Link nach, wie die Funktion `constrain()` funktioniert [https://www.arduino.cc/reference/en/language/functions/math/constrain/](https://www.arduino.cc/reference/en/language/functions/math/constrain/)<br/>
* Da wir aber die Lautstärke im Bereich zwischen 0 bis 1 benötigen (nachzulesen [https://www.pjrc.com/teensy/gui/index.html?info=AudioControlSGTL5000](https://www.pjrc.com/teensy/gui/index.html?info=AudioControlSGTL5000), rechte Spalte: _volume(level)_) transformieren wir den Wert mit `(vol/1023)*maxVolume` auf den passenden Wertebereich (hier 0 bis 0.7).<br/>
* Nun setzen wir mit `audioShield.volume(vol)` die Kopfhörer Lautstärke auf den passenden Wert.<br/>
Nun kannst du den Potentiometer in die Schaltung auf dem Breadboard einbauen und testen ob alles funktioniert hat. Deine Schaltung sollte ungefähr so aussehen:<br/>
<img src="https://user-images.githubusercontent.com/37539139/57986598-21e71500-7a77-11e9-8f92-f4cbb36f6422.jpg" width="300">
<img src="https://user-images.githubusercontent.com/37539139/57986626-902bd780-7a77-11e9-8187-099df0e5b382.jpg" width="300"> <br />

[Hier gehts weiter](https://github.com/TUK-EIT/tukpod/wiki/Versuch-3)