cuando se realiza comparaciones entre letras, se coge su valor ASCII

EJ: 

char s1[20]="Hello";

char s2[20]="Hello";

cout<<strcmp(s1,s2)<<endl; // o/p: 0, porque son iguales. 

Sin embargo, si tenemos esto: 

char s1[20]="hello";

char s2[20]="Hello";

cout<<strcmp(s1,s2)<<endl; // o/p: 31, me manera que s1>s2.  

En cambio, si se pone lo siguiente: 

char s1[20]="HellO";

char s2[20]="Hello";

cout<<strcmp(s1,s2)<<endl; // o/p: -32, me manera que s2>s1.  

En cambio, si se pone lo siguiente: 

char s1[20]="minor";

char s2[20]="elder";

cout<<strcmp(s1,s2)<<endl; // sabemos que e es mayor que m, luego es resultado es positivo. Y la diferencia entre e y m es 8. 

***
  
strtlo(str1), es decir, str to long int. 

EJ: 

str1: 237\0

strtof(str1,NULL), es decir, esto convierte un string en float. Respecto al NULL, es porque, no se necesita. Se pone NULL, porque tiene un puntero,y se inicializa en NULL. 

EJ:
str1: 53.76\0 

***

char s1[20]="235";

char s2[20]="54.78";

long int x=strtol(s1,NULL,10); // ponemos el NULL, y en base 10. 
float y=strtof(s2,NULL);


cout<<x<<endl<<y<<endl;

o/p: Esto imprime los números 235 y 54.78, Ya que lo de antes eran caracteres ASCII

cout<<x+10<<endl<<y-5<<endl;// o/p: 49.78  

***
strtok(str1,"=;")

