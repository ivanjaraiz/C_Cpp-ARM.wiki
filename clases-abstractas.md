Se puede tener función sobre escrita en la clase hija. 

Para hacer polimorfimos le metemos el virtual al metodo de la clase base. El cuerpo de la funcion base no hace falta entonces. lo igualamos a 0. y así con todos los métodos. Serían métodos puros y la clase es abstracta. 

No puedes crear objetos de la clase base, pero si que podemos crear objetos de la clases derivadas a través de punteros. 

Entonces tenemos 3 tipos de clases en c++: 

* La clase que tiene todo concretado. Donde todo está implementado. Para poder reusable. 

* Luego tenemos clase con funciones concretas y funciones puras. Reusable y con polimorfismo. 

* Clase con todos lo metodos virutales. único objetivo es polimorfismo. En este tipo solo podemos llamar al interface. 

La dos últimas son clases abstractas, peeero la última tiene todo métodos virtuales. 