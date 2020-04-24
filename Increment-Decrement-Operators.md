pre inc: ++x;
post inc: x++;
pre dec: --x;
prost dec: x--;

Un ejemplo de apliación es el siguiente: 

x=++y

En primer lugar se realiza el incremento de y, en segundo lugar se realiza la asignación a x. 


x++=y

en primer lugar se realiza la asignación de y a x, en segundo lugar se realiza el incremento de y.



otro ejemplo interesante es: 

int x = 5, y = 10, r; 

Primero se realiza la mult. y luego el inc. 

r = x++ * y;
Primero se realiza el inc. y luego la mult. 

r = ++x *y;

Otro ejemplo: 

i=5,j;

j=2* ++i + 2 * i++;

tenemos un 6, luego se multiplica por 2. el segundo incremento i++, se realiza en la siguiente instrucción, es decir, 
sería 5*2 en esta. Por ultimo la suma. 

j=2* i++ + 2 * i++;

en esta caso, el primer incremente no se hace, es decir, 2 *5. El segundo incremento si, 2 *6.