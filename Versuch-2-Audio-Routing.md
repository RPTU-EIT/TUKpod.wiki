# Versuch 2 - Audio Routing<br />
In Versuch 2 nehmen wir den USB Eingang. D.h. unser Teensy wird uns als USB-Ausgabegerät in unserem Betriebssystem angezeigt. Weitere Infos oder sind in der [PJRC Dokumentation](https://www.pjrc.com/teensy/gui/index.html?info=AudioInputUSB) dokumentiert.<br />
Es ist **wichtig** das "_Digital Audio Interface (Teensy Audio)_" als Wiedergabegerät auszuwählen.<br /><br />
[https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)<br />
![versuch2-audio-passThroughStereo.jpg](images/versuch%202/versuch2-audio-passThroughStereo.jpg)<br />
```c++
// GUItool: begin automatically generated code
AudioInputUSB            usbIn;           //xy=488,247`
AudioOutputI2S           audioOut;       //xy=648,247
AudioConnection          patchCord1(usbIn, 0, audioOut, 0);
AudioConnection          patchCord2(usbIn, 1, audioOut, 1);
AudioControlSGTL5000     audioShield;    //xy=501,286
// GUItool: end automatically generated code
```