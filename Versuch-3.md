| | |
|-|-|
|**Was ist zu tun?**|1. [Wikipedia Artikel](https://en.wikipedia.org/wiki/Audio_filter) über Audio Filter lesen|
| |2. Recherche zur allgemeinen Funktionsweise von Frequenzweichen|
| |3. Filter erstellen (Audio Routing)|
| |4. Code implementieren|
| |5. Kurzes Brainstorming über über Funktion und Einsatz von Filtern|
| | |
|**Ziel:**|Mithilfe eines [Filters](https://en.wikipedia.org/wiki/Audio_filter) einen Tiefpass erstellen. Dieser soll ausschließlich die tiefen Frequenzen unter einer bestimmten Grenzfrequenz passieren lassen.|
# Beschreibung
In Versuch 3 möchten wir in Aussicht auf Versuch 4 einen digitalen Filter mit dem Teensy realisieren. Durch Variation der **Grenzfrequenz** und der **Güte** solltest du in der Lage sein Unterschiede in der Ausgabe zu hören.<br />

Ab Versuch 3 sollst du eigenständig arbeiten. Die Versuche sind nicht mehr so ausführlich dokumentiert wie in Versuch 1 & 2. Erarbeite anhand der gegeben Materialen und Quellen im Wiki die letzten Versuche (3 & 4) selbstständig.<br/> <br/>
**Warum wollen wir, dass Du selbstständig arbeitest?**<br/>
Zuerst einmal solltest Du wissen, dass wir Deine Fragen gerne beantworten. Es geht jedoch im Rahmen des Orientierungsstudiums auch darum, schon ein Gespür für wichtige Kompetenzen zu entwickeln, die für ein späteres Studium wichtig sind. Eine solche Kompetenz ist es, sich selbst Dinge anzueignen. Das Wort "Studium" kommt vom lateinischen Begriff "studere". Es bedeutet: "sich um etwas bemühen". Du sollst Dich also selbst darum bemühen Dinge zu verstehen. Hierzu sind eigenständige Informationsbeschaffung und der Austausch mit Mitstudenten unabdingbar. Eine wichtige Kompetenz, durch die sich vor allem Elektroingenieure auszeichnen, ist die Fähigkeit sich in kürzester Zeit in komplexe Zusammenhänge einzuarbeiten und diese lösen zu können. Nutze also diese Möglichkeit und tausche Dich mit Deinem Kommilitonen aus. <br/>Aber nun zu Versuch 3:
## 1. und 2. Recherche
Zu Beginn sollst Du den Wikipedia Artikel über [Audio Filter](https://en.wikipedia.org/wiki/Audio_filter) lesen. Du solltest die grundlegende Funktionsweise eines **digitalen Filters** verstehen und Dir ebenfalls den **Hochpass**, **Tiefpass** und den **Bandpass** genauer anschauen.<br/> <br/>
Ist dies erledigt, so sollst Du eine weitere Recherche zur **allgemeinen Funktionsweise von Frequenzweichen** betreiben. Hast Du Verständnisprobleme oder Dir ist das nicht genug, so kannst Du Dir gerne weitere Informationen beschaffen oder vielleicht sogar einmal in der Fachbereichsbibliothek der Elektrotechnik recherchieren. Hier zwei Bücher in denen Du nachschlagen kannst:<br/>
--------------Bücher zum Thema Frequenzweichen------------------<br/>
Wir empfehlen Dir auf alle Fälle diese Gelegenheit zu nutzen, denn die Bibliothek wird sich in Deinem späteren Studium als durchaus nützlich erweisen.<br/>
## 3. Audio Routing
In diesem Versuch möchten wir den analogen "LineIn" Eingang nutzen. Dazu müssen wir die Kabel an den im Bild rot markierten Stellen anschließen. Details zum Anschluss finden sich unter: [https://github.com/TUK-EIT/tukpod/wiki/Audioshield#technische-zeichnungen](https://github.com/TUK-EIT/tukpod/wiki/Audioshield#technische-zeichnungen)
![audioshield-top.jpg](images/versuch%202/audioshield-top.jpg)
<img src="images/versuch%202/audioshield-top.jpg" width="200">
<img src="https://user-images.githubusercontent.com/37539139/57986905-f23a0c00-7a7a-11e9-89d4-498ffbceac1a.jpg" width="200"><br />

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
## 4. Code
Weitere Hilfe findest du unter:
* [Antwort auf fast alle Fragen](https://www.google.com/)
* https://github.com/TUK-EIT/tukpod/wiki/C
* [https://www.pjrc.com/teensy/gui/index.html](https://www.pjrc.com/teensy/gui/index.html)

Den Code findest du unter: [https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example3.ino](https://github.com/TUK-EIT/tukpod/blob/master/src/examples/example3.ino)<br/>
<br />
<br />
[Hier gehts weiter](https://github.com/TUK-EIT/tukpod/wiki/Versuch-4)