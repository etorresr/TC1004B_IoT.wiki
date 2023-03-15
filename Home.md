### TC1004B_IoT wiki!
Después de descargar Arduino IDE, se debe agregar a la lista de dispositivos a través de Archivo-->Preferencias. En la línea que menciona "Administrador de dispositivos adicionales" se debe agregar la siguiente URLpara agregar el ESP8266 : http://arduino.esp8266.com/stable/package_esp8266com_index.json o la siguiente URL para agregar el ESP32: https://dl.espressif.com/dl/package_esp32_index.json

![Screen Shot 2020-08-28 at 0 56 58](https://user-images.githubusercontent.com/49214324/91526591-9e4ae380-e8c9-11ea-8397-537092c3b3ad.png)

Es importante ubicar en el menú del IDE de Arduino "Sketch". Ahí encontraremos la herramienta para agregar librerías desde el entorno de IDE o bien a través de un archivo .ZIP

![Screen Shot 2020-08-28 at 1 00 11](https://user-images.githubusercontent.com/49214324/91526886-419bf880-e8ca-11ea-819d-4a8ed56f36df.png)

Enseguida se debe de instalar la paquetería asociada al dispositivo a través de "Herramientas-->Dispositivo-->Administrador de dipositivos"

![Screen Shot 2020-08-28 at 1 06 31](https://user-images.githubusercontent.com/49214324/91527194-e3bbe080-e8ca-11ea-8669-54b3b5ef1190.png)

Al seleccionar el administrador se debe escribir el código del dispositivo a instalar y solicitar la instalación

![Screen Shot 2020-08-28 at 1 10 13](https://user-images.githubusercontent.com/49214324/91527379-4ca35880-e8cb-11ea-867a-382effb7f03f.png)

Con estos pasos se podrá empezar a usar el ESP8266 para su programación. Los siguientes elementos del wiki te mostrarán los pasos a seguir

[Wia y su implmentación con el esp8266](https://github.com/etorresr/TC1004B_IoT/wiki/Wia-y-su-implementaci%C3%B3n-con-el-ESP8266)

En el siguiente enlace se muestra la forma en la que se puede hacer una conexión del ESP32 con [Firebase] (https://github.com/etorresr/TC1004B_IoT/wiki/Firebase-configuraci%C3%B3n)