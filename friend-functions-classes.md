friend function is a global funtions and its can access all interfaces/member of a class.
However, if I create objet on tha main function I cannot access to protected and private members.  

Ej: si tenemos una clase con atributos privados. Desde otra clase en interfaz pública creamos un objeto publico,
entonces quiero acceder al objeto privado con este objeto. NO SE PUEDE. Para poder hacer esto se declara la función como amiga en la clase del objeto privado. y así se puede acceder a miembros privados.  