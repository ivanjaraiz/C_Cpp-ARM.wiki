Tener una plantilla en una clase se debe escribir antes de la clase, esto: 

template<class T>

class Stack

{
 
 private: 

   T s[10];

   T top:

 public:

  void push(T x);

  T pop();

};

Es cambiar los tipos de datos por T.

***
Por otro lado, para la implementación del método de la clase, se hace esto: 

template <class T>

void Stack<T>::push(T x) // como se ve, tenemos que poner <T>
{

 ...

}

template<class T>

T Stack<T>::pop()

{

...

}

***

¿Cómo instanciarlo?

Stack<int> s; // objeto con tipos de datos enteros


Stack<float> s2; // con tipos de datos float

Esto también está disponible en JAVA