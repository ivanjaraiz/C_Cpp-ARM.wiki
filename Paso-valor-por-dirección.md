Pasar valor por dirección. Usamos punteros. 

En la función, creamos un array configurable en heap memory. Esto significa que necesitamos un puntero para no perderlo. 
por otro lado, devolvermos la dirección del puntero, que es la dirección del array. 
Y esta la cogemos con otro puntero ya en main. Desde donde se apunta. 

Lo que mas me ha quedamo es que el puntero ya sabe que es un array lo que esta sujetando y no es un solo elemento. Quiero decir, podemos usar p[i] siendo un int *p;

Otro cosas que me cuesta entender es , int *q=fun(5); Se tiene como parámetro de entrada un entero y se devuelve un puntero.
Implicitamente tenemos una array creao en heap memory y se devulve la dirección del array.  
