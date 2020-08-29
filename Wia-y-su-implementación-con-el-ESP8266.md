### Primeros pasos en IoT

Vamos a usar un broker para la administración de los datos usando el protocolo MQTT, llamado [Wia](https://dashboard.wia.io/login)
![wia](https://user-images.githubusercontent.com/49214324/91627478-54233a00-e97d-11ea-8033-73c253550e99.PNG)
Al terminar de entrar en la aplicación, después de escribir su usuario y contraseña, aparecerá la siguiente imagen, en donde les mostrará los espacios de trabajo previos desarrollados. Deberan pulsar en crear un nuevo espacio para que puedan usar el broker y visualizar sus datos.
![wia1](https://user-images.githubusercontent.com/49214324/91627651-60f45d80-e97e-11ea-8281-352a7000c531.PNG)

Al comenzar, pedirá el nombre del espacio de trabajo y el tipo de proyecto a realizar. Se recomienda dejar el que aparece en la imagen para el reto de la UF.
![wia2](https://user-images.githubusercontent.com/49214324/91627810-cbf26400-e97f-11ea-84a3-c8372db6e4f6.PNG)

En el siguiente paso, pedirá el tipo de plan de trabajo con el que se usará el proyecto. Usaremos el comunitario que tiene acceso limitado a el número de eventos almacenados por semana. Para mayor información, leer la documentación del proveedor
![wia3](https://user-images.githubusercontent.com/49214324/91627811-cc8afa80-e97f-11ea-96c2-8b326919b545.PNG)

Se abrá concluido la creación del espacio de trabajo cuando aparezca la siguiente ventana
![wia4](https://user-images.githubusercontent.com/49214324/91627812-cc8afa80-e97f-11ea-8e02-63b6b5fca4de.PNG)

En el escritorio de espacios de trabajo aparecerá el que se acaba de crear y le daremos click en "go to space"
![wia5](https://user-images.githubusercontent.com/49214324/91627813-cd239100-e97f-11ea-9abd-5b7b1d4564c6.PNG)

Dentro del espacio de trabajo obtendremos la información que aparece en la imagen siguiente y le daremos click en la opción "Add my first device"
![wia6](https://user-images.githubusercontent.com/49214324/91627814-cd239100-e97f-11ea-952c-ecfd46da5e5e.PNG)

Nos aparecerá la siguiente pantalla y le daremos click en la opción "Add device"
![wia7](https://user-images.githubusercontent.com/49214324/91627815-cdbc2780-e97f-11ea-8dac-5bfd503184e1.PNG)
Es importante mencionar que en el espacio de trabajo se pueden tener más de un dispositivo conectado y enviando información. Se recomienda leer las condiciones de uso para ver las limitaciones de uso en el modo "comunitario"

En la lista de dispositivos apareceren diferentes arquitecturas que son soportadas y documentadas por Wia. Se seleccionará al fabricante Espressif
![wia8](https://user-images.githubusercontent.com/49214324/91627816-ce54be00-e97f-11ea-8e3d-8f5211daface.PNG)

En este ejemplo tomamos el ESP8266
![wia9](https://user-images.githubusercontent.com/49214324/91627817-ce54be00-e97f-11ea-8746-531414f47299.PNG)

Se coloca un nombre al dispositivo para etiquetar los mensajes
![wia10](https://user-images.githubusercontent.com/49214324/91627818-ceed5480-e97f-11ea-8ad4-ce7d0aae9290.PNG)

Al terminar el proceso de configuración, se obtendrá la siguiente pantalla
![wia11](https://user-images.githubusercontent.com/49214324/91627819-ceed5480-e97f-11ea-8338-9d38ee451cf6.PNG)

El entorno mostrará las claves necesarias para garantizar la confiabilidad de los datos que se envían a la plataforma
![wia12](https://user-images.githubusercontent.com/49214324/91628311-09f18700-e984-11ea-8925-d1c76fad2c5c.PNG)

A continuación se muestran los códigos con los que se realiza la transmisión de datos con los sensores desde el ESP8266 al espacio de trabajo que se acaba de crear. 

[IoT c{odigo 1](https://github.com/etorresr/TC1004B_IoT/wiki/IoT-c%C3%B3digo1)