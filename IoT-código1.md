### IoT código 1

Las librerías a ocupar en arduino IDE son las siguientes:

```C
#include <Arduino.h>
#include <ArduinoJson.h>
#include <ESP8266WiFi.h>
#include <ArduinoHttpClient.h>
```
Estas librerias se encargarán de dar el formato adecuado a las cadenas de información que requiere el protocolo MQTT. Enseguida se escriben los datos de acceso al punto de red:

```C
const char* ssid = "TP-Link_E24A"; // nombre de la red a la que se va a conectar
const char* password =  "80419020"; //password de la red
const char* device_secret_key = "d_sk_B6nhRp8zRbBwrkuzU2hcXeG2"; //contraseña que se obtiene de la configuración del dispositivo en wia
```

