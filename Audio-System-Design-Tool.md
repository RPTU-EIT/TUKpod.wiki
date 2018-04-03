Das [Audio System Design Tool](https://www.pjrc.com/teensy/gui/index.html) ermöglicht es dir ein Audiosystem zeichnerisch zu entwerfen. Dazu ziehst du den entsprechenden "Baustein" aus der linken Übersicht in dein Arbeitsfenster. Durch das Anklicken des Bausteins kannst du ein Modul passend benennen (z.b. eingang, ausgang, sdkarte, etc.). Weiterhin kannst du, indem du die Verbindungsknoten anklickts die Module über "Kabeln" miteinander verbinden. Wenn ein Baustein ausgewählt ist (_leuchtet orange_), siehst du auf der rechten Seite eine Übersicht/Dokumentation, welche dir genauere Informationen über den Baustein und über die Implementierung in ein [C++ Programm](https://github.com/TUK-EIT/tukpod/wiki/C) gibt.
Um ein Objekt zu löschen, musst du dieses auswählen und dann ENTF drücken.

### Übersicht
![audio-system-design-tool-gui.jpg](https://github.com/TUK-EIT/tukpod/blob/master/wiki/audio-system-design-tool/audio-system-design-tool-gui.jpg)
1. Input Module
2. Output Module
3. Bereich zum Anordnen und verbinden der Module
4. Dokumentation / Information zu dem ausgewählten Modul
5. Import und Export (erzeugt den C++ Code)

### Beispiel
Die Funktionsweise wird in [Versuch 1](https://github.com/TUK-EIT/tukpod/wiki/Versuch-1) erklärt