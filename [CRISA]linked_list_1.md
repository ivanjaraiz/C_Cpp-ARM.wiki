En un array el tamaño es fijo, es decir, se necesita saber el tamaño y no se puede aumentar o disminuir ese tamaño. 
Esto es un problema. Por ejemplo, si quiero almacenar un conjunto de elementos se puede crear un tamaño de array particular. 
Pero si no se sabe cuantos elementos vas a almacenar en tiempo de ejecucción, no sabes el tamaño del array. Normalmente esto se traduce en que el array es insuficiente o es excesivo. 

PROBLEMA DE ARRAY: 

Por ejemplo, si creo un array de 10 elementos, no puede almacenar más de 10 elementos. Si en tiempo de ejecucción tengo mas de 10 elementos no puedo almacenarlos. Y si se tiene 2 o 3 elementos, sobras espacios del array. 

Se programa aplicación para lo usuarios. Los usuarios deciden cuantos elementos necesitan. El compilación necesitamos dar el tamaño de array,este es el problema. 

DIFERENCIAS ENTRE ARRAY Y LINKED LIST. 

Crear un array en stack es: 

int A[5];

Crear un array en heap es: 

int *p= new int[5];  // se crea en runtime. 

En stack, el array tiene los elementos contiguos. Es como un banco de capacidad 5. Solo se decide el tamaño que quieres, y la capacidad es fija. 

Con lista, podemos crear un tamaño configurable en tiempo de ejecucción. 
En lista enlazada tenemos un puntero, first, que apunta al primer elemento de la lista y tiene asociado un puntero contiguo en heap.
Si tenemos un segundo elemento, el puntero contiguo al primer elemento apunta al segundo elemento que tendrá otro puntero contiguo y así.. con los demás nodos. 

¿Como es eliminar un nodo de la lista?
Es jugar con los punteros. Es sencillo insertar un nodo entre nodos. Es una estructura es mucho mas flexible que un array. 
puedes: 

Aumentar/disminuir tamaño en tiempo de ejecución. 

insertar/eliminar elementos fácilmente. 