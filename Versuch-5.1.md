**Was ist zu tun?**
* Versuchsaufbau nach Schaltplan erstellen
* Audio Routing 
* Code implementieren
<br />

**Ziel:**
* Musik über Aussteuerungsanzeige visuell darstellen
<br />

### Beschreibung

In Versuch 5.1 wollen wir mittels 10 Leds die Amplitude des Line-In Signals analog darstellen.
Zur Vorlage der Schaltung sollte folgende Zeichnung dienen:

![ersuch5-peak-meter-circuit.jpg](images/versuch%205/versuch5-peak-meter-circuit.jpg)

### Audio Routing
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br />
![versuch5-peak-meter-gui.jpg](images/versuch%205/versuch5-peak-meter-gui.jpg)<br />
`// GUItool: begin automatically generated code`<br />
`AudioInputI2S            lineIn;         //xy=325,204`<br />
`AudioMixer4              mixer1;         //xy=563,133`<br />
`AudioOutputI2S           audioOut;       //xy=564,204`<br />
`AudioAnalyzePeak         peak1;          //xy=684,133`<br />
`AudioConnection          patchCord1(lineIn, 0, audioOut, 0);`<br />
`AudioConnection          patchCord2(lineIn, 0, mixer1, 0);`<br />
`AudioConnection          patchCord3(lineIn, 1, audioOut, 1);`<br />
`AudioConnection          patchCord4(lineIn, 1, mixer1, 3);`<br />
`AudioConnection          patchCord5(mixer1, peak1);`<br />
`AudioControlSGTL5000     audioShield;    //xy=340,265`<br />
`// GUItool: end automatically generated code`<br />

### Code
[https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example5-1.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example5-1.ino)