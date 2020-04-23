# Grundlegende Einrichtung + Mopidy
Nachfolgend findet ihr eine kurze Schritt-für-Schritt Anleitung zum Nachbau bzw. Nach-programmieren:


## 1. Betriebssystem vorbereiten und installieren
 * [https://www.raspberrypi.org/downloads/raspbian/ ](https://www.raspberrypi.org/downloads/raspbian/ )             Betriebssystem herunterladen
 *  Aktuelles Raspbian (Buster with desktop and recommended software (verschieden Versionen, haben verschiedene Namen)
    * (es würde aber auch Lite ausreichen -> ohne GUI= Grafical User Interface)
  
 * Raspberry Pi Imager runterladen [downloadseite](https://www.raspberrypi.org/downloads/) (früher „Etcher“-> https://www.balena.io/etcher/ 
 *  SD-Karte in PC einlegen

  * Image-Datei „.img“ aus der obigen ZIP-Datei mit Raspberry PI Imager oder Etcher auf SD-Karte schreiben
  
   
 
 *  SD-Karte sicher trennen und in Raspberry PI einstecken 
 *  PI an Strom stecken
  

***


## 2. Verbindung zum Raspberry Pi herstellen/anmelden
 
 * man kann sich direkt am Pi anmelden oder über ssh remote 
 * Passwort: "raspberry" (Original, wenn bei neuem Startsystem)
 * Direktanmeldung: man kann den Raspberry Pi wie einen normalen PC benutzen. Dazu benötigt man Tastatur, Maus, Bildschirm mit HDMI
 
   * Remote von PC aus mit dem Protokoll/Befehl SSH im Terminal (Linux & Mac schon vorhanden;; Windows -> Programm "Putty" wird benötigt) und du brauchst eine Netzwerkverbindung und die IP-Adresse deines Pi's
   * Achtung: SSH muss zuerst im Raspbian-System freigeschaltet werden! (dies gilt für einige Funktionen wie z.B. auch VNC für Screensharing)
   * Mit Raspberry verbinden über ssh
   * Befehle:
   * ssh pi@raspberrypi (original-Name)
   * ssh pi@"IP-Adresse"
   * ssh pi@"Pi-Name"
     * Windows: Putty starten -> Typ "SSH" auswählen -> Hostnamen/Pi-Name/IP-Adresse eingeben
  
  * **Nach Anmeldung:**
  * wenn man Userinterface benutzt kommt ein automatisches Konfigurationsprogramm
  * ansonsten (ohne Grafisches Userinterface = Headless, nur mit Terminal) muss man es manuell machen:
  *  Nach Updates schauen und aktualisieren 
  * Befehl: <pre>„sudo apt update“ </pre>(schaut nach neuer Software)   
  * Befehl: <pre>„sudo apt upgrade“ </pre>(aktualisiert -> kann bis zu 15 min dauern!)
  * Grundlegende Einstellungen vornehmen über „sudo raspi-config“
 
***

  
## 3. Lautsprecher Test und Audioeinstellungen (alles anschließen: USB-Soundcarte, Lautsprecher/Kopfhörer und Mikrofon)
* Alle Befehle werden in das Terminal eingegeben
 *  Befehl: „speaker-test -c 2 (mit ctrl c beenden) (jetzt würde man nichts hören)
 * Befehl: „speaker-test -c 2 -D hw:1 jetzt hört man einen Ton
 * Lautstärke einstellen
  
 * Befehl: „alsamixer“ (über fn-f6 Soundkarte auswählen „USB Audio Device“ und einstellen)
  
 
 * Lautsprecher als Standard auswählen. Da wir später auch noch den Google Assistant benutzen wollen, nutzen wir direkt das Tool Pulseaudio:
 
   * pulseaudio installieren
   * Befehl: sudo apt install pulseaudio pulseaudio-utils
 

 * Konfiguration anpassen 

 * Dazu einen beliebigen Texteditor benutzen: z.B: nano oder emacs  (nano ist standardmäßig installiert, emacs ist komfortabler)
    *   (emacs installieren optional: "sudo apt install emacs" ) 

<pre>sudo nano /etc/asound.conf  
oder 
sudo emacs /etc/asound.conf </pre> 

 
 
* den vorhandenn Inhalt evtl. löschen und folgendes einfügen:
<pre>
 pcm.pulse { type pulse }
 ctl.pulse { type pulse }
 pcm.!default { type pulse }
 ctl.!default { type pulse }
</pre>

*  sudo emacs /etc/pulse/default.pa

* nach verschiedenen Befehlen suchen
* suchen nach <i>„alsa-sink“</i> und ändern load-module module-alsa-sink... und load-module module-alsa-source... wollen wir die raute vorne wegmachen (raute steht für kommentar, wir wollen es nicht mehr als Kommentar) und ergänzen dahinter "device=hw1,0"
 die beiden zeilen sehen dann so aus:
<pre>
load-module module-alsa-sink device=hw:1,0
load-module module-alsa-source device=hw:1,0
</pre>

* jetzt suchen wir nach tcp und suchen die Zeile mit load-module module-nativeprotocol-tcp auth-ip… machen die Raute weg und ändern die IP-adresse 127.0.0.1
(falls noch nicht)
* die zeile sieht dann so aus:
<pre>
load-module module-native-protocol-tcp auth-ip-acl=127.0.0.1
</pre>
speichern und schließen

* Pulseaudio starten (sollte danach automatisch starten, evtl. prüfen)
 <pre>pulseaudio --start</pre>(zweimal minus)


* Lautsprecher nochmal testen
  <pre>„speaker-test -c 2“ </pre>Wenn Ton, dann alles gut</li>


***

## 4. Mopidy installieren
* [https://docs.mopidy.com/en/latest/installation/debian/#debian-install Mopidy] runterladen

* den Anweisungen folgen (1.2.3. Befehl runterladen)</li>
* Config anpassen (punkt 4 im Link)
 
   * Als Service ausführen, welcher automatisch gestartet wird. Befehl:
 
  <pre>"sudo dpkg-reconfigure mopidy"</pre>
   
* eine Meldung erscheint. Man kann wählen, ob der Service automatisch gestartet werden soll

  <pre> 
  Grundlegende Befehle für Mopidy:
  sudo service mopidy start
  sudo service mopidy stop
  sudo service mopidy restart
  sudo service mopidy status
  sudo config
  sudo mopidyctl config

  </pre>

   
   * jetzt Ordner erstellen mit Namen
     * Befehl: <pre>„sudo emacs /etc/mopidy/mopidy.conf</pre>
  
   * in Datei Kopieren:
   <pre> [http]
   enabled = true
   hostname = 0.0.0.0
   port = 6680
   static_dir =
   zeroconf = Mopidy HTTP server on $hostname
   </pre>

   <pre> [audio]
   mixer = software
   mixer_volume =
   #output = alsasink
   output = pulsesink server=127.0.0.1
   buffer_time = 
   </pre>

 *  dann Speicher und verlassen
 * Service (Mopidy) Starten: Befehl: <pre>„sudo service mopidy start“</pre>
 * Weboberfläche kann geöffnet werden im Browser: http://Ip-adresse-Pi:Port (Port=6680)
 * oder wenn wir direkt auf dem Pi arbeiten: localhost:6680 (Port=6680)

* (Pip installieren -> wahrscheinlich nicht mehr nötig)
Befehl: <pre>„sudo apt install python-pip“</pre>

* Extensions installieren
* [Extensions](https://mopidy.com/ext/)

* Eine Musikquelle/Backend, z.B. TuneIn installieren (man kann beliebig weitere wählen)
 
* Befehl immer mit sudo: <pre>„sudo python3 -m pip install Mopidy-TuneIn“</pre>
* dann evtl. Plugin installieren
* Befehl: <pre>„sudo apt-get install gstreamer1.0-plugins-bad“</pre></li>
  

* Web Client auswählen:
* Empfehlung: Mopidy-MusicBox-Webclient
* installieren: (sudo davor hängen wegen Administrator
   
  <pre>„sudo python3 -m pip install Mopidy-MusicBox-Webclient“</pre>
    
* Mopidy neu Starten

<pre>„sudo service mopidy stop“</pre></li>
<pre>„sudo service mopidy start“</pre></li>
 
* Weboberfläche prüfen

* mopidy zu Videogruppe hinzufügen
   
* sudo usermod -a -G video mopidy
  
* Gehen wir auf MusicBox-Webclient -> Browse -> TuneIn-Music: hier können wir einen Kanal auswählen und sollten diesen hören können

* die Lautstärke kann auch über den Befehl: "alsamixer" noch eingestellt werden (falls die Lautstärke im Webclient zu leise sein sollte)

Api-Explorer

*   Es ist außerdem möglich Mopidy mit Befehlen zu steuern und programmieren
*   Dazu können wir API-Explorer und -Referenz benutzen: 

    * [API-Explorer](https://github.com/dz0ny/mopidy-api-explorer)  

    * [Api-Referenz](https://docs.mopidy.com/en/latest/api/)

* Der API-Explorer sollte mit diesen Befehlen installiert werden können (allerdings hat es zuletzt leider nicht funktioniert)

<pre> sudo pip install Mopidy-API-Explorer </pre>

<pre> sudo -u mopidy pip install Mopidy-API-Explorer </pre> 

* Wenn es funktioniert hat, dann sollten wir auf dem Startbildschirm der Weboberfläche nun 2 Extensions zur Auswahl sehen:
  *   api-explorer
  *   musicbox_webclient

* mittels dieser Befehle werden wir später Mopidy über Sprachbefehle von Google steuern

<br> 


* Raspberry herunterfahren bevor man den Strom ausschaltet bzw. Netzteil herauszieht
* Befehl: <pre>„sudo poweroff“</pre>
 
## Backup und Sicherheit

_Tipp: wenn du ein fertig konfiguriertes System hast -> solltest du zur Sicherheit ein Backup der SD-Karte machen! (so kannst du es bei einem Fehler/Defekt einfach schnell wieder herstellen)_

* die SD-Karte ist relativ anfällig für verschiedene Fehler, z.B. hat sie eine sehr begrenzte Lebensdauer und Stromprobleme während Systemlauf kann irreperable Fehler verursachen -> deshalb auch immer richtig Herunterfahren!
* grundlegend ist das gesamte lauffähige System mit allen Daten und Einstellungen auf der SD-Karte. Es ist also möglich die SD-Karte zu einem beliebigem Raspberry Pi zu wechseln (evlt. auf Hardwareunterschiede achten!)