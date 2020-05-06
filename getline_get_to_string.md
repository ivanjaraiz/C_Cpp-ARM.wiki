tener un get para un string y justo despues otro get.. el según no lo hace. 
Es decir: 

cin.get(s,100);

cin.get(s2,100);

Así, el s2 no se hace. Lo que hay que hacer es: 

cin.get(s,100);

cin.ignore();

cin.get(s2,100);

De esta manera, se realizará el primer get sin problemas. Y luego el segundo. 

