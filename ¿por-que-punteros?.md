Sabemos que la memoria está dividida en tres secciones. Code section, stack, heap. 

El programa puede acceder a dos otra zona de código, o stack, de forma directa. 

El main, situado en code section, no puede acceder a heap. Para poder acceder, por ejemplo: 
tenemos un puntero, almancenado en stack que puede acceder a una parte de la memoria heap. 
Es decir, el programa tiene el puntero, el puntero esta en la stack, que acceder al heap. 

Para poder acceder al heap, la manera es a través de punteros indirectamente. 

Otra razón de los punteros es: 
Tenemos un file en el HDD. El programa puede acceder directamente al file? no, necesita la ayuda de un puntero. 

Por otro lado, si tenemos un acceso a network conexión, usamos punteros again. 
Es decir, el PC, la impresora, ect.. el program accede a ellos a través de punteros. 
Entonces los punteros, se usan para acceder a direcciones y coger los datos. 

El program solo puede acceder a code section y a stack. El resto de cosas es con punteros.  

En Java no tienes punteros, y no puedes acceder a los dispositivos. 

Con Java no puedes acceder a todo. No es posible usar Java y Csharp para programación de sistemas. 
Pero C/C++ tiene acceso a todos los dispositivos. puede usarlo para programación de sistema, puede usarlo para desarrollo en sistema operativo, y en device drivers. LA unica razón es que tenemos punteros. 