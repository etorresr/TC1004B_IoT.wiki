# Comunicación
El ESP32 permite la conexión con nodos WiFi a 2.4GHz y 5GHz. Por lo tanto mostraremos 2 programas que se pueden emplear para la transmisión de información. Uno en el que usamos una red a través de **SSID** y contraseña (WiFi 2.4GHz, comúnmente) y otro donde se tiene una autentificación a la red a través de **WPA2** (WiFi 5GHz, comúnmente).

## MQTT y ESP32
Comenzaremos a analizar sólo la conexión a WiFi y un broker genérico para las primeras pruebas de comunicación. Tomaremos las librerías:
```c
#include <WiFi.h>
#include <PubSubClient.h>
```
que nos permiten enlazar a nuestro SSID y a paho como broker. Enseguida damos los datos de la red y el broker a conectar.
```c
const char* ssid = "nombre_red";
const char* password = "contraseña";
const char* mqtt_server = "broker.mqttdashboard.com";

```
En setup enviamos el puerto que nos dará servicio y llamamos a la funsión _setup_wifi_ para terminar los pasos de la configuración. Habilitamos el UART a 115200 para que podamos ver en el monitor o terminal serial del IDE de Arduino, el avance del proceso de conexión y los posibles errores que surjan. En la función _loop_ especificamos que tópico y elemento vamos a enviar. Puede ser una cadena de caracteres (como en el código mostrado abajo) o un número. Recuerde que la librería que empleamos convierte todo dato enviado en una cadena de caracteres.
```c
client.loop();  
  // for publish
  randNumber = random(10, 20);
  client.publish("baz/velocidad", "hola mundo");
```
## SSID
Las librerías que se van a ocupar para la comunicación con Firebase, son las siguientes:
```c
#include <WiFi.h>
#include <PubSubClient.h>
#include <Firebase_ESP_Client.h>
#include <addons/TokenHelper.h>
```
Debe agregarlas como se menciona en la sección inicial de la configuración del ESP32. Enseguida se envían el SSID y contraseña de la red a emplear, así como las llaves que se generan en el servicio web solicitado en Firebase para la base de datos en tiempo real.

```c
const char* ssid = "nombre_red";
const char* password = "contraseña";

#define API_KEY "A----U"
#define DATABASE_URL "https://esp32---.firebaseio.com"
```
Se generan algunas cadenas de configuración para enviarse en el método definido en la libreria Firebase_ESP_Client.h y en la función _setup_ se configura el puerto UART a 115200 y se inicializa la gestión del WiFi. Para ello se tiene la función _setup_wifi_ que mostrará el proceso de conexión a la red a través de la terminal o monitor serial del IDE de Arduino. La función _loop_ se encargará de enviar datos al proyecto de firebase cada 1.5 segundos de acuerdo a la siguiente expresión
```c
if (Firebase.ready() && signupOK && (millis() - sendDataPrevMillis > 15000 || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();
   // Write an Int number on the database path test/int
    if (Firebase.RTDB.setInt(&fbdo, "test/int", count)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
    count++;
```
Como se observa, se publica en la base de datos bajo el tópico test y en el elemento int un dato entero, como se observa en la figura 1

![f8](https://user-images.githubusercontent.com/49214324/225402627-ea380f39-02ec-4d4a-b7e7-75d6b17e92dc.png)

_Figura 1: Publicación de dato enviado desde el ESP32 hacia Firebase_

El código completo se encuentra en la sección de códigos con el nombre de **ESP32_SSID**

## WPA2 
Las librerías que se van a ocupar para la comunicación con Firebase, son las siguientes:
```c
#include <esp_wpa2.h>
#include <WiFi.h>
#include <Firebase_ESP_Client.h>
#include <addons/TokenHelper.h>
#include "Arduino.h"
#include "addons/RTDBHelper.h"
```
Debe agregarlas como se menciona en la sección inicial de la configuración del ESP32. Enseguida se envían el SSID de la red a emplear, la identificación del usuario, así como las llaves que se generan en el servicio web solicitado en Firebase para la base de datos en tiempo real.
```c
const char* ssid = "Tec";
#define EAP_IDENTITY "etorresr@tec.mx"
#define EAP_PASSWORD "S....$"

#define API_KEY "A----A"
#define DATABASE_URL "https://esp32---rtdb.firebaseio.com/"
```
Al igual que con el método con SSID se agrega en la función _setup_ la configuración de UART a 115200 para mostrar el proceso de comunicacoión con la red y ayudar a identificar posibles fallas en el enlace o la comunicación con el proyecto en Firebase. Al terminar la conexión se emplea el mismo método para escribir un valor en la base de datos siguiendo la misma lógica dentro de la función _loop_
```c
 if (Firebase.ready() && signupOK && (millis() - sendDataPrevMillis > 15000 || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();
   // Write an Int number on the database path test/int
    if (Firebase.RTDB.setInt(&fbdo, "test/int", count)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
    count++;
```
El código completo se encuentra en la sección de códigos con el nombre de **ESP32_WPA**