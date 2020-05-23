Se usan para evitar conflictos de nombres. Si se escriben multiples funciones con el mismo nombre, con esto, no se sobrecargan y son funciones independientes. Es posible que tengas multiples clases y luego con mismo nombre. Por requisitos de tu proyecto solo puedes usar el mimo nombre siempre.  

Tenemos que eliminar la ambiguedad si, por ejemplo, dos fucniones se llaman igual. Sería como encapsular las funciones en el interior del namespace. EJ: 

namespace First
{

void fun()

{

cout<<"First";

}

}

namespace second

{

void func()

{

cout<<"second";
}
}
