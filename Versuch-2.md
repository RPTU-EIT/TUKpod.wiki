In Versuch 2 soll der analoge Line-In Input an den Teensy angeschlossen werden und dann über das AudioShield augegeben werden Line-Out (Druchschleifen). Dabei werden keine Veränderungen am Signal vorgenommen.<br />
[https://www.pjrc.com/store/teensy3_audio.html](https://www.pjrc.com/store/teensy3_audio.html)<br />

![audioshield-top.jpg](https://github.com/TUK-EIT/tukpod/blob/master/wiki/versuch%202/audioshield-top.jpg)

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
[https://github.com/TUK-EIT/tukpod/blob/master/versuche/Versuch_2/Versuch_2.ino](https://github.com/TUK-EIT/tukpod/blob/master/versuche/Versuch_2/Versuch_2.ino)