Die Bedienung deines WLANThermo auf einem WLAN-fähigen Endgerät erfolgt über das integrierte Webinterface. 

Der Zugriff auf das Webinterface erfolgt über die aktuelle IP-Adresse deines WLANThermo:
* befindet sich dein WLANThermo im AP-Modus lautet die IP-Adresse immer: 192.168.66.1
* ist dein WLANThermo mit deinem Heimnetzwerk verbunden, so erhält es die IP-Adresse von deinem WLAN-Router

Solltest du die IP-Adresse in deinem Heimnetzwerk mal vergessen haben, so kannst du sie jederzeit auch über das Display am Gerät auslesen. Schau dir dafür am Besten auch die [Bedienung des WLANThermo](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/Bedienung) direkt am Gerät einmal an.

Öffnen kannst du das Webinterface in einem beliebigen Browser auf deinem Endgerät, du brauchst also keine zusätzliche Software zu installieren. Die Darstellung des Webinterfaces passt sich dem Endgerät an, sodass es sich auch auf einem Handy gut bedienen lässt. Um einen schnellen Zugriff auf das Webinterface zu erlangen, bietet es sich an, eine Browserverknüpfung auf dem Startbildschirm anzulegen. So lässt sich das Webinterface mit einem Klick bequem öffnen. Mit Hilfe unseres Demo-Webinterfaces kannst du die Funktionalität des Webinterfaces gerne einmal im Vorfeld testen: [Demo-Webinterface](http://demo.wlanthermo.de/) 

Der einzige Unterschied zu einer App liegt darin, dass bei einem Webinterface keine direkte Push-Benachrichtung am Handy über das Webinterface möglich ist. Dafür kannst du aber externe Benachrichtungsdienste (Telegram, Pushover) in deinem WLANThermo einrichten, über die du dann eine Benachrichtung erhälst. Wie das geht, siehst du [hier](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/Push-Notification). Der Vorteil dabei ist, dass du über den externen Dienst die Benachrichtigung auch an verschiedene Endgeräte gleichzeitig schicken kannst.

Zudem ist das Webinterface immer aktuell. Bei einem Update des Systems erhälst du automatisch immer die neuste Version des Webinterfaces sowie der Firmware.

Nun zur Optik: Bei Aufruf der IP-Adresse deines WLANThermo öffnet sich das Webinterface in der Home-Ansicht.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Hauptmenue.JPG" alt="Webinterface Hauptansicht" width="700">
<br><br/>

Das Webinterface teilt sich in die folgenden drei Bereiche:
* Statusleiste
* Menüleiste
* Anzeigefeld

Die **Statusleiste** befindet sich im oberen Bereich des Webinterfaces. In der Statusleiste werden Informationen zum Hostnamen, zum Ladezustand des integrierten Akkus, zum WLAN-Empfang und zu anstehenden [Updates](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/Update) angezeigt.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Statusleiste.png" alt="Webinterface Statusleiste" width="700">
<br><br/>

Anhand des **Hostnamen** kannst du dein WLANThermo eindeutig zuordnen. Der Hostname kann im Reiter [System](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/System-Einstellungen) verändert werden.
Das **Batterie-Icon** gibt den aktullen Ladezustand des im WLANThermo integrierten Akkus an und ob dieser gerade geladen wird. Das **Wifi-Icon** wiederum zeigt die aktuelle Signalstärke deiner WLAN-Verbindung an. Dur einen Klick auf den Symbolbereich wird die Symboldarstellung für kurze Zeit in eine alphanumerische Darstellung umgeschaltet, so dass man Signalstärke und Ladezustand des Akkus genauer ablesen kann.
Steht ein Update zur Verfügung wird dieses über das **Update-Icon** (gelbes Auszufezeichen) angezeigt. Das Update kann durch einen Klick auf das Update-Icon gestartet werden.

Die **Menüleiste** befindet sich auf der linken Seite des Webinterfaces und dient der Navigation durch das Webinterface. Wird das Webinterface auf einem Smartphone geöffnet, wird das Menü standardmäßig nicht direkt angezeigt. Statt dessen wird in der Statusleiste ein sog. **Sandwich-Icon** dargestellt. 

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Statusleiste_Handy.png" alt="Webinterface Statusleiste" width="400">
<br><br/>

Ein Klick auf das Sandwich-Icon öffnet die Menüleiste.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Handyansicht.png" alt="Webinterface Statusleiste" width="400">
<br><br/>

Das Menü umfasst die Punkte:
* [Home](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/Temperaturmessung): Temperaturanzeige
* [WLAN](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/WLAN): Einstellungen zur WLAN-Verbindung ansehen und ändern
* [Bluetooth](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/Bluetooth-Schnittstelle): Einstellungen zur Bluetooth-Bridge ansehen und ändern
* [System](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/System-Einstellungen): System-Einstellungen ansehen und ändern
* [Pitmaster](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/Pitmaster): Pitmaster einstellen und aktivieren
* [Cloud Service](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/CloudService): Einstellungen zur Datenspeicherung und Datensendung ansehen und ändern
* [Private MQTT](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/Private-MQTT): Einstellungen zur Einbindung ins SmartHome-System ändern.
* [Push Notification](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/Push-Notification): Einstellungen zur Alarm-Benachrichtigung ansehen und ändern
* Über: Informationen zu den Entwicklern

Beim Start des Webinterfaces oder nach dem Speichern von Einstellungen öffnet sich im Anzeigefeld die **Home**-Ansicht. In dieser präsentiert dir das Webinterface deine aktuellen Grill-Temperaturen. Die Ansicht des Webinterfaces passt sich deinem Endgerät intuitiv an, sodass du immer die beste Ansicht auf deine Temperaturdaten hast. Angezeigt werden entweder alle Messkanäle - sofern kein Fühler angeschlossen ist - oder alle aktiven Messkanäle. Ein Messkanal ist aktiv, sofern die am Fühler gemessenen Werte in einem sinnvollen Messbereich liegen. Ist ein Kanal inaktiv wird statt einer Temperatur der Ausdruck "OFF" im Kanalfeld dargestellt.

Pro aktivem Messkanal wird ein **Kanalfeld** angezeigt. Ist kein Messkanal aktiv werden alle acht inaktiven Messkanäle in Form ihres Kanalfeldes angezeigt.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Temperaturkanal.png" alt="Webinterface Statusleiste" width="700">
<br><br/>

In einem Kanalfeld werden folgende Werte dargestellt:

* Kanal-Name
* Kanal-Nummer (ist fest vergeben)
* obere Temperaturgrenze
* untere Temperaturgrenze
* aktueller Temperaturwert

Liegt die aktuelle Temperatur eines Kanals oberhalb der oberen Temperaturgrenze, so wird die aktuelle Kanaltemperatur rot dargestellt. Liegt die aktuelle Temperatur des Kanals unterhalb der unteren Temperaturgrenze, so erfolgt die Darstellung in blau. Diese Form der Kanalalarmierung erfolgt immer. Darüberhinaus gibt es noch weitere Alarm-Möglichkeiten, die separat aktiviert werden müssen.

Durch einen Klick auf ein Kanalfeld wir die Konfigurationsseite des jeweiligen Kanals aufgerufen.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Kanalkonfiguration.png" alt="Webinterface Kanaleinstellungen" width="700">
<br><br/>

Je Messkanal können folgende Einstellungen getroffen werden.

* **Kanal Name**: Hier kann ein individueller Name für den Kanal definiert werden. Der Name ist auf 12 Zeichen beschränkt.
* **Temp Max**: Legt die obere Temperaturgrenze fest
* **Temp Min**: Legt die untere Temperaturgrenze fest
* **Fühler**: Legt den Typ des angeschlossenen Fühlers fest. Dein WLANThermo kann eine Vielzahl verschiedener Fühlertypen auswerten. Für eine korrekte Temperaturanzeige achte auf die Einstellung des korrekten Fühlertyps.
* **Farbe**: Legt die Farbe des Kanals fest, diese wird sowohl am Kanalfeld sowie im Temperaturgraph im Nano Cloud Graph angezeigt.
* **Push Alarm**: Aktiviert für diesen Kanal eine zusätzliche Alarmierung bei Unter-/Überschreitung der Grenztemperaturen per Push Benachrichtigung mittels Telegram oder Pushover. Der Alarm wird nur ausgeführt, wenn entsprechende Einstellungen im Reiter "Push Notification" eingetragen sind.
* **Summer Alarm**: Aktiviert für diesen Kanal eine zusätzliche Alarmierung bei Unter-/Überschreitung der Grenztemperaturen per Hardware-Summer direkt an deinem WLANThermo Nano. Dieser Alarm kann auch nur am Thermometer direkt beendet werden.

Änderungen an den Einstellungen werden erst durch das Speichern an dein WLANThermo weitergegeben. Nicht gespeichert Einstellungen gehen bei einem Wechsel im Menü oder durch Betätigen des Zurück-Buttons verloren.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Speichern.png" alt="Webinterface Speichern" width="600">
<br><br/>

