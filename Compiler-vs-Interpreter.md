El lenguaje compalido e interpretado tienen las siguientes características: 

1. Chequea errores.
2. Convierte a lenguaje máquina.
3. Ejecutas el programa, es decir, el programa se encuentra el memoria principal y la CPU lo ejecuta. 

Es posible que el código contenga errores. El compilador o el interprete chequea el código que no tiene ningún error. Si este no contiene errores entonces lo convierte a lenguaje máquina. Luego, el compilador o interprete tiene dos trabajos: 

1. chequear errores. 
2. convertir a lenguaje máquina. 


Por ejemplo, un first.cpp es compilado, y un Javascript es interpretado. 


EL compilador, compila, es decir, convierte a lenguaje máquina. De manera que si el programa está formado por funciones, estás piezas de código se convierten a lenguaje máquina. 
Por otro lado, tenemos el fichero.cpp que compilado genera un ejecutable, first.exe.

Se tiene guardado el first.cpp en el HDD , se ejecuta en memoria principal con la CPU, chequea que no hay errores, convierte a lenguaje máquina y genera un ejecutable que .exe que se guarda en HDD.

Si que quiere ejecutar el .exe, ya no se necesita el compilador. Este ya ha hecho su trabajo, que es chequear errores y convertir a lenguaje máquina. Por ejemplo, si quieres realizar cambios en el ejecutable, se necesita el compilador, se reprograma y se recompila para generar un nuevo ejecutable. 


Un interpreta para Javascript, tiene un .js en el HDD. Por otro lado, también se tiene una llamada al Chrome.cmp en tu HDD. Este chrome.exe es un browser de javascriot que corre en el interior del buscador, no puede correr independiente. 
¿Cómo el chrome trabaja  como un interprete de Javascript?

Lo primero de todo se ejecuta el código. No realiza una conversión a lenguaje máquina con C++. Chrome corre y puede abrir el archivo de JavaScript. Una vez que chrome abre el archivo ejecutará el código. ¿pero cómo? chromebook es un interprete para JavaScript. 

Lo primero, el archivo chrome.cmp en el HDD se corre en memoria principal. Este encuentra el .js y lo ejecuta en memoria principal linea a linea. Después de la traducción lo convierte a lenguaje máquina. También lo conseguirá ejecutar, el chrome ejecutará como un programa C++ sin compilador. Chrome interpreta el JavaScript y lo ejecutará. 
Este no traduce todo el código a lenguaje máquina, este lo que hace es traducir la primera linea y ejecuta, segunda linea y ejecuta... es decir, linea a linea traducción y linea a linea ejecucción. El interprete no creo un .exe como en C++. 
Otra diferencia es que el compilado no ejecuta, traduce a lenguaje máquina, en cambio el interprete traduce y también ejecuta. 

La tercera diferencia, es que el compilador traduce solo una vez. En cambio el chrome n times se ejecuta , n times traduce. 

La cuarta diferencia, en un compilador, si tienes un error no compila. El interprete si tiene un error, se ejecuta, el interprete no para, porque este convierte y ejecuta.. 

¿Cual es más rápido?
el compilador es mucho más rápido, porque es independiente. El interprete es más lento porque usa el chrome.cmp para ejecutar el .js. 

Por ejemplo, en Java se tiene un compilador, que verefica que el código no tiene errores. Y el JVM es un interprete que traduce el codigo de byte a lenguaje máquina. Es decir, exísten tres actividades: chequear los errores, convertir a lenguaje máquin y ejecutarlo. 
Lo bueno de traducir a lenguaje de bytes es que consigues la independencia con otros lenguajes. 

Compilador: C++
Inteprete: JavaScript. 
Híbrido: Java. 
