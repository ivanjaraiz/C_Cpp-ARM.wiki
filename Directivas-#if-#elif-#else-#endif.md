## Directivas #if #elif #else #endif

C++ ofrece la posibilidad de compilación condicional mediante la inclusión de ciertas directivas que controlan el comportamiento del **PREPROCESADOR** , de forma que se puede ignorar o compilar líneas de código en función de ciertas condiciones que son evaluadas durante el preproceso.  


Una de las preguntas que he visto sobre es el preprocesado es: 
¿Qué preprocesador multiplataforma define?
(_WIN32_ o _WIN32_ o WIN32)

A menudo veo __WIN32, WIN32 o __WIN32__. Supongo que esto depende del preprocesador utilizado (ya sea uno de Visual Studio, o gcc, etc.).

¿Tengo que verificar primero el sistema operativo y luego el compilador utilizado? Estamos usando aquí G ++ 4.4.x, Visual Studio 2008 y Xcode (que supongo que es un gcc nuevamente) y ATM que estamos usando solo __WIN32__, __APPLE__ y __LINUX__.

Depende de lo que intentes hacer. Puede verificar el compilador si su programa quiere hacer uso de algunas funciones específicas (por ejemplo, de la cadena de herramientas gcc). Puede verificar el sistema operativo (_WINDOWS, __unix__) si desea utilizar algunas funciones específicas del sistema operativo (independientemente del compilador, por ejemplo CreateProcess en Windows y fork en unix).

Debe verificar la documentación de cada compilador para poder detectar las diferencias al compilar. Recuerdo que la cadena de herramientas gnu (gcc) tiene algunas funciones en la biblioteca C (libc) que no están en otras cadenas de herramientas (como Visual C, por ejemplo). De esta manera, si desea utilizar esas funciones fuera de los productos básicos, debe detectar que está utilizando GCC, por lo que el código que debe usar sería el siguiente:

Una de las respuestas de aparecen directamente los mácros para detectar dependiendo del sistema operativo. 


* fuentes: 

https://www.zator.com/Cpp/E4_9_10d.htm

* sobre los paramatros de entrada que se ponen las condiciones de las directivas if.. 

https://stackoverflow.com/questions/2989810/which-cross-platform-preprocessor-defines-win32-or-win32-or-win32

