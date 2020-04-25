Existen muchos tipos de datos que se ofrecen en datatypes como float, double ... 
Además se pueden introducir nuevos tipos de datos.. 

Ejemplos: 
En tu aplicación usas nombres de departamentos: 

CS: component science ---------------------------------- 1

ECE: electronic comunicaction ingeniering -------------- 2

IT: information tecnhology ----------------------------- 3

Civil: Civil ingeniering department. ------------------- 4

Estos pemartamentos se escriben con string. Estos se puede asignar a numeros para así ser mas fácil en programación. 

Otro es: 
Menu: 
File: 
New---0
Open--1
Save--2 
Close--3

Days: 

idem

Cards shapes: 
clud
spade
diamnond
hearts

Feedback:
poor
satisfactory
goood
excelent

Estos serían constantes en nuestra apliación: 
const int CS =1;
const int ECE=2;
..

enum day {mon, tue, wed, thu, fri, sat, sun};
0 mon
1 tue
2 wed 
...

day es un data type.

int main(){
 day d; 
 d=mon;
 d=fri;
 d=0;
 //check
 if (d==mon){}
}

enum dept {cs=1, ece, it, civil}

ece 2
it 3
civil 4

Si se asigna el valor 1 a ce , los siguientes va en consecuencia. 


int main(){
 dept p
 d=cs;
}

* otra opción: 

enum day {mon=1, tue, wed=5, thru, fri, sat=9, sum}
tue 2
thru 6


***
int main ()
{
  int m1, m2, m3, r1, r2, r3;

  ...

}

typedef int marks;
typedef int rollno;
int main()
{
 marks m1, m2, m3;
 rollno r1, r2, r3;
}
No es por fiabilidad, el typedef es para que no tengamos problemas al recordar. 























