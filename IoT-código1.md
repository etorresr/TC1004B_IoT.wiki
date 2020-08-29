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
const char* ssid = "TP-LinkA"; // nombre de la red a la que se va a conectar
const char* password =  "80qrte20"; //password de la red
const char* device_secret_key = "d_skB6rkuzU2hcXeG2"; //contraseña que se obtiene de la configuración del dispositivo en wia
```
Los siguientes elementos no se deben alterar, pues son la dirección del servidor donde se ubica el broker, la trayectoria de almacenamiento de los evenetos y el puerto de servicio:

 ```C
char server[] = "api.wia.io"; // sitio web al que se enlaza
char path[] = "/v1/events"; // trayectoria de los eventos a almacenar
int port = 80; // puerto que atiende el servicio MQTT
```
Se realiza la inicialización de los módulos de servicio WiFi que están incluidos en la librería del encabezado:

 ```C
WiFiClient client;
int status = WL_IDLE_STATUS;
HttpClient httpClient = HttpClient(client, server, port);

StaticJsonDocument<200> jsonBuffer;
JsonObject root = jsonBuffer.to<JsonObject>();
```
Se inicializa el puerto serial para que se tenga una revisión de la información que se envía a la plataforma de Wia y el acceso al punto de red

 ```C
void setup() {
  Serial.begin(115200); // Se habilita el puerto serial para detectar errores
  while (!Serial) {
    ; 
  }
  WiFi.begin(ssid, password);
  Serial.print("Attempting to connect to SSID: ");
  Serial.print(ssid);
  // attempt to connect to WiFi network:
  while (WiFi.status() != WL_CONNECTED) {
    Serial.print(".");
    // Connect to WPA/WPA2 network. Change this line if using open or WEP  network:
    // wait 5 seconds for connection:
    delay(5000);
  }
 ```
Al tener acceso al nodo de red y tener servicio de internet, se genran un mensaje con la dirección IP asignada:

```C
  Serial.print("IP address: ");
  Serial.println(WiFi.localIP());
  Serial.println("Connected"); 
}
```

En lazo se define que el dispositivo envíe cada 10 segundos un dato "data" con una etiqueta "hello-wia"

```C
void loop() {
  root["name"] = "hello-wia"; // nombre del evento a reportar
  root["data"] = 36.85; // valor a entregar
  postToWia(root); // llamado a función que hace la cadena de información con la especificación de JSON
  delay(10000);
}
```
Por último se agrega la función que da el formato adecuado a la cadena de información que requiere el protocolo MQTT y Wia

```C
void postToWia(JsonObject& data) {
  String dataStr = "";
  serializeJson(data, dataStr);
  httpClient.beginRequest();
  httpClient.post(path);
  httpClient.sendHeader("Content-Type", "application/json");
  httpClient.sendHeader("Content-Length", dataStr.length());
  httpClient.sendHeader("Authorization", "Bearer "  + String(device_secret_key));
  httpClient.beginBody();
  httpClient.print(dataStr);
  httpClient.endRequest();
}
```
El código completo se encuentra en la siguiente [liga](https://github.com/etorresr/TC1004B_IoT/blob/master/wia_mqtt.ino)

En Wia aparecerá la siguiente ventana después de que se descargue el programa en el ESP8266 y se haya tenido enlace con el punto de red

![wia13](https://user-images.githubusercontent.com/49214324/91629583-dcaad600-e98f-11ea-8206-09c42561fef8.PNG) 

Al seleccionar la pestaña de "Events", se tendrá una descripción de los datos transmitidos al broker con información detallada de fecha, hora, dispositivo que envía la información, etc.

![wia14](https://user-images.githubusercontent.com/49214324/91629585-dcaad600-e98f-11ea-8796-c8a62c9bdedb.PNG)

Al seleccionar la pestaña "Overview" se podrá colocar un "Widget" al hacer click en la opción y navegar en las diferentes opciones disponibles

![wia15](https://user-images.githubusercontent.com/49214324/91629586-dd436c80-e98f-11ea-98db-c48dd760002b.PNG)

En este primer ejemplo, se seleccionará una gráfica de tiempo real que deplegara el valor que estamos enviando desde el esp8266

![wia16](https://user-images.githubusercontent.com/49214324/91629588-dd436c80-e98f-11ea-8759-b0c643578ac6.PNG)

El resultado final se muestra en la siguiente imagen. Recuerde que se pidió mostrar en tiempo real los valores de lectura de la última hora. En la pestaña de eventos se podrá mostrar todos los dtaos leidos desde que su dispositivo comenzó a enviar información a la plataforma

![wia17](https://user-images.githubusercontent.com/49214324/91629582-dc123f80-e98f-11ea-8d5e-e3cbffb243b5.PNG)