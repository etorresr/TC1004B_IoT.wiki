# Elementos básicos
Se debe accesar a la página de firebase.google.com e identificarse como usuario, como se muestra en la figura 1 con la etiqueta 1

![f0](https://user-images.githubusercontent.com/49214324/225380456-d36d3394-c8ed-465a-bb1e-7eee83f9551d.png)

_Figura 1: Pantalla inicial de Firebase_

Enseguida de identificarse como usuario, se accesa a consola a través de la etiqueta 2 de la figura 1

Ya dentro de la consola de firebase apareceran los proyectos que se tienen disponibles y la opción de crear uno nuevo como se muestra en la figura 2

![f1](https://user-images.githubusercontent.com/49214324/225381759-98e24f1b-edb8-4eb3-b44f-6ced88243dd1.png)

_Figura 2: Consola de proyectos dentro de Firebase_

Para crear un proyecto nuevo, se debe dar click en el boton "agregar proyecto" y seguir los pasos que se indican, como muestra la figura 3

![f2](https://user-images.githubusercontent.com/49214324/225384780-333e44e7-8448-48c5-93f6-2d9886a71c46.png)

_Figura 3: Creación de un proyecto nuevo en Firebase_

Ahora vamos a crear un servicio web para poder enviar datos en tiempo real en el proyecto que se acaba de iniciar. Para ello daremos click en el botón que muestra la flecha roja de la figura 4. En seguida nos pedirá asignar un nombre al servicio. Es libre de llamar a este servicio a su conveniencia, pero se sugiere que corresponda al tipo que se va a asociar.

![f3](https://user-images.githubusercontent.com/49214324/225386714-e514f0b1-5389-405e-b31e-de76b20f268b.png)

_Figura 4: Creación de un servicio en un proyecto_

Al finalizar de configurar el servicio, nos entregará llaves de acceso para el servicio de almacenamiento y comunicación, como se muestra en la figura 5

![f4](https://user-images.githubusercontent.com/49214324/225387080-03dc4818-4430-4c56-a0e2-a85b68770fbe.png)

_Figura 5: Generación de llaves para el acceso a servicio_

Para definir que clientes pueden tener acceso a la base de datos y como se identifican, debemos presionar el boton de autenticación (etiqueta 1 de la figura 6) y entrar a las opciones del sistema. Para este ejercicio, vamos a permitir clientes anónimos y para ello vamos a habilitar los elementos que aparecen en la figura 7. Por último debemos crear una base de datos en tiempo real a través de la opción indicada como 2 en la figura 6. Esto va a permitir que cualquier cliente con las llaves de acceso escriba y lea datos, mientras Firebase agrega una "timestamp" a cada solicitud, como muestra la figura 8

![f5](https://user-images.githubusercontent.com/49214324/225389077-b2c2b8d0-5f8d-4165-8283-cedaa151b7d7.png)

_Figura 6: Definición de clientes y reglas de lectura y escritura_

![f6](https://user-images.githubusercontent.com/49214324/225389232-36237a6a-2969-4189-a2e7-a16bc33e192e.png)

_Figura 7: Configuración de cliente anónimo_

![f7](https://user-images.githubusercontent.com/49214324/225390639-79436273-1abf-446e-8e30-9b4abae3eb8d.png)

_Figura 8: Creación de base de datos en tiempo real y definición de reglas de escritura y lectura_

Ahora es necesario configurar la forma en la que enviamos datos desde el ESP32 hacia la base de datos en tiempo real. Estos elementos están contenidos en la sección [ESP32 y Firebase](https://github.com/etorresr/TC1004B_IoT/wiki/ESP32-y-Firebase)
