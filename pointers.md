Es una variable que guarda la dirección de un dato. 

Hay dos tipos de variables: 

1. variables de datos. 

2. variables de direcciones. 

int x=10;

int *p; // declaro puntero

cout<<x; // 10

cout<<&x; // dirección x

cout<<p; //valor en p, que almacena una dirección. 

cout<<&p; // dirección de p, inicialización. 

cout<<*p; // desreferenciar p

Entonces, lo más importante es:

declaración int *p

Inicialización p=&x;

desreferenciar cout<<*p; 

