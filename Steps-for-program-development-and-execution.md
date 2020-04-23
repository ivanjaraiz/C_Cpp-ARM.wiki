Lo pasos para desarrollar un programa y ejecutarlo son los siguientes: 

1. Editing. 
2. Compiling. 
3. Linking Library. 
4. Loading. 
5. Execution. 

Para realizar todos esto pasos, se utiliza el IDE (Integrated Development Environment). Es decir, todos los pasos en un único lugar. En el IDE tu puedes utilizar cualquier lenguaje. Sea C,C++, Java.. Para cada lenguaje existe un IDE, pero existen algunos IDE donde se pueden usar todos los lenguajes de programación. 

Por ejemplo, 
* turbo C++ es un IDE para trabajar con C/C++. (Linux, GCC)
* Devcpp es un IDE para programar en C++ o C. (Windows) 
* Xcode (Mac)
* codeblocks
* Eclipse
* Visual studio

Dependiendo del vendedor de software se proporciona uno u otro software. Es posible que al instalar el IDE no venga integrado el compilador, en ese caso, se instala por separado. 


Cuando tiene instalado el IDE, se crea un fichero .cpp para C++ y se escribe el programa y se guarda. Este se almacena en el HDD. 

Una vez compilado el programa se genera un fichero.exe, dependiendo si el S.O. en windows. El fichero.exe en lenguaje máquina está almacenado en el HDD. Todo esto es si no tienes ningún error. Si tienes errores, entonces el IDE te dará errores y se tiene que eliminar para conseguir el .exe. 
***
Linking of library

Dentro de la librerias,h o hpp,se tiene código preparado para usar. Esta librería tiene lenguaje máquina disponible para usar. 

Por ejemplo, cout , que se utiliza para imprimir en pantalla está disponible en la librería iostream. 

Entonces si en tu código usas recursos de la librerías están se copiarán en tu .exe. Este sería el proceso de linkado de las librerías en el programa. 

1. usar recursos de librerias.
2. linked coge el lenguaje máquina de lo que estás usando y te lo integra en el .exe que generas en tu archivo. 

Cuando tiene hecha la compilación y el linkado , el .exe generado esta almacenado en el HDD. 

***
Loading

Ejecutamos el .exe y se corre el programa en memoria principal. La memoría principal se divide en tres parte lógicas: 

1. Sección de código. 
2. Heap. 
3. Stack. 

el programa en lenguaje máquina corre en la sección de código. El .exe se copia a memoria principal y se ejecuta por la CPU. Entonces, el cargar el fichero desde HDD a memoria principal es Loading!!

El sistema operativo se encarga de traer el archivo desde HDD a main memory. Justo después la CPU ejecuta el programa que corre en memoria principal. 

EL sistema operativo, que está corriendo en memoria, se encarga de posicionar el binario en memoria y correrlo y la CPU se encarga de ejecutarlo. 

***
Ejecucción

El codigo está formado por datos e instrucciones. 
La variables corren en la stack, es decir, la memoria stack es para creación de variables y la sección de codigo para el programa en si mismo. Luego, la heap es la memoria dinámica deslocalizada. 
