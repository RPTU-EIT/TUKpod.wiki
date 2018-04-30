# Beschreibung
Versuch 5.2 baut auf Versuch 5.1 auf. Der Unterschied zwischen Versuch 5.1 und 5.2 ist die Anzeige. Während die Anzeige in Versuch 5.1 über LEDs erfolgte, soll die Ausschlagsanzeige in Versuch 5.2 digital, hier über die Serielle Schnittstelle erfolgen. 

# Audio Routing
![Versuch5-2-audio-routing.jpg](images/versuch%205/Versuch5-2-audio-routing.jpg)<br />
```c++
// GUItool: begin automatically generated code
AudioInputI2S            audioInput;     //xy=578,272
AudioAnalyzePeak         peak_R;         //xy=782,226
AudioAnalyzePeak         peak_L;         //xy=783,191
AudioOutputI2S           audioOutput;    //xy=796,271
AudioConnection          patchCord1(audioInput, 0, peak_L, 0);
AudioConnection          patchCord2(audioInput, 0, audioOutput, 0);
AudioConnection          patchCord3(audioInput, 1, peak_R, 0);
AudioConnection          patchCord4(audioInput, 1, audioOutput, 1);
AudioControlSGTL5000     audioShield;    //xy=580,310
// GUItool: end automatically generated code
```
# Code
[https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example5-2.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example5-2.ino)
![versuch5-2-serial-output.jpg](images/versuch%205/versuch5-2-serial-output.jpg)