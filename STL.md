En C tu tienes variables basicas, tal vez algunas clases. Creamos objetos para estas clases. 
Es donde aprendemos características de c++. 

Para manejar colecciones de valores, necesitamos data structures. 

Las estructuras de datos son colecciones de datos, y en el rango de datos con un uso eficiente de estos. 
Eficiente en espacio y tiempo. Puedes alamacenar o recoger datos fácil. 

Por ejemplo:  

Se pueden crear arrays de datos. 

int A[10]; // created on stack

int *A= new int[10]; // created on heap

Puedo buscar el máximo numero, avg, ect, encontrar un numero, cuales mayor que x , menor que y ect. 

 EL array es para almacenar una colección de valores. 

Puede reemplazar valores?? si. 

Puedo insertar un valor?, no porque no hay espacio. 

El problema del array esque necesitamos el tamaño. No puedes aumentarlo o disminuirlo. 

El problema de los arrays es que es fijo. 

Es posible que tengas un array de 100 casillas y solo 10 elementos. 

Entonces el problema es que tenemso demasiado espacio, o nos quedamos sin espacio. 

por ejemplo, si inserto un valor en el array! bien! por que son 100 celdas y solo tengo 10 numeros. 

o quiere delete una celda. 

You're client, you're user, y tenemos un array de 10 elementos y quiero mas. El programa crash! y ellos se quejan a mi. 
Pero el requisito es tener máximo 10 numeros en el programa. 

El array no se puede cambiar. No puede incrementar el array, pero puedo crear un array de tamaño grande. 

copio todos los elementos dentro del array gigante. 

Tenemos un puneto que apunta a de 10 y lo cambio al de 100. Esto es posible si lo pongo en uno dinámico. 

es decir, 

int *p= new A[10]

p = new int[100]; // hago esto y deleted array anterior. 