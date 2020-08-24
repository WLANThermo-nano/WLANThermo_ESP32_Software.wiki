## HTTP <a name="HTTP"></a>

NOTE: PUT/PATCH methods are only available with v1.0.10

**Get data requests:**

* [/data](#data)
* [/settings](#settings)
* [/info](#info)
* [/networklist](#networklist)


**Set data requests:**
* [/setsystem](#setsystem)
* [/setchannels](#setchannels)
* [/setpitmaster](#setpitmaster)
* [/setpid](#setpid)
* [/setIoT](#setIoT)
* [/setnetwork](#setnetwork)
* [/setDC](#setDC)
* [/setadmin](#setadmin)
* [/setapi](#setapi)


**Command requests:**
* [/configreset](#configreset)
* /restart
* /stopwifi
* /clearwifi
* /networkscan
* /newtoken
* /checkupdate
* /updatestatus
* /update
* [/url.json](#urljson)

***

### GET  /data <a name="data"></a>

>Description: Returns dynamic data.
>
>Return value: JSON object with nested objects/array **system**, **channel** and **pitmaster**.
>
>**system**: _(JSON object)_
>+ time: _(long)_ current unix timestamp
>+ unit: _(char)_ temperature unit ("C" = Celsius or "F" = Fahrenheit)
>+ soc: _(int)_ state of charge in % **(only for models with built-in battery)**
>+ charge: _(boolean)_ battery charging off/on **(only for models with built-in battery)**
>+ rssi: _(int)_ wifi strength in dBm
>+ online: _(int)_ cloud status (0 = not connected, 1 = standby, 2 = connected)

>
>**channel**: _(JSON array with nested JSON channel objects for each channel)_ <a name="channel"></a>
>+ number: _(int)_ channel id
>+ name: _(String)_ name of channel
>+ typ: _(int)_ probe type id, matching order in /settings [JSON sensor array](#sensor) 
>+ temp: _(float)_ current temperature
>+ min: _(float)_ minimum temperature alarm 
>+ max: _(float)_ maximum temperature alarm
>+ alarm: _(int)_ channel alarm configuration (0 = off, 1 = push, 2 = buzzer, 3 = push + buzzer)
>+ color: _(String)_ channel color in hexadecimal
>+ fixed: _(boolean)_ fixed probe type (if true probe type cannot be changed)
>+ connected: _(boolean)_ wireless probe connection status (true = wireless probe is connected)
>
>**pitmaster**: _(JSON object)_ <a name="pitmaster"></a>
>+ type: _(JSON array with Strings)_ available pitmaster states ("off" / "manual" / "auto") <a name="pitmastertyp"></a>
>+ pm: _(JSON array with nested JSON pitmaster objects)_ <a name="pm"></a>
>>+ id: _(int)_ pitmaster id
>>+ channel: _(int)_ channel number, matching possible channels in /data [JSON channel array](#channel)
>>+ pid: _(int)_ pid profile id, matching profile in /settings [JSON pid array](#pid) 
>>+ value: _(int)_ pitmaster value in % (only writeable in pitmaster state "manual")
>>+ set: _(float)_ set temperature (only writeable in pitmaster state = "auto")
>>+ typ: _(String)_ pitmaster state, matching possible [states](#pitmastertyp)
>>+ set_color: _(String)_ set value color in hexadecimal
>>+ value_color: _(String)_ pitmaster value color in hexadecimal
>
>Remarks: only wired probes are allowed for pitmaster channels.
>
>Example: 

`{"system":{"time":"1598259582","unit":"C","rssi":-39,"online":2},"channel":[{"number":1,"name":"Kanal 1","typ":0,"temp":999.00,"min":10.00,"max":25.00,"alarm":2,"color":"#0C4C88","fixed":false,"connected":false},{"number":9,"name":"TypK 1","typ":15,"temp":999.00,"min":10.00,"max":35.00,"alarm":0,"color":"#00FF00","fixed":true,"connected":false},{"number":13,"name":"Meater1KT","typ":16,"temp":24.90,"min":10.00,"max":35.00,"alarm":0,"color":"#A349A4","fixed":true,"connected":true},"pitmaster":{"type":["off","manual","auto"],"pm":[{"id":0,"channel":1,"pid":1,"value":0,"set":50.00,"typ":"off","set_color":"#ff0000","value_color":"#000000"},{"id":1,"channel":2,"pid":1,"value":0,"set":50.00,"typ":"off","set_color":"#FE2EF7","value_color":"#848484"}]}}`

[up](#HTTP)
***

### GET  /settings  <a name="settings"></a>

>Description: Returns static data.
>
>Return value: JSON object with nested objects/arrays **device**, **system**, **sensors**, **pid**, **aktor**, **display**, **features**, **iot**, **hardware** and **notes**.
>
>**device**: _(JSON object)_
>+ device: _(String)_ device description ("nano", "mini", "link")
>+ serial: _(String)_ serial number (unique for a one device)
>+ cpu: _(String)_ cpu description
>+ flash_size: _(long)_ flash size
>+ hw_version: _(String)_ hardware version of device, matching Strings in /settings [JSON hardware array](#hardware)
>+ sw_version: _(String)_ software version of device
>+ api_version: _(String)_ api version
>+ language: _(String)_ system language
>
>**system**: _(JSON object)_
>+ time: _(long)_ current unix timestamp
>+ unit: _(char)_ temperature unit "C" = Celsius or "F" = Fahrenheit
>+ ap: _(String)_ AP name
>+ host: _(String)_ host name
>+ language: _(String)_ system language
>+ version: _(String)_ current firmware version
>+ getupdate: _(String)_ firmware update version, "false" if no update available 
>+ autoupd: _(boolean)_ autosearch for updates disabled/enabled
>+ prerelease: _(boolean)_ autosearch incl. prerelease updates disabled/enabled
>+ hwversion: _(String)_ hardware version of device, matching Strings in /settings [JSON hardware array](#hardware)
>
>**hardware**: _(JSON array with Strings)_ possible hardware versions <a name="hardware"></a>
>
>**sensors**: _(JSON array with nested JSON sensor object for each sensor)_ possible temperature probes <a name="sensor"></a>
>+ type: _(int)_ sensor id
>+ name: _(String)_ sensor name
>+ fixed: _(boolean)_ fixed sensor type (if true, this sensor type cannot be selected, is assigned by the system)
>
>**features**: _(JSON object with nested JSON objects for each feature)_ possible hardware features
>+ bluetooth: _(boolean)_ bluetooth availability
>+ pitmaster: _(boolean)_ pitmaster availability
>
>**pid**: _(JSON array with nested JSON pid objects for each profil)_ <a name="pid"></a>
>+ name: _(String)_ profil name
>+ id: _(int)_ profil id
>+ aktor: _(int)_ pitmaster actor, matching Strings in /settings [JSON aktor array](#aktor)
>+ Kp: _(float)_ proportional factor
>+ Ki: _(float)_ integral factor
>+ Kd: _(float)_ differential factor
>+ DCmmin: _(int)_ duty cycle min total value [0-100] (only available for aktor = "SSR"/"FAN"/"DAMPER")
>+ DCmmax: _(int)_ duty cycle max total value [0-100] (only available for aktor = "SSR"/"FAN"/"DAMPER")
>+ opl: _(boolean)_ open lid detection enable/disable
>+ SPmin: _(int)_ servo pulse min total value (only available for aktor = "SERVO"/"DAMPER")
>+ SPmax: _(int)_ servo pulse max total value (only available for aktor = "SERVO"/"DAMPER")
>+ link: _(int)_ link process between actuators (only available for aktor = "DAMPER")
>+ tune: _(boolean)_ autotune process enable/disable **(currently not in use)**
>+ jp: _(int)_ jump power value [10-100]
>
>**aktor**: _(JSON array with Strings)_ possible pitmaster actuators <a name="aktor"></a>
>
>**display**: _(JSON object)_ 
>+ updname: _(String)_ display description
>+ orientation: _(int)_ display orientation
>
>**iot**: _(JSON object)_
>+ PMQhost: _(String)_ MQTT host name
>+ PMQport: _(int)_ MQTT port
>+ PMQuser: _(String)_ MQTT user name
>+ PMQpass: _(String)_ MQTT password
>+ PMQqos: _(int)_ MQTT QoS
>+ PMQon: _(boolean)_ MQTT enable/disable
>+ PMQint: _(int)_ MQTT send interval
>+ CLon: _(boolean)_ Cloud enable/disable
>+ CLtoken: _(String)_ Cloud token
>+ CLint: _(int)_ Cloud send interval
>+ CLurl: _(String)_ Cloud url
>
>**notification**: _(JSON object)_ possible notification services <a name="notification"></a>
>+ ext: _(JSON object)_ external notification service
>>+ on: _(int)_ notification status (0 = off, 1 = on, 2 = test message [temporary state])
>>+ token: _(String)_ notification service token
>>+ token: _(String)_ notification service id
>>+ repeat: _(int)_ notification send replay [1-10]
>>+ service: _(int)_ notification service matching order in [services](#services) 
>>+ services: _(JSON array)_ possible external notification services <a name="services"></a>
>
>Example:

`{"device":{"device":"mini","serial":"2462abc2fed8","cpu":"esp32","flash_size":16777216,"hw_version":"v2","sw_version":"v1.0.9","api_version":"1","language":"de"},"system":{"time":"1598262454","unit":"C","ap":"MINI-AP","host":"MINI-2462abc2fed8","language":"de","version":"v1.0.9","getupdate":"false","autoupd":true,"prerelease":true,"hwversion":"V2"},"hardware":["V2"],"api":{"version":"1"},"sensors":[{"type":0,"name":"1000K/Maverick","fixed":false},{"type":1,"name":"Fantast-Neu","fixed":false},{"type":2,"name":"Fantast","fixed":false},{"type":3,"name":"100K/iGrill2","fixed":false},{"type":4,"name":"ET-73","fixed":false},{"type":5,"name":"Perfektion","fixed":false},{"type":6,"name":"50K","fixed":false},{"type":7,"name":"Inkbird","fixed":false},{"type":8,"name":"100K6A1B","fixed":false},{"type":9,"name":"Weber_6743","fixed":false},{"type":10,"name":"Santos","fixed":false},{"type":11,"name":"5K3A1B","fixed":false},{"type":12,"name":"PT100","fixed":false},{"type":13,"name":"PT1000","fixed":false},{"type":14,"name":"ThermoWorks","fixed":false},{"type":15,"name":"Typ K","fixed":true},{"type":16,"name":"Bluetooth","fixed":true},{"type":17,"name":"Maverick","fixed":true}],"features":{"bluetooth":true,"pitmaster":true},"pid":[{"name":"Servo MG995","id":0,"aktor":2,"Kp":104.00,"Ki":0.20,"Kd":0.00,"DCmmin":25.00,"DCmmax":75.00,"opl":0,"SPmin":20.00,"SPmax":80.00,"link":0,"tune":0,"jp":100},{"name":"TITAN 50x50","id":1,"aktor":1,"Kp":3.80,"Ki":0.01,"Kd":128.00,"DCmmin":25.00,"DCmmax":100.00,"opl":0,"SPmin":0.00,"SPmax":0.00,"link":0,"tune":0,"jp":70},{"name":"Kamado 50x50","id":2,"aktor":1,"Kp":7.00,"Ki":0.02,"Kd":630.00,"DCmmin":25.00,"DCmmax":100.00,"opl":0,"SPmin":0.00,"SPmax":0.00,"link":0,"tune":0,"jp":70},{"name":"Damper","id":3,"aktor":3,"Kp":3.80,"Ki":0.01,"Kd":128.00,"DCmmin":25.00,"DCmmax":100.00,"opl":0,"SPmin":25.00,"SPmax":75.00,"link":0,"tune":0,"jp":70}],"aktor":["SSR","FAN","SERVO","DAMPER"],"display":{"updname":"NX3224K028-0","orientation":0},"iot":{"PMQhost":"192.168.2.1","PMQport":1883,"PMQuser":"","PMQpass":"","PMQqos":0,"PMQon":false,"PMQint":30,"CLon":true,"CLtoken":"2462abc2fed85f2f0d4f63","CLint":3,"CLurl":"dev-cloud.wlanthermo.de/index.html"},"notes":{"fcm":[],"ext":{"on":0,"token":"","id":"","repeat":1,"service":0,"services":["telegram","pushover"]}}}`

[up](#HTTP)
***

### GET  /info  <a name="info"></a>


[up](#HTTP)
***

### GET  /networklist  <a name="networklist"></a>

>Description: Returns wifi network scan data.
>
>Return value: JSON object with nested array **scan**.
>
>+ Connect: _(boolean)_ wifi connection state
>+ SSID: _(String)_ current connected SSID
>+ BSSID: _(String)_ current connected MAC
>+ IP: _(String)_ current IP
>+ Mask: _(String)_ 
>+ Gate: _(String)_
>+ RSSI: _(int)_ 
>+ Enc: _(boolean)_ 
>
>**Scan**: _(JSON array with nested JSON wifi scan objects)_ found wifi networks <a name="networkscan"></a>
>+ SSID: _(String)_ 
>+ BSSID: _(String)_ 
>+ RSSI: _(int)_ 
>+ Enc: _(boolean)_ 
>
>Example:
`{"Connect":true,"SSID":"WLAN-XXXXX","BSSID":"38:10:D5:D1:BC:8B","IP":"192.168.178.53","Mask":"255.255.255.0","Gate":"192.168.178.1","Scan":[{"SSID":"WLAN-XXXXX","BSSID":"38:10:D5:D1:BC:8B","RSSI":-42,"Enc":true},{"SSID":"EasyBox-767780","BSSID":"D4:60:E3:BD:BA:9C","RSSI":-66,"Enc":true},{"SSID":"FRITZ!Box 7590 LD","BSSID":"44:4E:6D:3B:0E:0F","RSSI":-76,"Enc":true}],"RSSI":-42,"Enc":true}`


[up](#HTTP)
***

### POST|PUT|PATCH  /setsystem  <a name="setsystem"></a>

>Description: Sets system parameters.
>
>Request Authentication: yes 
>
>Arguments (in the POST|PUT|PATCH request body): JSON system object (see [**/settings**](#settings))
>
>**Used keys in JSON system object:**
>+ ap: _(String: max. 13 character, UTF8)_ AP name
>+ host: _(String: max. 13 character, UTF8)_ host name
>+ language: _(String: ["de","en"])_ system language
>+ unit: _(char: ["C", "F"])_ temperature unit
>+ autoupd: _(boolean)_ autosearch for updates disabled/enabled
>+ prerelease: _(boolean)_ autosearch incl. prereleases disabled/enabled
>
>Return value: _(text/plain)_ true/false 
>
>Remarks: Send the whole JSON system object with all keys (PUT) or selected keys (PATCH).
>
>Example:

`{"ap":"NANO-AP","host":"myWLANThermo","language":"de","unit":"C","autoupd":true,"prerelease":false}`

[up](#HTTP)
***

### POST|PUT|(PATCH)  /setchannels  <a name="setchannels"></a>

>Description: Sets channel parameters.
>
>Request Authentication: yes 
>
>Arguments (in the POST|PUT|(PATCH) request body): JSON nested channel object (see [**/data**](#data))
>
>**Used keys in JSON channel object:**
>+ number: _(int: [1, 24])_ channel id (is used for identification data source, must always be sent)
>+ name: _(String: max. 10 character, UTF8)_ name of channel
>+ typ: _(int:[[JSON sensors array](#probe)])_ probe typ id (only if "fixed" = false)
>+ min: _(float: [-30.0, 999.9])_ minimum temperature alarm 
>+ max: _(float: [-30.0, 999.9])_ maximum temperature alarm
>+ alarm: _(int)_ channel alarm configuration (0 = off, 1 = push, 2 = buzzer, 3 = push + buzzer)
>+ color: _(String: woher?)_ channel color in hexadecimal
>
>Return value: _(text/plain)_ true/false
>
>Remarks: Send only one nested JSON object from the JSON channel array. Send the whole nested JSON object with all keys (PUT) or selected keys (PATCH). But, "number" must always be sent with valide value to identify the data source.
>
>Example: 

`{"number":1,"name":"Kanal 1","typ":0,"temp":24.50,"min":10.00,"max":35.00,"alarm":1,"color":"#0C4C88"}`

[up](#HTTP)
***

### POST|PUT  /setpitmaster  <a name="setpitmaster"></a>

>Description: Sets pitmaster parameters.
>
>Request Authentication: yes 
>
>Arguments (in the POST|PUT request body): JSON pitmaster array with nested pitmaster objects (see [**/data**](#data))
>
>**Used keys in JSON pitmaster object:**
>+ id: _(int: [0, 1])_ pitmaster id
>+ channel: _(int: [1, 10])_ channel number, only used for typ "auto"
>+ pid: _(int: [[JSON pid array](#pid)])_ pid profile id  
>+ value: _(int: [0, 100])_ pitmaster value in %, only used for "manual"
>+ set: _(float: [0.0, 999.9])_ set temperature, only used for "auto"
>+ typ: _(String: ["off", "manual", "auto"])_ pitmaster state
>
>Return value: _(text/plain)_ true/false
>
>Remarks: Send only a complete nested JSON pitmaster object (or more objects) **in the JSON array**, otherwise it fails. 
>
>Example: 

`[{"id":0,"channel":1,"pid":0,"value":0,"set":50.00,"typ":"off"}]`

[up](#HTTP)
***

### POST|PUT|(PATCH)  /setpid  <a name="setpid"></a>

>Description: Sets pid parameters.
>
>Request Authentication: yes 
>
>Arguments (in the POST request body): JSON pid array with nested objects (see **/settings**)
>
>**Used keys in JSON pid object:**
>+ name: _(String: max. 10 character, UTF8)_ name of pid profil
>+ id: _(int: [0, length of [[JSON pid array](#pid)])_ profil id
>+ aktor: _(int: [JSON aktor array](#aktor))_ actuator
>+ Kp: _(float)_ proportional factor
>+ Ki: _(float)_ integral factor
>+ Kd: _(float)_ differential factor
>+ DCmmin: _(int: [0, 100])_ duty cycle min total value (only available for aktor = "SSR"/"FAN"/"DAMPER")
>+ DCmmax: _(int: [0, 100])_ duty cycle max total value (only available for aktor = "SSR"/"FAN"/"DAMPER")
>+ opl: _(boolean)_ open lid detection enable/disable
>+ SPmin: _(int: [0, 100])_ servo pulse min total value (only available for aktor = "SERVO"/"DAMPER")
>+ SPmax: _(int: [0: 100])_ servo pulse max total value (only available for aktor = "SERVO"/"DAMPER")
>+ link: _(int: [0, 1])_ link process between actuators (only available for aktor = "DAMPER")
>+ tune: _(boolean)_ autotune process enable/disable **(currently not in use)**
>+ jp: _(int: [0, 100])_ jump power value
>
>Return value: _(text/plain)_ true/false
>
>Remarks: Send one or more nested [[JSON pid objects](#pid)] **in the JSON pid array**, with whole nested JSON object with all keys (PUT) or selected keys (PATCH). But, "id" must always be sent with valide value to identify the data source.
>
>Example: 

`[{"name":"SSR SousVide","id":0,"aktor":0,"Kp":104.00,"Ki":0.20,"Kd":0.00,"DCmmin":0.00,"DCmmax":100.00,"opl":0,"SPmin":0.00,"SPmax":0.00,"link":0,"tune":0,"jp":100}, "name":"TITAN","id":1,]`

[up](#HTTP)
***

### POST|PUT|PATCH  /setIoT  <a name="setIoT"></a>

>Description: Sets IoT parameters.
>
>Request Authentication: yes 
>
>Arguments (in the POST|PUT|PATCH request body): JSON IoT object (see **/settings**)
>
>Return value: _(text/plain)_ true/false
>
>Remarks: Send the complete IoT object with all keys (PUT) or selected keys (PATCH).
>
>Example: 

`{"PMQhost":"192.168.2.1","PMQport":1883,"PMQuser":"","PMQpass":"","PMQqos":0,"PMQon":false,"PMQint":30,"CLon":true,"CLtoken":"fcf5c46d64b05f3ede4810","CLint":15,"CLurl":"dev-cloud.wlanthermo.de/index.html"}`

[up](#HTTP)
***

### POST  /setnetwork  <a name="setnetwork"></a>

>Description: Starts WiFi connection test with sent network parameters (ssid, password).
>
>Request Authentication: yes 
>
>Arguments (in the POST request body): JSON object with keys ssid and password (see Example)
>
>Return value: _(text/plain)_ true/false
>
>Remarks: Sent ssid and password are only saved if Wifi connection could be established. Limit ssid to 32 characters and password to 63 characters. Possible password characters: &%_~!@#$^*()-+|={}[]:;<>?,./`Aa1234567890. Don’t use '\". 
>
>Example: 

`{"ssid":"xxx","password":"xxx"}`

[up](#HTTP)
***

### POST  /setapi  <a name="setapi"></a>

>Description: Change API settings (Server-URLs, Update informations, Connection states).
>
>Request Authentication: yes 
>
>Arguments (in the POST request body): JSON API object
>
>Return value: _(text/plain)_ true/false 
>
>Remarks:
>
>Example: 

`coming soon`

[up](#HTTP)
***

### POST  /setadmin  <a name="setadmin"></a>

>Description: Change password for admin profil.
>
>Request Authentication: yes 
>
>Arguments (form-data): (char) wwwpassword, describes the new password
>
>Return value: _(text/plain)_ true/false 
>
>Remarks: For Request Authentication use old password.
>
>Example: 

[up](#HTTP)
***

### POST  /configreset  <a name="configreset"></a>

>Description: Resets configuration to default.
>
>Request Authentication: no 
>
>Arguments: no
>
>Return value: true/false 

[up](#HTTP)
***
