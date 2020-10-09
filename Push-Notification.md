Dein WLANThermo verfügt über eine Schnittstelle zur Sendung von Alarm-Benachrichtigungen auf eins oder mehrere mobile Endgeräte entweder über den Messanger [Telegram](https://telegram.org/) (kostenlos) oder den Notification-Dienst [pushover](https://pushover.net/) (kostenpflichtig).

Erfordert die Aktivierung der Push-Benachrichtigung in den [Kanal-Einstellungen](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/Kanal-Einstellungen), Internetzugriff (Verbindung zum WLANThermo-Server) sowie einen Account beim jeweiligen externen Benachrichtigungs-Dienst. Die Kommunktiation zum Push-Dienst (verschlüsselte Verbindung) wird über den WLANThermo-Server umgesetzt.

Folgende Daten werden vom Dienst benötigt:

**Telegram**: Token, Chat ID<br>
**Pushover**: API Token/Key, User Key

Informationen zur Einrichtung eines Telegram-Bots und dem Auslesen des Token sowie der ChatID z. B. unter: [Link](https://www.tutonaut.de/anleitung-einfuehrung-in-telegram-bots-nachrichten-und-dateien-aus-dem-terminal-senden/).<br>
Hinweis dazu: Nachdem die Schritte 1 (Botfahther integrieren) und 2 (Telegram-Bot erstellen) in der Telegram-App durchgeführt wurden, muss unbedingt zuerst eine Nachricht an den neu erstellten Bot geschrieben werden. Dazu einfach den Link vom Botfather zur Unterhaltung mit dem Bot öffnen (der Link hinter der Textzeile: "You will find it at ...") und dort ein "Hallo" schreiben und abschicken. Beim Schritt 3 einfach den aufgeführten Link (https://api.telegram.org/bot123456:abcde1234ABCDE/getUpdates) an den Token des eigenen Bots anpassen und in einem beliebigen Browser öffnen (der Teil mit dem curl -X POST wird nicht gebraucht). In der sich öffnenden Textausgabe kann die Chat ID einfach ausgelesen werden.

Informationen zur Einrichtung eines pushover-Accounts unter [pushover](https://homematic.simdorn.net/pushover_net-api-key-erstellen/).

Nach dem Eintragen der Dienst-Daten kannst du dir zum Testen der Daten eine Testnachricht schicken lassen. Hierfür einfach den Button "Testnachricht senden" nutzen. Danach bitte nicht vergessen die Einstellungen zu speichern.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Notification-Einstellungen.png" alt="Push Notification" width="700">
<br><br/>

Beispielhafte Account-Daten:

**Telegram**

Token (45 Zeichen): 280220123:AAHdw_5QeO1lfIhXU8ja_IlpSSg2gYTJXXX<br>
ChatID (9 Zeichen): 256288665

**Pushover**

API Token (30 Zeichen): am7hrgkizhxbz89411y17kzo5w59jj   
User Key (30 Zeichen):  uxg4kym3shnhwjnz3ft5min2cwwest
