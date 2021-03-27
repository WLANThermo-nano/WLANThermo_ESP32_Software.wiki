**Bedienungen am Gerät**<br>

Die Bedienung am WLANThermo Nano selbst erfolgt über zwei Buttons und einem 1,3"-OLED-Display auf der Oberseite. Neben der Darstellung der aktuellen Temperaturen dient die manuelle Bedienung zur Einsicht und Veränderung ausgewählter Einstellungen an den Kanälen, dem Pitmaster und dem System.

Hinweis: seit der Version Nano V3 ist das Display einfarbig (blau).

Die Menü-Bedienung folgt nach folgenden Regeln:

**B1K** => Button 1 (links) kurz gedrückt (<1s)<br>
**B1L** => Button 1 (links) lange gedrückt (>1s)<br>
**B1D** => Button 1 (links) Doppeltklick<br>
**B2K** => Button 2 (rechts) kurz gedrückt (<1s)<br>
**B2L** => Button 2 (rechts) lange gedrückt (>1s)<br>
**B2D** => Button 2 (rechts) Doppeltklick<br>

<br><br/>
**Systemstart**<br>
Nach dem Einschalten des WLANThermo Nano erscheint während des Systemstarts am OLED-Display für ein paar Sekunden der Startscreen:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Men%C3%BC/Logo.jpg" alt="OLED Logo" width="300">
<br><br/>

<br><br/>
**Temperaturmenü**<br>
Nach dem Systemstart erscheint das Temperaturmenü, beginnend mit Kanal 1:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Men%C3%BC/Tempmenue2.jpg" alt="OLED Temperaturmenu" width="300">
<br><br/>

Die Titelleiste (gelber Bereich) dient zur Anzeige von permanent wichtigen Daten wie Akkuladezustand, WLAN-Empfang und Pitmasteraktivität. Im Hauptfeld werden alle weiteren Informationen angezeigt, welche vom User beeinflusst werden können.
Messkanäle die nicht in Verwendung sind, werden mit dem Schlüsselwort OFF gekennzeichnet. 

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Men%C3%BC/Uebersicht.png" alt="Menü Übersicht" width="400">
<br>

1. Anzeige für den Ladezustand des eingebauten Akkus. Beim Laden des Akkus erscheint ein kleiner Pfeil im Icon.

2. Pitmasteraktivität (wird nur angezeigt, wenn der [Pitmaster](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/Pitmaster) aktiviert ist):
   * P = Pitmaster auto-Modus, M = Pitmaster manual-Modus, A = Pitmaster autotune-Modus
   * 20.0 = eingestellte Solltemperatur
   * 14% = Pitmasterwert

3. (nicht mehr vorhanden) 

4. Anzeige der Signalstärke das WLAN-Signals.

5. Aktueller Messkanal. Im Symbol wird der aktuelle Messwert als Balken dargestellt und skaliert auf die beiden Temperaturgrenzwerte (siehe Kanal-Einstellungen)

6. Pitmaster: Tendenz des Pitmasterwerts

7. Messkanalanzeige mit dem aktuellen Messwert in Grad Celsius oder Fahrenheit

<br><br/>
**Alarmfunktion**<br>

Sobald ein Grenzwert über- bzw. unterschritten wird, fängt die Temperaturanzeige des entsprechenden Kanals an zu blinken. Ist zusätzlich die Alarmierung per Hardwaresummer aktivirt, erscheint im Display ein Warnhinweis mit der Angabe des betroffen Kanals. Sollten mehrere Kanäle betroffen sein, erscheint nacheinander zu jedem Kanal ein entsprechender Hinweis. Über die Pushbuttons kann der Alarm quittiert werden und der Hardwaresummer deaktiviert werden.

<br><br/>
**Änderungsmodus**<br>

Um Änderungen an einer Einstellung durchzuführen muss die entsprechende Einstellung mit einem B2D in den Änderungsmodus versetzt werden. Beendet wird der Änderungsmodus ebenfalls mittels eines B2D. Dieses Vorgehen gilt für alle änderbaren Einstellungen im Menü. Während der Änderungsmodus aktiv ist, blinkt die ausgewählte Einstellung.

<br><br/>
**Menüstruktur**<br>

