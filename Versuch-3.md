**Was ist zu tun?**
* [Wikipedia Artikel](https://en.wikipedia.org/wiki/Audio_filter) über Audio Filter lesen
* Filter erstellen (Audio Routing)
* Code implementieren
* Kurzes Brainstorming über über Funktion und Einsatz von Filtern<br />

**Ziel:** 
* Mithilfe eines [Filters](https://en.wikipedia.org/wiki/Audio_filter) einen Tiefpass erstellen. Dieser soll ausschließlich die tiefen Frequenzen unter einer bestimmten Grenzfrequenz passieren lassen.
### Beschreibung

### Audio Routing
In diesem Versuch möchten wir den analogen LineIn Eingang nutzen. Dazu müssen wir die Kabel wie im Bild gezeigt anschließen. Details zum Anschluss finden sich unter: [https://github.com/TUK-EIT/tukpod/wiki/Audioshield#technische-zeichnungen](https://github.com/TUK-EIT/tukpod/wiki/Audioshield#technische-zeichnungen)
![audioshield-top.jpg](images/versuch%202/audioshield-top.jpg)<br />

[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br /><br />
![versuch3-audio-routing.jpg](images/versuch%203/versuch3-audio-routing.jpg)

`// GUItool: begin automatically generated code`<br />
`AudioInputI2S            lineIn;           //xy=204,157`<br />
`AudioFilterBiquad        biquad1;        //xy=363,136`<br />
`AudioFilterBiquad        biquad2;        //xy=363,174`<br />
`AudioOutputI2S           lineOut;           //xy=521,157`<br />
`AudioConnection          patchCord1(lineIn, 0, biquad1, 0);`<br />
`AudioConnection          patchCord2(lineIn, 1, biquad2, 0);`<br />
`AudioConnection          patchCord3(biquad1, 0, lineOut, 0);`<br />
`AudioConnection          patchCord4(biquad2, 0, lineOut, 1);`<br />
`AudioControlSGTL5000     audioShield;     //xy=215,217`<br />
`// GUItool: end automatically generated code`<br />

### Code
[https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example3.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example3.ino)