FTP significa protocolo de transferencia de Archivos o por sus siglas en inglés File Transfer Protocol y sirve como su nombre lo dice para transferencia de archivos, el puerto 21 podríamos decir que es un "canal" de comunicación por medio del cual se envia la información, el FTP también utiliza el puerto 20, hasta donde yo se estos puertos se encuentran abiertos, y pues generalmente hay páginas en internet donde descargar archivos por ftp, seguramente no te has dado cuenta, pero así es, y pues déjalos así como están ya que si te sirve tenerlos abiertos, claro es importante mencionar la que debes de ser cuidadoso cuando descargues algo de internet.

Puerto 21: 
El servicio FTP es un servicio TCP no muy corriente por su funcionamiento ya que utiliza DOS puertos TCP para realizar su trabajo

cliente <----------Intercambio de comandos + Autenticación------------>Servidor 

Modo ACTIVO:

En el modo Activo el cliente se conecta al servidor usando un puerto no privilegiado (el primero que esté libre mayor de 1024, llamémoslo N) al puerto 21 del servidor. Inmediatamente el cliente comienza a escuchar en el puerto N+1 y le dice al servidor “conecta tu puerto 20  a mi puerto N+1”.

Cliente(Puerto N)>--------Conecta tu puerto 20 a mi Puerto N+1--------->Servidor (Puerto 21)
Cliente(Puerto N+1)<--------Conecta tu puerto 20 a mi Puerto N+1---------<Servidor (Puerto 20)

Modo PASIVO:

En el modo Pasivo el cliente se conecta al servidor usando un puerto no privilegiado (el primero que esté libre mayor de 1024, llamémoslo N) al puerto 21 del servidor. Entonces el cliente le indica “quiero trabajar en Modo PASIVO” (comando pass o pasv), el cliente se conecta desde su puerto N+1 al puerto 20 del servidor. 

Cliente(Puerto N)>>>>>>>>Quiere usar el modo Pasivo >>>>>>Servidor(Puerto21)
Cliente(Puerto N+1)>>>>>>Quiere usar el modo pasivo >>>>> Servidor (Puerto 20)

https://www.google.com.mx/url?sa=t&rct=j&q=&esrc=s&source=web&cd=4&cad=rja&uact=8&ved=0ahUKEwiCirSyotnOAhUG8mMKHe2BD6sQFgg2MAM&url=http%3A%2F%2Fblyx.com%2Fpublic%2Fdocs%2FFuncionamiento%2520del%2520FTP-ActivoPasivo.rtf&usg=AFQjCNE0WLegBU2Z9Ier8TyWjj5i3od8Cg&sig2=i8ip990IcjEi5Cg5G-0FZg&bvm=bv.129759880,d.cGc