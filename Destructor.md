Para explicar el destructor se realiza el siguiente ejemplo. 

Se tiene un puntero de tipo Test, que apunta a un objeto Test en heap memory. Aquí se lanza el constructor. 
Cuando se usa delete puntero, el objeto se destuye, no tenemos memory leak, y se lanza en destructor. 

***
El destructor se usa para deslocalizar recursos. 
Para releasing resources. Ej: heap memory, network connection. 

Por ejemplo: 

Cuando se lanza el constructor de una clase: 

En un clase se pude tener como datos y array en heap con puntero desde stack. 
Abrir un fichero my.txt.   

y cunado se realiza la destrucción del un objeto tenemos: 
delete array de heap. 
cerrar fichero con close. 

Podemos tener multiples constructores, Pero NOOOOO se puede tener multiples desctructores. No puede haber sobrecarga en destructores, ONLY ONE DESTRUCTOR.  