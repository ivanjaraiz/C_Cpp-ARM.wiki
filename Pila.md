## Concepto de Pila: 

Una pila es una estructura de datos de entrada ordenadas tales que solo se pueden introducir y eliminar por un extremo, llamado cima.  El último dato que metí, es dato que voy a poder sacar. Son estructuras LIFO. 
**El último en entrar es el primero en salir**

Las operaciones usuales en la pila son Insertar y Quitar. La operación Insertar (push) añade un elemento en la cima de la pila y la operación Quitar (pop) elimina o saca un elemento de la pila. 

 Entrada: MAC, Salida: CAM

El dato que se pone en la pila, tiene que tener dos campos: 
* dato: caracter, entero, ect.. 
* puntero: que señala a la posición de abajo de la pila. 

Como es el primer elemento que entra, el putero señala a NULL. 

Añadimos un nuevo elemento a la pila. El primer campo es dato: flotante, entero, ect.. 
Y luego tienes el puntero a siguiente, que apunta hacia otra estructura, o se puede llamar NODO. 

Añades otro dato, que tiene un dato y un puntero que apunta al nodo que está debajo suyo. 

Lo que tenemos que hacer es crear nodos: 
Un nodo es una estructura, 
  struct Nodo{
   int dato;
   Nodo *siguiente;
 };

- Siguiente: agregar nodos a pila.
- Código C++. 
- Quitar elemento de la pila, ejemplos y código. 





 






