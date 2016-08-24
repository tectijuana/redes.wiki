# TCP/IP
Es un conjunto de protocolos de comunicaciones que prepara y envía paquetes de información por la red
utilizando los protocolos TCP e IP.
Desarrollada en 1970 bajo contrato por el departamento de defensa de los Estados Unidos.
Tiene como objetivos el dividir mensajes en paquetes los cuales son enviados a través de un sistema de direcciones enrutados por la red.

TCP/IP utiliza un modelo de comunicaciones del tipo cliente/servidor en el cual cada computadora
(el cliente) hace un pedido de un servicio a otra computadora (servidor) pueden ser una dirección,
una descarga, etc.

![Proceso TCP/IP](http://www.billslater.com/internet/how_tcp-ip_works_.jpg)
Es un modelo que consta de cuatro capas: acceso a red, internet, transporte y aplicación

##### Capas
###### Acceso a red
Especifica la forma en que los datos se enrutan sin imporar el tipo de red.
Contiene las especificaciones relacionadas a la transmision de datos por una red fisica a traves de cualquier medio.
trata los temas de enrutamiento de datos, sincronizacion, formato de datos, conversion de señal y deteccion de errores.

###### Internet
Se define el datagrama y administra las direcciones IP.
Permite su enrutamiento a traves de equipos remotos asi como su fragmentacion y ensamblaje.
En esta capa se encuentran 5 protocolos:
-IP
-ARP
-ICM
-RAMP
-IGM

###### Transporte
Brinda los datos de enrutamiento junto con los mecanismos que permiten conocer el estado de transmision
Aqui se emplean los protocolos TCP y UDP para la deteccion de errores.
Esta capa permite que haya comunicacion entre las aplicaciones de los equipos remotos, esto se logra mediante el uso de los puertos (identificadores de aplicaciones y servicios para evitar redundancias).

###### Aplicación
Incorpora las aplicaciones de red estandar
Esta es la capa superior del protocolo TCP/IP. Contiene las aplicaciones de red que permiten la comunicacion mediante las capas anteriores. La mayoria de las aplicaciones de esta capa son servicios de red o aplicaciones para el usuario que proporcionan la interfaz con el sistema operativo.
Pueden ser servicios de administrasiion de archivos, de transferencai, de conexion de red, de conexion remota y 