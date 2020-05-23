Se usan para evitar conflictos de nombres. Si se escriben multiples funciones con el mismo nombre, con esto, no se sobrecargan y son funciones independientes. Es posible que tengas multiples clases y luego con mismo nombre. Por requisitos de tu proyecto solo puedes usar el mimo nombre siempre.  

Tenemos que eliminar la ambiguedad si, por ejemplo, dos fucniones se llaman igual. Sería como encapsular las funciones en el interior del namespace. EJ: 

namespace First
{

void fun()

{

cout<<"First";

}

}

namespace Second

{

void func()

{

cout<<"second";
}

}


int main()

{

First::func();

Second::func();

}


Dentro de un namespace puedes hacer muuuchas cosas, no solo una función. 
Una manera de trabajar con namespace es: 

using namespace First

int main()
...

func(); // Esto es para la función first

second::func(); // Esto es para la función sencond


Se puede tener la clases y namespaces en diferentes headers y luego usarlas... en el mismo main. 