Ausgehend vom Temperaturmenü gelangt man mit einem **B2L** ins Hauptmenü. Das Hauptmenü umfasst das Temperaturmenü, das Pitmastermenü und das Systemmenü. Mit **B1K** und **B2K** kann durchs Menü navigiert werden. Wiederrum mit einem **B2L** gelangt man in eins der drei Menüs. Folgendes Schaubild zeigt die Menüstruktur im Detail.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Men%C3%BC/Struktur%20Pitmaster%20und%20System.jpg" alt="OLED Struktur Pitmastermenu" width="900">
<br><br/>

**Back-Seiten**<br>

Mit Hilfe der Back-Seiten gelangt man im Pitmaster- und System-Menü durch deinen **B2L** zurück ins Hauptmenü. Die selbe Funktion kann auch mit einem **B1L** erzielt werden.

<br><br/>
**Pitmaster-Menü**<br>

Am OLED können nur ausgewählte Pitmaster-Einstellungen verändert werden sowie der Pitmaster im auto-Modus gestartet werden. Für den vollen Funktionsumfang siehe auch die [Pitmasterbeschreibung](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/Pitmaster) für das Webinterface.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Men%C3%BC/Pitmaster-Einstellungen.png" alt="OLED Pitmaster-Einstellungen" width="700">
<br><br/>

1. **Pitmaster**<br> 
In diesem Menüpunkt kann das Pitmaster-Profil ausgewählt werden.

2. **Channel**<br> 
Hier kann man den Messkanal einstellen anhand dessen der Pitmaster regeln soll. 

3. **Set**<br>
In diesem Punkt kann die zu erreichende Solltemperatur für den Pitmaster eingestellt werden.

4. **Active**<br>
Hier kann der Pitmaster ein oder ausgeschaltet werden (nur auto-Modus).
<br><br/>

**System-Menü**<br>

Am OLED können nur ausgewählte System-Einstellungen verändert werden, das Menü dient vielmehr der Kontrollansicht. Für den vollen Funktionsumfang der System-Einstellungen siehe auch die [Systembeschreibung](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/System-Einstellungen) für das Webinterface.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Men%C3%BC/System-Einstellungen.png" alt="OLED System-Einstellungen" width="700">
<br><br/>

1. **SSID**<br> 
Hier kann man die SSID des Netzwerks ablesen mit dem die NANO verbunden ist. Befindet sich die Nano im AP-Modus wird an dieser Stelle die SSID des Access Points angezeigt, mit dem man sich verbinden kann.

2. **IP**<br>
An dieser Stelle findet man die IP Adresse der NANO.

3. **Host-Name**<br>
In diesem Punkt ist der Hostname der NANO zu finden.

4. **Unit**<br>
Hier kann man die Temperatureinheit °C oder °F einstellen.

5. **Firmware**<br>
An dieser Stelle ist die aktuelle Firmware-Version der NANO zu finden. Ein Doppelklick rechts löst den [Updateprozess]() aus.

<br><br/>
**Kanal-Menü**<br>

Wiederum ausgehend vom Temperaturmenü gelangt man mit einem **B1L** ins Kanalmenü des entsprechenden Kanals. Am OLED können nur ausgewählte Kanal-Einstellungen verändert werden. Für den vollen Funktionsumfang der Kanal-Einstellungen siehe auch die [Kanalbeschreibung](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/Kanal-Einstellungen) für das Webinterface.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Men%C3%BC/Kanal-Einstellungen.png" alt="OLED Kanal-Einstellungen" width="700">
<br><br/>

1. **obere Alarmgrenztemperatur**<br>
Hier kam der Max Alarm für den jeweiligen Messkanal eingestellt werden.

2. **untere Alarmgrenztemperatur**<br>
Hier kam der Min Alarm für den jeweiligen Messkanal eingestellt werden.

3. **Typ**<br>
Hier kann der Typ des eingesteckten Fühlers eingestellt werden.

4. **Alarm**<br>
Hier kann die Alarmierung des jeweiligen Messkanals aktiviert werden. Es wird unterschieden zwischen off/push/summer/all.

Folgendes Schema zeigt die detailierte Bedienung des Kanalmenüs:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Men%C3%BC/Struktur%20Temperatur.jpg" alt="OLED Strukur Temperaturmenu" width="900">
<br><br/>





