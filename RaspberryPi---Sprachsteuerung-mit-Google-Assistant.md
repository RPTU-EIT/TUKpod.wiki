== Installation und Konfiguration des Google Assistant SDK ==
Nachfolgend findet ihr die nötigen Schritte um das Google Assistant SDK zu installieren. Dieses wird verwendet, damit euch der RaspberryPi buchstäblich aufs Wort gehorcht.

* hier ist die Webseite der Anleitung von Google:  https://developers.google.com/assistant/sdk/guides/service/python/embed/setup#connect_the_hardware_and_configure_network_access

    * Falls der Link nicht mehr so existiert oder nicht mehr funktioniert, kann man nach “Google Assistant sdk” suchen um die aktuelle Anleitung zu finden
    * Die Sprache kann auf Deutsch gestellt werden
    * links sieht man das Anleitungs-Verzeichnis
    * es gibt 3 Abschnitte: Learn, Google Assistant Service und (Google Assistant Library -> ist jetzt nicht mehr aktiv!
      * früher wurde je nach Hardware entweder Service oder Library empfohlen! -> jetzt gibt es nur noch das Service-Paket

* Wir starten also hier: **"Google Assistant Service/ Embed the Google Assistant** um Google erst einmal zu installieren

 **_Tipp: Am besten immer neue separate Tabs im Browser öffnen und dies möglichst geöffnet lassen_**

# Embed the Google Assistant(Google Assistant installieren)


 *  die Punkte 1 und 2 ("Set Up Hardware and Network" und "Configure and Test Audio")sind schon erledigt 

***


## Configure a Developer Project and Account Settings [Link](https://developers.google.com/assistant/sdk/guides/service/python/embed/config-dev-project-and-account)
  * Jetzt auf den Button <i>„Go to the Actions Console" </i> 
  
    * einloggen (mit bestehendem Google-Account oder evlt. einen separaten Account erstellen zwecks Datenschutz)
    * Neues Projekt anlegen
    * Name z.B. <i>„TUKpod“</i> 
    * Sprache: 
    * Land: Germany
    * dann auf _„Create Project“_
    bisschen warten ... nach ganz unten gehen und "Device registration" klicken (Tab offen lassen)
 
  
   * Schritt 5 in der Anleitung, auf den Button <i>„Enable The API“ </i> klicken

     * Projekt evtl. auswählen (ganz oben) auf aktivieren und das erstellte Projekt (TUKpod) anklicken und öffnen


  * Schritt 6:  OAuth consent screen / OAuth Zustimmungsbildschirm konfigurieren
    * Auswahl Intern/Extern -> wahrscheinlich geht für uns nur extern (für jeden Nutzer verfügbar)
    * Daten eingeben -> speichern


  * <i>„Set Activity Controls“</i> (am besten in neuem Tab öffnen) -> [Link]( https://myaccount.google.com/activitycontrols?pli=1) Klicken 

    * folgendes aktivieren:
      * „Web- und App-Aktivitäten“</i> und Häkchen bei <i>„Chrome-Browserverlauf…“</i> 
      * <i>„Geräteinformation“</i>
      * <i>„Sprache & Audioaktivitäten“</i>
      * evtl. muss mann (ganz unten) noch mal in einem weiteren link nachschauen


***

## Register the Device Model [Link](https://developers.google.com/assistant/sdk/guides/service/python/embed/register-device)

  
  * Bei "Use the registration UI auf <i>„Actions Console“</i> gehen
  * oder zu vorher noch geöffneten Seite gehen
  * oder hier: [Device Registration](https://console.actions.google.com/project/tukpod2020/deviceregistration/)
  * Daten eingeben:
    * Name z.B. <i>„TUKPod Workshop“</i>
    * Company z.B. <i>„TUK“</i> 
    * Device Typ <i>„Speaker“</i>
    * Download credential.json anklicken und dann in home/pi kopieren/verschieben
    * evtl. bei den "3 Punkten" -> "Download OAuth 2.0 credentials" wählen 
  
  * dann auf <i>„NEXT“</i>
  * und dann auf <i>„SKIP“</i>
 


***

 ## Install the SDK and Sample Code [Link](https://developers.google.com/assistant/sdk/guides/service/python/embed/install-sample)

*  unter <i>„(Recommended) For
Python 3:“</i> die Befehle alle ausführen</li>

   * wir benutzen hier eine Virtuelle Umgebung (Virtual Environment) in Python. Das ist erkennbar an **"(env)"** vor jeder Befehlszeile. 
   * mit **"deactivate"** können wir die Virtuelle Umgebung beenden


  
* unter "Get the package" alle Befehle ausführen (diese können etwas Zeit dauern) 

* dann die Befehle unter <i>„Generate credentials“</i> ausführen
    * beim 2. Befehl erstzen wir die rot gekennzeichneten Parts:
    <pre>/path/to</pre> durch <pre>/home/pi</pre>
    * und unsere persönliche client-ID einfügen -> mit TAB-Taste die Autovervollständigung nutzen
    * jetzt sollte ein Link im Terminal angegeben werden -> diesen im Browser eingeben -> Google Login-Aufforderung (der Account mit dem Das Projekt erstellt wurde!)
   * Dann kommt eine Zugriffsabfrage -> bestätigen
     * _Es kann sein, dass hier Fehler angezeit werden -> die vorherigen Schritte prüfen_
     * _oder Funktionaliäten im Browser blockiert werden -> prüfen_
   * wenn es funktioniert hat, wird ein Code angezeigt -> diesen im Terminal einfügen


***
## Run The Sample Code [Link](https://developers.google.com/assistant/sdk/guides/service/python/embed/run-sample)

* jetzt können wir den Beispielcode ausführen und eine Anfrage an den Google Sprachassistenten stellen

* beim folgenden Befehl müssen wir dir roten Parts mit unseren spezifischen Werten ersetzen

   * <pre> my-devproject  -> Project-ID </pre> 
      * -> [ActionsConsole](https://console.actions.google.com/) -> Projekt auswählen -> ganz oben rechts 3 Punkte ->     Project Settings
     * Oder: **"Modify Languages in Settings"** (oben rechts) -> jezt sehen wir (oben links) Settings: General 

   * <pre>my-model -> Model-ID</pre>
      * -> [Device Registration](https://console.actions.google.com/project/tukpod2020/deviceregistration/) -> Projekt wählen

   * Diese Einstellungen ändern sich immer mal wieder etwas, sodass man die benötigten Werte evtl. etwas suchen muss!


 * Sprachfunktion testen
  <pre>googlesamples-assistant-pushtotalk --project-id tukpod2020 --device-model-id tukpod2020-tukpod-workshop-fasbqc</pre>

* Drücke die Enter-Taste um eine Anfrage zu stellen, z.B.:

<pre>
    Who am I?
    What time is it?
    What is the weather in Kaiserslautern?
</pre>

* oder auch in Deutsch, wenn dies eingestellt ist
* Um die Sprache zu ändern benutze die "Google Assistant App" (Android oder IOS)







***

# Extend the Google Assistant (Phyton) [Link](https://developers.google.com/assistant/sdk/guides/service/python/extend/install-hardware)


* weitere Sprachbefehle hinzufügen, am Beispiel eine LED anzusteuern
* bei "Install Hardware" wird erklärt wie man eine LED anschließt
* dann geht es weiter bei [Register Traits](https://developers.google.com/assistant/sdk/guides/service/python/extend/register-device-traits)
* für LED kann der Trait "OnOff" verwendet werden
* Die Schritte unter <i>„Register Traits“</i> abhandeln (Für die LED)
   * für _"Add a Trait"_ benutze diesen [Link](https://console.actions.google.com/project/tukpod2020/deviceregistration/)

 * Die Punkte unter <i>„Handle Commands on the Device“</i> abhandeln (Für die LED)
 * Add More Traits and Handlers abhandeln (als Beispiele)


 ## Register Custom Device Actions [Link](https://developers.google.com/assistant/sdk/guides/service/python/extend/custom-actions)

* hier können wir komplett eigene/spezifische Befehle definieren
* Das Beispiel in der Anleitung ist für eine Blinkende LED
* wir fügen dann in die Beispieldatei komplett unser eigenen Code ein, den ihr hier findet unter: "Code" -> "Beispiel_Play_Music.txt"


* die 2 Befehle bei "Create an Action Package" ausführen:

<pre> cd assistant-sdk-python/google-assistant-sdk/googlesamples/assistant/grpc/  </pre>

<pre> cp ~/assistant-sdk-python/google-assistant-sdk/actions.json .  </pre>

* jetzt ersetzen wir den Inhalt von "actions.json" mit dem Inhalt von unserem Code in "Beispiel_Play_Music.txt"

<pre> nano actions.jason </pre>
oder 
<pre> emacs actions.jason </pre>  (geht hier vielleicht einfacher)

<br>

*  gactions runterladen:
* hier: 
[https://developers.google.com/actions/tools/gactions-cli](https://developers.google.com/actions/tools/gactions-cli)
 
  * unter „Linux“ dann „arm“ rechter Mausklick und link kopieren
* Terminal: „wget link einfügen“ <br>
* Beispiel: wget https://dl.google.com/gactions/updates/bin/linux/arm/gactions

* Anschließen im Terminal eingeben: <pre>chmod +x gactions</pre> 
* <pre>./gactions update --action_package actions.json --project project_id</pre>
* project_id ersetzen [hier](https://console.actions.google.com/)
* Dann auf die Url die im Terminal gegeben wird
* man muss sich in sein Google-Konto einloggen und erhält einen Code, welchen man wieder im Terminal eingeben muss

**Modify the sample**
* Auf der Weboberfläche im api-Explorer oder Webseite von Mopidy finden wir die Befehle die wir hier benötigen (Beispiel: play and stop):
  * Playback
  * Basics/Mopidy.Core/Playback [Link](https://docs.mopidy.com/en/latest/api/core/#playback-controller)

* Diese Befehle können dann in die Datei pushtotalk.py eingefügt/integriert werden
* unseren Beispielcode findet ihr hier in diesem GitHub Repository: Code/"pushtotalk.txt" (zum Ergänzen in puschtotalk.py) oder hier: (Achtung Leerzeichen sind wichtig!)

<pre>

@device_handler.command('com.acme.commands.play_music')
def playMusic(playback):
    logging.info('play music handler')
    url = "http://localhost:6680/mopidy/rpc"
    data = '''{
         "method": "core.playback.play",
         "jsonrpc": "2.0",
         "params": {},
         "id": 1
     }'''
    response = requests.post(url, data=data)

@device_handler.command('com.acme.commands.stop_music')
def playMusic(playback):
    logging.info('stop music handler')
    url = "http://localhost:6680/mopidy/rpc"
    data = '''{
         "method": "core.playback.stop",
         "jsonrpc": "2.0",
         "params": {},
         "id": 1
    }'''
    response = requests.post(url, data=data)


</pre>

* Dieser kann (und wir möchten euch dazu ermutigen) noch beliebig um neue, bessere Funktionen erweitert werden!

**Run the Sample**

<pre> python pushtotalk.py </pre>

folgende Sprach-Befehle:
* play music, start music
* stop music, stop playback


**Autostart**

* Wenn unser Skript nun funktioniert, wollen wir es in Zukunft noch automatisch starten, sobald unser RaspberryPi hochgefahren ist.
* Hierfür legen wir uns einen neuen Service an, der das Skript automatisch starten kann:
  <pre>sudo nano /usr/lib/systemd/system/google-assistant.service</pre>
  Hier fügen wir den folgenden Inhalt ein. Dieser muss natürlich noch an euer eigenes Setup angepasst werden:

  <pre>
[Unit]
Description=Google Assistant Service
After=multi-user.target

[Service]
Type=idle

ExecStart=/home/pi/env/bin/python /home/pi/ pfad zum python script /pushtotalk.py

(-> Default-Pfad: assistant-sdk-python/google-assistant-sdk/googlesamples/assistant/grpc)


[Install]
WantedBy=multi-user.target
 

 </pre>


<li>Dieser Dienst muss nun noch geladen und in den autostart gelegt werden:
<pre>
sudo systemctl daemon-reload #läd den Dienst
sudo systemctl enable google-assistant.service #aktiviert den Autostart
</pre>


<li> Zusätzlich können wir nun den Google Assistant Hintergrunddienst auch komfortabel starten und stoppen:
<pre>
sudo service google-assistant start # startet...
sudo service google-assistant stop # stoppt den Dienst
</pre>
</li>

</ol>


# Backup und Sicherheit

_Tipp: wenn du ein fertig konfiguriertes System hast -> solltest du zur Sicherheit ein Backup der SD-Karte machen! (so kannst du es bei einem Fehler/Defekt einfach schnell wieder herstellen)_

* die SD-Karte ist relativ anfällig für verschiedene Fehler, z.B. hat sie eine sehr begrenzte Lebensdauer und Stromprobleme während Systemlauf kann irreperable Fehler verursachen -> deshalb auch immer richtig Herunterfahren!
* grundlegend ist das gesamte lauffähige System mit allen Daten und Einstellungen auf der SD-Karte. Es ist also möglich die SD-Karte zu einem beliebigem Raspberry Pi zu wechseln (evlt. auf Hardwareunterschiede achten!)



