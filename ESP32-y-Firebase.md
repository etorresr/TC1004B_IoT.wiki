# Comunicación
El ESP32 permite la conexión con nodos WiFi a 2.4GHz y 5GHz. Por lo tanto mostraremos 2 programas que se pueden emplear para la transmisión de información. Uno en el que usamos una red a través de **SSID** y contraseña (WiFi 2.4GHz, comúnmente) y otro donde se tiene una autentificación a la red a través de **WPA2** (WiFi 5GHz, comúnmente).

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
Se generan algunas cadenas de configuración para enviarse en el método definido en la libreria Firebase_ESP_Client.h y en la función _setup_ se configura el puerto UART a 115200 y se inicializa la gestión del WiFi. Para ello se tiene la función _setup_wifi_
## WPA2 