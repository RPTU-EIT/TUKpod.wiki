**TODO: Formatierung!**

Tag 2: Sprachsteuerung mit Google Assistant
1. Google Assistant installieren
1.1. hier: https://developers.google.com/assistant/sdk/guides/service/python/
1.2. dann links auf „Embed the Google Assistant“
1.3. dort sind die Punkte 1 und 2 schon erledigt also weiter mit 3 „Configure a
Developer Project and Account Settings“
1.4. Jetzt auf den Button „Go to the Actions Console“
1.4.1. einloggen
1.4.2. auf „add import project“
1.4.3. Name z.B. „CPSTest“ Land: Germany
1.4.4. dann auf „Create Project“
1.4.5. bisschen warten
1.5.jetzt haben wir die Punkte 1-4 auf dem Link unter "Configure a Developer Project
and Account Settings“ behandelt
1.6. weiter mit Schritt 5, auf den Button „Enable The API“
1.7. auf aktivieren und das erstellte Projekt (CPSTest) anklicken und öffnen
1.8. jetzt wieder auf dem Link unter "Configure a Developer Project and Account
Settings“ auf „Activity Controls page“ (am besten in neuem Tab öffnen)
1.9. „Web- und App-Aktivitäten“ aktivieren und einen Pfeil neben „Chrome-
Browserverlauf…“ setzen und „Geräteinformation“ und „Sprache &
Audioaktivitäten“ auch aktivieren
1.10. dann wieder auf dem Link „configure ..“ ganz unten auf „Next Step“
1.11. jetzt sind wir bei „Register the Device Model“ unter Punkt 1 auf „Actions
Console“
1.12. dann unser Project wählen (CPSTest)
1.13. ganz unten links auf „Device registration“
1.14. Name z.B. „CPS Workshop“
1.15. Company z.B. „TUK“
1.16. Device Typ „Speaker“
1.17. Download credential.json anklicken und Befehl unten kopieren
1.18. jetzt neues Terminal öffnen, dort link kopieren und <surname> durch pi und
<device ip> durch ip-adresse und <path/totalassistant> durch /home/pi ersetzen
(achtung auch die spitzen klammern löschen)
1.18.1.Für Windows: credentials.json mit winscp auf den raspberry kopieren
1.19. dann auf „NEXT“
1.20. und dann auf „SKIP“
1.21. dann auf dem Link unter „Register the Device Model“ auf „Next Step“ ganz
unten
1.22. jetzt unter „Install the SDK and Sample Code“ unter „(Recommended) For
Python 3:“ die Befehle alle ausführen
1.23. unter „Get the package“ den link mit portaudio und google-assistant installieren
Befehl: „sudo apt install portaudio19-dev libffi-dev libssl-dev“ und „pip Install
google-assistant-sdk[samples]“ (sollte ohne sudo funktionieren. Kann ggf. Etwas länger
dauern) oder einfach dort kopieren
Kurzanleitung TUKpod
1.24. dann genauso den Befehl unter „Generate credentials“ installieren
1.25. bei dem 2. Link erstzen wir /path/to durch /home/pi
1.26. den link, der im Terminal angezeigt wird besuchen
1.27. den code dort kopieren und im Terminal eingeben
1.28. Jetzt unter „Install the SDK and Sample Code“ ganz unten auf „Next Step“
1.29.Jetzt sind wir bei „Run the Sample Code“, dort den Link kopieren und my-devproject
durch Project-ID ersetzen und my-model durch Model-ID Erstzen. (unter
„Actions Console“ bekommen wir die Model-ID und wenn wir ganz oben links auf
den „Zahnrad“ und auf "project Settings“ gehen bekommen wir Project-ID
Mopidy und Google Assistant können nicht gleichzeitig laufen, da aber in Tag 1 durch das
herunterfahren Mopidy getrennt wurde, ist Mopidy „Heute“ nicht aktiv und wir können mit
Google Assistant weiter machen
Mein Befehl sieht dann so aus:
googlesamples-assistant-pushtotalk --project-id cpstest-ab5ee --device-model-id
cpstest-ab5ee-cps-workshop-zwhnho
Bekommen im Terminal folgende Meldung und drücken „Enter“
dort auf den Link gehen:
dann auf Aktivieren klicken
2. Sprachfunktion testen
2.1.googlesamples-assistant-pushtotalk --project-id cpstest-ab5ee --device-model-id
cpstest-ab5ee-cps-workshop-zwhnho
2.2. mit —lang de-DE am ende des codes, können wir auf Deutsch reden
2.3.werden aufgefordert Enter zu drücken, das tun wir
2.4.und sagen in Mikrofon „Who am I“ (oder auf Deutsch wenn Deutsch eingestellt ist
und bekommen eine Antwort
Kurzanleitung TUKpod
3. pulseaudio installieren
3.1. Befehl: „sudo apt install pulseaudio pulseaudio-utils“
3.2.Mopidy stoppen
3.3.„sudo service mopidy stop“
4. Um Mopidy und Google Assistant gleichzeitig zu benutzen müssen wir pulse Audio
installieren
4.1.„sudo emacs /etc/asound.conf“
4.2.den Inhalt löschen und folgendes einfügen:
pcm.pulse { type pulse }
ctl.pulse { type pulse }
pcm.!default { type pulse }
ctl.!default { type pulse }
5. sudo emacs /etc/pulse/default.pa
5.1.nach verschiedenen Befehlen suchen
5.2. suchen nach „alsa-sink“ und ändern bei load-module module-alsa-sink
device=hw: wollen wir die raute vorne wegmachen (raute steht für kommentar, wir
wollen es nicht mehr als Kommentar) und hinten rechts device=hw1,0 schreiben
5.3. jetzt suchen wir nach tcp und suchen die Zeile mit load-module module-nativeprotocol-
tcp auth-ip… machen die Raute weg und ändern die IP-adresse 127.0.0.1
(falls noch nicht)
5.4.speichern und schließen
6. Pulseaudion starten
6.1.pulseaudio —start (zweimal minus)
7. emacs /etc/mopidy/mopidy.conf
[audio]
mixer = software
mixer_volume =
#output = alsasink
output = pulsesink server=127.0.0.1
buffer_time =
Datei speichern und schließen
8. Mopidy starten
8.1.sudo service mopidy start
9. Für anderen Befehle:
9.1.jetzt hier: https://developers.google.com/assistant/sdk/guides/service/python/
extend/register-device-traits
9.1.1. Die Punkte unter „Register Traits for the Device“ abhandeln (Für die LED)
9.1.2. Die Punkte unter „Handle Commands on the Device“ abhandeln (Für die
LED)
9.1.3. Add More Traits and Handlers abhandeln (Für LED)
Kurzanleitung TUKpod
9.1.4. Register Custom Device Actions abhandeln
JetztFolgende Befehl in eine Datei einfügen, der Befehl der unter dem Link
eingegeben ist, ist für LED, der unten stehende Link ist für Stop and Play
Music:
{
"manifest": {
"displayName": "play music",
"invocationName": "play music",
"category": "PRODUCTIVITY"
},
"actions": [
{
"name": "com.acme.actions.play_music",
"availability": {
"deviceClasses": [
{
"assistantSdkDevice": {}
}
]
},
"intent": {
"name": "com.acme.intents.play_music",
"parameters": [
],
"trigger": {
"queryPatterns": [
"play music",
"start music"
]
}
},
"fulfillment": {
"staticFulfillment": {
"templatedResponse": {
"items": [
{
"simpleResponse": {
"textToSpeech": "alright.
playback started"
}
},
{
"deviceExecution": {
Kurzanleitung TUKpod
"command":
"com.acme.commands.play_music",
"params": {
"playback": "True"
}
}
}
]
}
}
}
},
{
"name": "com.acme.actions.stop_music",
"availability": {
"deviceClasses": [
{
"assistantSdkDevice": {}
}
]
},
"intent": {
"name": "com.acme.intents.stop_music",
"parameters": [
],
"trigger": {
"queryPatterns": [
"stop music",
"stop playback"
]
}
},
"fulfillment": {
"staticFulfillment": {
"templatedResponse": {
"items": [
{
"simpleResponse": {
"textToSpeech": "alright.
playback stopped"
}
},
{
"deviceExecution": {
Kurzanleitung TUKpod
"command":
"com.acme.commands.stop_music",
"params": {
"playback": "False"
}
}
}
]
}
}
}
}
],
"types": [
{
"name": "$LightType",
"entities": [
{
"key": "LIGHT",
"synonyms": [
"LED",
"light",
"bulb",
"light bulb"
]
}
]
}
]
}
9.1.5.gactions runterladen:
9.1.6. hier: https://developers.google.com/actions/tools/gactions-cli
unter „Linux“ dann „arm“ rechter Mausklick und link kopieren
Terminal: „wget link einfügen“
Beispiel: wget https://dl.google.com/gactions/updates/bin/linux/arm/gactions"
9.1.7.Anschließen im Terminal „chmod +x gactions“ eingeben
9.1.8.Dann im Terminal ./gactions update --action_package actions.json --project
project_id eingeben
9.1.9.project_id ersetzen (vorher schon gesehen)
9.1.10.Dann auf die Url der im Terminal gegeben wird. und den code kopieren und
einfügen
Kurzanleitung TUKpod
9.1.11.Jetzt weiter mit „Modify the sample“
9.1.12. Auf der Weboberfläche unter api-explorer finden wir links Playback finden
wir wieder die verschiedenen Befehle, die wir unter pushtotalk.py einfügen
können (Beispiel: play and stop)
9.1.13. Anschließend gehts weiter mit „Run the Time“