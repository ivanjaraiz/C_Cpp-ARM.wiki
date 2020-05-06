Ambas librerías permiten realizar operación sobre string. 

tenemos le siguiente string: 

Strlen(str1) que es Hello\0, con una longitud de 5. Sabiendo que el \0 no se cuenta como caracter. 

Ej: 


char s[50]="Hello"; 
// nos da 5, el tamaño del string. 
cout<<strlen(s)<<endl;

Hello World sería 11. 

Ej2:

char *s;

cout<<"Enter a String";

cin>>s; // Tamaño 1. 
//cin.getline(s,100);

cout<<strlen(s)<<endl;

Si tenemos holiday: no da 7. 
Si tenemos Hello world: no da 5, porque usamos cin, no getline o get. 

***
Concatenación de 2 string. Esto sería con strcat(destination,source);

Ej: 
Tenemos: 

Destination: Good\0

Source: Morning\0

El resultado es: GoodMorning, ya que los \0 no cuentan como caracter. 

Otra opción es: incluir el número de caracteres que quieres concatenar. 

strncat(destination,source,length);

tenemos que meter #include<cstring> para usarlos. 

Ej: 

char s1[20]="Good";
char s2[10]="Morning";

strcat(s1,s2);

cout<<s1<<endl;

o/p: GoodMorning

strcat(s1,s2,3);

o/p: GoodMor

strcpy(destination,source)

Source: Hello\0

Destination: 

Con longitud: 
strncpy(destination,source,length)

ej: 
char s1[20]="Good";
char s2[10]="";
 
strcpy(s2,s1)

o/p: Good

strncpy(s2,s1,2)

o/p: Go

***

strstr(main,sub);

main: Programming\0

sub: gram\0

o/p: gram ming

ej2:

main: Programming\0

sub: m\0

o/p: mming

ej3: es un error,porque no existe la letra. 

main: Programming\0

sub: k\0

o/p: ERROR

Para evitar este error podemos hacer: 

If(strstr(s1,s2)!=NULL)
cout<<strstr(s1,s2)<<endl;

***

strchr(main,char);

ej: desde la letra dada imprime a la salida. 

char s1[20]="Programming";

cout<<strchr(s1,'g')<<endl;

o/p: gramming. Si se mete una palabra que no esté aquí.. da error. 



strrchr(main,char);


***
strcmp(str1,str2) // comparar dos string

