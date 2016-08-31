************ROUTER************

Un router es un dispositivo que proporciona conectividad a nivel de red o nivel tres en el modelo OSI. Su función principal consiste en enviar o encaminar paquetes de datos de una red a otra, es decir, interconectar subredes.

Se entendiendo por subred como un conjunto de máquinas IP que se pueden comunicar sin la intervención de un encaminador (mediante puentes de red), y que por tanto tienen prefijos de red distintos.

******Funcionamiento******

El funcionamiento básico de un enrutador, consiste en enviar los paquetes de red por el camino o ruta más adecuada en cada momento. Para ello almacena los paquetes recibidos y procesa la información de origen y destino que poseen. Con arreglo a esta información reenvía los paquetes a otro encaminador o bien al anfitrión final, en una actividad que se denomina 'encaminamiento'. Cada encaminador se encarga de decidir el siguiente salto en función de su tabla de reenvío o tabla de encaminamiento, la cual se genera mediante protocolos que deciden cuál es el camino más adecuado o corto, como protocolos basado en el algoritmo de Dijkstra.

Por ser los elementos que forman la capa de red, tienen que encargarse de cumplir las dos tareas principales asignadas a la misma:

Reenvío de paquetes: cuando un paquete llega al enlace de entrada de un encaminador, éste tiene que pasar el paquete al enlace de salida apropiado. Una característica importante de los encaminadores es que no difunden tráfico difusivo.

Encaminamiento de paquetes : mediante el uso de algoritmos de encaminamiento tiene que ser capaz de determinar la ruta que deben seguir los paquetes a medida que fluyen de un emisor a un receptor.

Reenvío consiste en tomar un paquete en la entrada y enviarlo por la salida que indica la tabla, mientras que por encaminamiento se entiende el proceso de hacer esa tabla.

![](https://www.google.com.mx/imgres?imgurl=http%3A%2F%2Fwww.redes.org%2Fblog%2Fwp-content%2Fuploads%2F2015%2F03%2Frouter.jpg&imgrefurl=http%3A%2F%2Fwww.redes.org%2Fblog%2Fcual-es-la-diferencia-entre-un-switch-un-hub-y-un-router%2F&docid=OOWqmbCE5jPFyM&tbnid=ttZRnmg3HJSS6M%3A&w=4415&h=3462&bih=667&biw=1366&ved=0ahUKEwiJ9Zfw--vOAhVE72MKHVBlDkkQMwhMKAIwAg&iact=mrc&uact=8)


![](https://www.google.com.mx/imgres?imgurl=http%3A%2F%2Fwww.adslzone.net%2Fcontent%2Fuploads%2F2013%2F12%2Frouter-192.168.0.1.jpg&imgrefurl=http%3A%2F%2Fwww.adslzone.net%2F192-168-1-1.html&docid=Q68HSyWKaLYI2M&tbnid=riekMPWwkYxvKM%3A&w=640&h=353&bih=667&biw=1366&ved=0ahUKEwiJ9Zfw--vOAhVE72MKHVBlDkkQMwhPKAUwBQ&iact=mrc&uact=8)