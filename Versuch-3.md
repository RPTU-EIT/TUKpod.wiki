| | |
|-|-|
|**Was ist zu tun?**|[Wikipedia Artikel](https://en.wikipedia.org/wiki/Audio_filter) über Audio Filter lesen|
| |Recherche zur allgemeinen Funktionsweise von Frequenzweichen|
| |Filter erstellen (Audio Routing)|
| |Code implementieren|
| |Kurzes Brainstorming über über Funktion und Einsatz von Filtern|
| | |
|**Ziel:**|Mithilfe eines [Filters](https://en.wikipedia.org/wiki/Audio_filter) einen Tiefpass erstellen. Dieser soll ausschließlich die tiefen Frequenzen unter einer bestimmten Grenzfrequenz passieren lassen.|
# Beschreibung
In Versuch 3 möchten wir in Aussicht auf Versuch 4 einen digitalen Filter mit dem Teensy realisieren. Durch Variation der der Grenzfrequenz und der Güte solltest du in der Lage sein Unterschiede in der Ausgabe zu hören.<br />

Ab Versuch 3 sollst du eigenständig arbeiten. D.h. die Versuche sind nicht mehr so ausführlich dokumentiert wie in Versuch 1 & 2. Erarbeite anhand der gegeben Materialen und Quellen im Wiki die letzten Versuche (3 & 4) selbstständig.
# Audio Routing
In diesem Versuch möchten wir den analogen LineIn Eingang nutzen. Dazu müssen wir die Kabel wie im Bild gezeigt anschließen. Details zum Anschluss finden sich unter: [https://github.com/TUK-EIT/tukpod/wiki/Audioshield#technische-zeichnungen](https://github.com/TUK-EIT/tukpod/wiki/Audioshield#technische-zeichnungen)
![audioshield-top.jpg](images/versuch%202/audioshield-top.jpg)<br />

[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br /><br />
![versuch3-audio-routing.jpg](images/versuch%203/versuch3-audio-routing.jpg)
```c++
// GUItool: begin automatically generated code
AudioInputI2S            lineIn;           //xy=204,157
AudioFilterBiquad        biquad1;        //xy=363,136
AudioFilterBiquad        biquad2;        //xy=363,174
AudioOutputI2S           lineOut;           //xy=521,157
AudioConnection          patchCord1(lineIn, 0, biquad1, 0);
AudioConnection          patchCord2(lineIn, 1, biquad2, 0);
AudioConnection          patchCord3(biquad1, 0, lineOut, 0);
AudioConnection          patchCord4(biquad2, 0, lineOut, 1);
AudioControlSGTL5000     audioShield;     //xy=215,217
// GUItool: end automatically generated code
```
# Code
Hilfe findest du unter:
* [Antwort auf fast alle Fragen](https://www.google.com/)
* https://github.com/TUK-EIT/tukpod/wiki/C
* [https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)

Den Code findest du unter: [https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example3.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example3.ino)