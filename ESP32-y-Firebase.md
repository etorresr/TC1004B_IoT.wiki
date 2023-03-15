# Comunicación
El ESP32 permite la conexión con nodos WiFi a 2.4GHz y 5GHz. Por lo tanto mostraremos 2 programas que se pueden emplear para la transmisión de información. Uno en el que usamos una red a través de **SSID** y contraseña (WiFi 2.4GHz, comúnmente) y otro donde se tiene una autentificación a la red a través de **WPA2** (WiFi 5GHz, comúnmente).

## SSID
Las librerías que se van a ocupar para la comunicación con Firebase, son las siguientes:
```c
#include <WiFi.h>
#include <PubSubClient.h>
#include <Firebase_ESP_Client.h>
#include <addons/TokenHelper.h>
'''
## WPA2 