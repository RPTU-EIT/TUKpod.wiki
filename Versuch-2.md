**Ziel**: _Ausgabe eines externen audio Signals_
### Übersicht

### Beschreibung
In Versuch 2 möchten wir ein externes audio Signal (z.b. Klinke, USB, i2s, ...) an unseren Teensy anschließen und das Signal ohne Veränderung am Kopfhörer Ausgang ausgeben. Dies ist der nächste Schritt in für unseren tukpod.


![audioshield-top.jpg](https://github.com/TUK-EIT/tukpod/blob/master/wiki/versuch%202/audioshield-top.jpg)<br />
Details: [https://github.com/TUK-EIT/tukpod/wiki/Audioshield#technische-zeichnungen](https://github.com/TUK-EIT/tukpod/wiki/Audioshield#technische-zeichnungen)
### Audio Routing <br />
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br /><br />
![versuch2-audio-passThroughStereo.jpg](https://github.com/TUK-EIT/tukpod/blob/master/wiki/versuch%202/versuch2-audio-passThroughStereo.jpg)<br />
`// GUItool: begin automatically generated code`<br />
`AudioInputI2S            lineIn;         //xy=830`<br />
`AudioOutputI2S           audioOut;       //xy=980`<br />
`AudioConnection          patchCord1(lineIn, 0, audioOut, 0);`<br />
`AudioConnection          patchCord2(lineIn, 1, audioOut, 1);`<br />
`AudioControlSGTL5000     audioShield;     //xy=830,40`<br />
`// GUItool: end automatically generated code`<br />

### Code
[https://github.com/TUK-EIT/tukpod/blob/master/versuche/Versuch_2/Versuch_2.ino](https://github.com/TUK-EIT/tukpod/blob/master/versuche/Versuch_2/Versuch_2.ino)<br />
Der Code ist im Vergleich zum Code aus Versuch 1 deutlich übersichtlicher. Mit `audioShield.inputSelect(AUDIO_INPUT_LINEIN)` setzen wir den Input des audioShields auf den LineIn Input.