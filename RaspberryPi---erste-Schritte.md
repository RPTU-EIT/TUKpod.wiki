# Grundlegende Einrichtung + Mopidy
Nachfolgend findet ihr eine kurze Schritt-für-Schritt Anleitung zum Nachbau bzw. Nach-programmieren:


1. Betriebssystem vorbereiten und installieren
 * [https://www.raspberrypi.org/downloads/raspbian/ ](https://www.raspberrypi.org/downloads/raspbian/ )             Betriebssystem herunterladen
 *  Aktuelles Raspbian (Buster with desktop and recommended software (verschieden Versionen, haben verschiedene Namen)
* * (es würde aber auch Lite ausreichen -> ohne GUI= Grafical User Interface)
  
 * Raspberry Pi Imager runterladen [downloadseite](https://www.raspberrypi.org/downloads/) (früher „Etcher“-> https://www.balena.io/etcher/ 
 *  SD-Karte in PC einlegen

  * Image-Datei „.img“ aus der obigen ZIP-Datei mit Raspberry PI Imager oder Etcher auf SD-Karte schreiben
  
   
 
 *  SD-Karte sicher trennen und in Raspberry PI einstecken 
 *  PI an Strom stecken
  


2. Verbindung zum Raspberry Pi herstellen/anmelden
 
 * man kann sich direkt am Pi anmelden oder über ssh remote 
 * Passwort: "raspberry" (Original, wenn bei neuem Startsystem)
 * Direktanmeldung: man kann den Raspberry Pi wie einen normalen PC benutzen. Dazu benötigt man Tastatur, Maus, Bildschirm mit HDMI
 
   * Remote von PC aus mit dem Protokoll/Befehl SSH im Terminal (Linux & Mac schon vorhanden;; Windows -> Programm "Putty" wird benötigt) und du brauchst eine Netzwerkverbindung und die IP-Adresse deines Pi's
* **Achtung: SSH muss zuerst im Raspbian-System freigeschaltet werden! (dies gilt für einige Funktionen)**
   * Mit Raspberry verbinden über ssh
   * Befehle:
   * ssh pi@raspberrypi (original-Name)</li>
    * ssh pi@"IP-Adresse"</li>
    * ssh pi@"Pi-Name"</li>
   * * Windows: Putty starten -> Typ "SSH" auswählen -> Hostnamen/Pi-Name/IP-Adresse eingeben</li>
  
   * wenn man Userinterface benutzt kommt ein automatisches Konfigurationsprogramm
  
    * ansonsten muss man es manuell machen:
  
    *  Nach Updates schauen und aktualisieren 
    * Befehl: <pre>„sudo apt update“ </pre>(schaut nach neuer Software)   
    * Befehl: <pre>„sudo apt upgrade“ </pre>(aktualisiert -> kann bis zu 15 min dauern!)
    * Grundlegende Einstellungen vornehmen über „ sudo raspi-config“
 
  
 3. Lautsprecher Test (alles anschließen: USB-Soundcarte, Lautsprecher/Kopfhörer und Mikrofon)
* Alle Befehle werden in das Terminal eingegeben
 <li> Befehl: „speaker-test -c 2 (mit ctrl c beenden) (jetzt würde man nichts hören)</li>
 <li> Befehl: „speaker-test -c 2 -D hw:1 jetzt hört man einen Ton</li>
 <li> Lautstärke einstellen
  <ul>
  <li> Befehl: „alsamixer“ (über fn-f6 Soundkarte auswählen „USB Audio Device“ und einstellen)</li>
  </ul> 
 </li>
 <li> Lautsprecher als Standard auswählen. Da wir später auch noch den Google Assistant benutzen wollen, nutzen wir direkt das Tool Pulseaudio:
 <ol>
 <li>pulseaudio installieren</li>
 <li>Befehl: sudo apt install pulseaudio pulseaudio-utils</li>
 </ol>
 </li>
 <li> Konfiguration anpassen 

<pre>sudo nano /etc/asound.conf  
oder 
sudo emacs /etc/asound.conf </pre> 

  <li> Dazu einen beliebigen Texteditor benutzen: z.B: nano oder emacs  (nano ist standardmäßig installiert, emacs ist komfortabler)
     <ul> (emacs installieren optional: "sudo apt install emacs" ) </ul> 
 
 <li>den Inhalt löschen und folgendes einfügen:
<pre>
 pcm.pulse { type pulse }
 ctl.pulse { type pulse }
 pcm.!default { type pulse }
 ctl.!default { type pulse }
</pre>
</li>

 <li>  sudo emacs /etc/pulse/default.pa  </li>

<li>nach verschiedenen Befehlen suchen</li>
 <li>suchen nach <i>„alsa-sink“</i> und ändern load-module module-alsa-sink... und load-module module-alsa-source... wollen wir die raute vorne wegmachen (raute steht für kommentar, wir wollen es nicht mehr als Kommentar) und ergänzen dahinter "device=hw1,0"</li>
 <li>die beiden zeilen sehen dann so aus:
<pre>
load-module module-alsa-sink device=hw:1,0
load-module module-alsa-source device=hw:1,0
</pre>
</li>
 <li>jetzt suchen wir nach tcp und suchen die Zeile mit load-module module-nativeprotocol-tcp auth-ip… machen die Raute weg und ändern die IP-adresse 127.0.0.1
(falls noch nicht)</li>
<li> die zeile sieht dann so aus:
<pre>
load-module module-native-protocol-tcp auth-ip-acl=127.0.0.1
</pre>
</li>
 <li>speichern und schließen</li>

 <li> Pulseaudio starten (bei jedem Neustart notwendig. Später basteln wir uns einen Autostart hierfür)
 <pre>pulseaudio --start</pre>(zweimal minus)
 </li> 

<li> Lautsprecher nochmal testen
 <ol>
 <li> <pre>„speaker-test -c 2“ </pre>Wenn Ton, dann alles gut</li>
 </ol>
</li>
<li> [https://docs.mopidy.com/en/latest/installation/debian/#debian-install Mopidy] runterladen
 <ol>
  <li> den Anweisungen folgen (1.2.3. Befehl runterladen)</li>
  <li> Config anpassen (punkt 4 im Link)
   <ul>
   <li> Als Service ausführen, welcher automatisch gestartet wird. Befehl:
    <ul>
    <li> <pre>"sudo dpkg-reconfigure mopidy"</pre></li>
    </ul>
   </li>
   <li> jetzt Ordner erstellen mit Namen
    <ul>
     <li> Befehl: <pre>„sudo emacs /etc/mopidy/mopidy.conf</pre></li>
    </ul>
   </li>
   <li> in Datei Kopieren:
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


   </li>
   </ul>
  </li>
  <li> dann Speicher und verlassen</li>
  <li> Service (Mopidy) Starten: Befehl: <pre>„sudo service mopidy start“</pre></li>
  <li> Weboberfläche kann geöffnet werden im Browser: http://Ip-adresse-Pi:Port (Port=6680)</li>
  <li> oder wenn wir direkt auf dem Pi arbeiten: localhost:6680 (Port=6680)</li>

 </ol>
</li>
<li> Pip installieren
 <ol>
 <li> Befehl: <pre>„sudo apt install python-pip“</pre></li>
 </ol>
</li>
<li> Eine Musikquelle, z.B. TuneIn installieren (man kann beliebig weitere wählen)
 <ol>
 <li> https://docs.mopidy.com/en/latest/ext/backends/</li>
 <li> Befehl immer mit sudo: <pre>„sudo pip install Mopidy-TuneIn“</pre></li>
 <li> dann Plugin installieren
  <ul>
  <li> Befehl: <pre>„sudo apt-get install gstreamer1.0-plugins-bad“</pre></li>
  <li> [https://docs.mopidy.com/en/latest/ext/web/ Frontend] auswählen</li>
  </ul>
</li>
  <li> Empfehlung: Mopidy-MusicBox-Webclient
   <ul>
   <li> installieren: (sudo davor hängen wegen Administrator
    <ul>
   <li> <pre>„sudo pip install Mopidy-MusicBox-Webclient“</pre></li>
    </ul>
   </li>
   </ul>
  </li>
 </ol>
</li>
<li> Mopidy neu Starten
 <ol>
 <li> <pre>„sudo service mopidy stop“</pre></li>
 <li> <pre>„sudo service mopidy start“</pre></li>
 </ol>
</li>
<li> Weboberfläche prüfen
 <ol>
   <li> mopidy zu Videogruppe hinzufügen
   </li>
  <ul>
   <li> sudo usermod -a -G video mopidy
   </li>
  </ul>
   <li> Gehen wir auf MusicBox-Webclient -> Browse -> TuneIn-Music, können wir was hören
   </li>
 </ol>
</li>
<li> Um von Terminal zu bedienen:
 <ol>
 <li> https://docs.mopidy.com/en/latest/ext/web/ </li>
 <li> Mopidy-API-Explorer runterladen
  <ul>
  <li> <pre>„sudo pip install Mopidy-API-Explorer“</pre>
  </li>
  </ul> 
 </li>
 <li> Mopidy neu Starten (stop und start) </li>
 </ol>
</li>
<li> Weboberfläche prüfen (zusätzlich api-explorer)
 <ol>
 <li> Jetzt auf Playback und ausprobieren (cURL Codes kopieren)
 </li>
 </ol>
</li>
<li> Raspberry herunterfahren bevor man das Stromkabel/Netzteil herauszieht
 <ol>
 <li> Befehl: <pre>„sudo poweroff“</pre></li>
 </ol>
</li>
</ol>