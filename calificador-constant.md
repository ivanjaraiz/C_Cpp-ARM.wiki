si se tiene una variable de tipo entero, así: 

int x=10;

y se le añade la const, así: 

const int x=10; // ya no es una variable, es decir, no se puede modificar. 

Entonces, si se hace lo siguiente: 

const int x=10;

x++;

cout<<x;

se tiene un error. 

Luego tenemos: 

#define x 10

entonces, ¿Cúal es la diferencia?. 

#define se realiza antes de la compilación. En cambio const, es este caso, consume memoria, es decir, 2 bytes
para este caso y este valor no se puede modificar. 

#define no es parte del lenguaje, es pre-compilador y el const si es parte del lenguaje. 

***

PUNTEROS CONSTANTES

ej: 

int x = 10;

int *ptr=&x;

++ *ptr; // el contenido del puntero a 11. 

cout<< x;

Si se hace el puntero const int *ptr

Esto significa que el dato que tiene el puntero no se modifica, esta bloqueado. Sería 10.Lo que quiere decir que el incremento de ++ *ptr no se puede dar. 

***
int const *ptr=&x;

Lo que si puedo hacer es: 

int y=20;

ptr=&y; // si puedo asignar el puntero a otra varible. 

lo que NO puedo hacer: 

++(*ptr); // no puedo incrementar la posición del puntero. Se puede asignar a cualquier dato, pero no se puede 
incrementar.

***
int * const ptr=&x;

Aquí el dato no es constante. Integer no es constante, ptr is constant. ¿Que significa?

No puedes modificar el puntero a otra dirección. No puedes mover el puntero a otra variable. 

int *const ptr=&x;

int y=10;

ptr=&y; // ESTO NO SE PUEDE HACER. ERROR 

++(*ptr);

Ahora el dato no está bloqueado, lo que está bloqueado es el puntero. 
PUNTERO BLOQUEADO DE TIPO ENTERO. EL DATO NO ESTA BLOQUEADO.  

***
const int * const ptr=&x;

PUNTERO BLOQUEADO Y DATO BLOQUEADO, no puede modificar el dato del puntero, tp se puede mover el puntero a otro dato. 

No se puede hacer esto: 

ptr=&y;

++(*ptr); 

***

constant en funciones. 

class Demo

{

  public: 

    int x=10;

    int y=20;

    void Display() const // CON CONST FUNCION BLOQUEADA, NO PUEDE MODIFICAR LO VALORES. ES DECIR NO PUEDE MODIFICAR DATOS 
    // SE TIENE ERROR SI SE MODIFICA ALGO DENTRO DE LA FUNCION. EL COMPILADOR TE AYUDARA A ESO. 

   {

     x++;

     cout<<x<<" "<<y<<endl;
   
   }

};

int main()

{

Demo d;

d.Display();

}

***

void fun(int &x, int &y)

{



}

int main()

{
 
 int a=10, b=20;

 fun(a,b)

}

Pasar valore por referencia , tenemos como parametros de función un nick. 

Dentro de la memoria es como tener dos nombres para el mismo dato. 

El beneficio de usar la referencias es que el código es simple. Los parametros formales no consumen nada de memoria. 

Que pasa si modificamos la definción de la función de la siguiente forma: 

void fun(cosnt int &x, int &y)




