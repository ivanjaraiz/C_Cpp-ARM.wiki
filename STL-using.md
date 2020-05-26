#include<vector>

vector<int> v={10,20,40,90};

v.push_back(25);

v.push_back(70); // poner un elemento al final 

v.pop_back(); // quitar un elemento

iterator en C++11...

for(int x:v)
   cout<<x;

Para utilizar el iterador en el vector, tenemos que usar esto:

vector<int>::iterator itr=v.begin();

begin() es una función que está disponible en todos los contenedores. 

begin() inicializa la colección y el end() finaliza la colección. 

Otra manera de escribir el iterador es: 

for(itr=v.begin();itr!=v.end(); itr++)
     cout<<*itr;

el iterador es como un puntero en los elementos inside of the colección. El puntero recorre desde el begin to end. 

El iterador se usa en todo tipo de colección. 

***
#include<list>

list<int> v={10,20,40,90};

v.push_back(25);

v.push_back(70); // poner un elemento al final 

v.pop_back(); // quitar un elemento

list<int>::iterator itr;

for(itr=v.begin();itr!=v.end(); itr++)
     cout<<*itr;

Como se puede ver, se puede cambiar fácilmente. 

***
#include<list>

forward_list<int> v={10,20,40,90};

v.push_back(25);

v.push_back(70); // poner un elemento al final 

v.pop_back(); // quitar un elemento

forward_list<int>::iterator itr;

for(itr=v.begin();itr!=v.end(); itr++)
     cout<<*itr;

***
#include<list>

set<int> v={10,20,40,90};

v.push_back(25); // NO SE PUEDE USAR

v.push_back(70); // NO SE PUEDE USAR

set<int>::iterator itr;

for(itr=v.begin();itr!=v.end(); itr++)
     cout<<*itr;

LA IDEA ES SABER COMO ALMACENAR Y COMO ACCEDER. 