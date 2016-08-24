#Administración de expresiones de regla de proxy
Puede administrar las expresiones de regla de proxy para que las acciones de proxy sean más granulares en términos de ámbito. Las expresiones de regla de proxy son configuraciones asignadas a un host virtual de proxy.
###Acerca de esta tarea
Una expresión de regla de proxy consta de operandos y operadores definidos por un administrador. Cuando una expresión se evalúa como verdadera (true), se aplican las reglas de acción de proxy asociadas con esa expresión de regla de proxy.

###Siga estos pasos para crear una expresión de regla de proxy nueva o para administrar una expresión de regla de proxy existente.

##Procedimiento
1.	En la consola administrativa, seleccione Servidores > Tipos de servidor > Servidores proxy de WebSphere >nombre_servidor_proxy > Configuración del host virtual de proxy > Expresiones de regla de proxy.
2.	Pulse Nuevo para crear una nueva expresión de regla de proxy. Para administrar una expresión de regla de proxy existente, pulse nombre_expresión_regla.
3.	Especifique el nombre de la expresión de regla.
4.	Pulse Creador de subexpresiones para añadir una expresión. También puede crear la expresión entrando la expresión manualmente. El Creador de subexpresiones sólo está diseñado para generar un subconjunto de las opciones disponibles al crear una expresión. Por ejemplo, el Creador de subexpresiones no permite el uso de paréntesis en una expresión. Si es necesaria una expresión compleja, escriba la expresión en el campo, en lugar de utilizar el Creador de subexpresiones. Para obtener algunos ejemplos de expresiones válidas, consulte Expresiones de regla de proxy. Para utilizar el Creador de subexpresiones para crear la expresión, repita estos pasos para cada subexpresión que desee crear.

 a.	En el menú Operador lógico, elija un operador lógico. Si es la primera subexpresión de este campo, el operador    lógico se eliminará cuando se genere.

 b.	En el menú Seleccionar operando, elija un operando.

 c.	En el menú Operador, elija un operador.

 d.	En el menú Seleccionar <nombre_operando>, elija el nombre del operando que se debe utilizar. El nombre y las selecciones disponibles para este menú dependen del operando especificado en el paso b. Por ejemplo, si ha seleccionadocell en el paso b, el nombre de este menú seleccionará cell y el menú listará las células disponibles como opciones de menú.

 e.	Pulse Generar subexpresiones para añadir la nueva expresión a la lista de subexpresiones.

 f.	Pulse Aceptar.

5.	Habilite una acción de proxy para la expresión de regla de proxy. Puede habilitar varias acciones de proxy. Todas las acciones de proxy habilitadas se realizarán cuando esta expresión de regla de proxy se evalúe como cierta (true).
6.	Opcional: Si una acción de proxy tiene que modificarse, seleccione esa acción de proxy y pulse Editar.
7.	Opcional: Suba o baje la acción de proxy en la lista para cambiar el orden en el que las acciones de proxy se realizarán. Si la secuencia en la que se realizan las acciones de proxy es importante para las reglas especificadas, asegúrese de que el orden de las acciones de proxy de la lista se corresponda con el orden en el que se deben realizar.
8.	Pulse Aceptar.


Referencias: https://www.ibm.com/support/knowledgecenter/es/SSAW57_8.5.5/com.ibm.websphere.nd.doc/ae/tjpx_rulexp.html
