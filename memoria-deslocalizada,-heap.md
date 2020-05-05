Aqui tenemos arrays de cualquiet tipo de datos, char, float.. ect. 

Vamos a diferenciar cuando la memoria es heap y cuando es stack.

int A[]={}; este se crea en la stack.

int *p;
p=new int[5]; // esto crea el array en el heap. 
int *p= new int[5];
 
En heap la memoria se debe deslocalizar, ESTO ES MUY IMPORTANTE. En el stack no es así. 
es decir, se usa: 
delete []p;

Si pones el puntero a NULL, y haces no haces delete!! ojo, la memoria se queda .Si no la deslocalizas tenemos los 
memory leak problem. No tenemos puntero apuntando al heap,pero tp esta liberada la memoria. 

Puedes acceder al stack así: 
A[2]=15
y si es el p: 
p[2]=15, en heap. 