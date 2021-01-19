Der Zugriff auf die JSON API per MQTT erfolgt analog zum Zugriff über HTTP. Bisher sind jedoch nicht alle Befehle der HTTP API auch in MQTT umgesetzt. Aktuell existeren:

Beim Systemstart werden die Systemdaten in einem Settings-JSON über 
- WLanThermo/"hostname"/status/settings -> [/settings](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/HTTP#settings)
publiziert. Außerdem werden im ausgewählten Intervall die aktuellen Temperatur- und Pitmasterwerte in einem Data-JSON über
- WLanThermo/"hostname"/status/data -> [/data](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/HTTP#data)
gesendet. Das Settings-JSON kann zudem über
- WLanThermo/"hostname"/get/settings
abgefragt werden. Ebenso das Data-JSON über
- WLanThermo/"hostname"/get/data

Zum Setzen von Daten sind folgende Befehle bisher umgesetzt: 

- WLanThermo/"hostname"/set/channels -> [/setchannels](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/HTTP#setchannels)
- WLanThermo/"hostname"/set/system -> [/setsystem](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/HTTP#setsystem)
- WLanThermo/"hostname"/set/pitmaster -> [/setpitmaster](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/HTTP#setpitmaster)
- WLanThermo/"hostname"/set/pid -> [/setpid](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/HTTP#setpid)
- WLanThermo/"hostname"/set/iot -> [/setiot](https://github.com/WLANThermo-nano/WLANThermo_ESP32_Software/wiki/HTTP#setiot)

Alle hier verwendeten JSON-Objekte sind Teil des Settings- oder Data-JSON.