| | |
|-|-|
|**Was ist zu tun?**|Versuchsaufbau nach Schaltplan erstellen|
| |Audio Routing |
| |Code schreiben und testen<br />|
| | |
|**Ziel:**|Musik über Aussteuerungsanzeige visuell darstellen|

# Beschreibung

In Versuch 5.1 wollen wir, mittels 10 Leds, die Amplitude des Line-In Signals analog darstellen. Diese Funktion findet sich oft in Audiogeräten wie Mischpulten, Equalizern, Effektgeräten, etc und dient als Anzeige der Lautstärke. Die 10 LEDs werden mit den analogen Ausgängen am Teensy-Board verbunden. Jede LED wird mit einem 470 Ohm Widerstand in Reihe geschaltet. Zuletzt wird der Stromkreis durch die Verbindung zum Ground-Anschluss des Boards geschlossen.
<br />
Zur Vorlage der Schaltung dient folgende Zeichnung:

![ersuch5-peak-meter-circuit.jpg](images/versuch%205/versuch5-peak-meter-circuit.jpg)

# Audio Routing
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br />
![versuch5-peak-meter-gui.jpg](images/versuch%205/versuch5-peak-meter-gui.jpg)<br />
```c++
// GUItool: begin automatically generated code
AudioInputI2S            lineIn;         //xy=325,204
AudioMixer4              mixer1;         //xy=563,133
AudioOutputI2S           audioOut;       //xy=564,204
AudioAnalyzePeak         peak1;          //xy=684,133
AudioConnection          patchCord1(lineIn, 0, audioOut, 0);
AudioConnection          patchCord2(lineIn, 0, mixer1, 0);
AudioConnection          patchCord3(lineIn, 1, audioOut, 1);
AudioConnection          patchCord4(lineIn, 1, mixer1, 3);
AudioConnection          patchCord5(mixer1, peak1);
AudioControlSGTL5000     audioShield;    //xy=340,265
// GUItool: end automatically generated code
```
# Code
Hier gibt es den Code:<br/>
[https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example5-1.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example5-1.ino)<br/> <br/>
[Hier gehts weiter](https://github.com/TUK-EIT/tukpod/wiki/Versuch-5.2)