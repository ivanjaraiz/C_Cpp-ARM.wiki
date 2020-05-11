Se crea una variable local en una función, no podemos devolver la variable por referencia. 

int& f()

{

int x=10;

return x;

}

Esta claro que una variable global puede ser accedida desde una función y operar con ella. 

1. una variable local solo se accede desde su función. 

2. La variable local dura lo que dure la función, es decir, cuando la función termine esta se deletea. 

3. una variable global puede ser accedida desde cualquier función. 
Podemos decir que la variable global se crean en la sección de code zone, aunque realmente no, se crean en una stack de la zona de código.. pero para ser mas claros se dice que se crean en code zone. 

La variables locales se crean en la stack.

OJO! La variable global no se declara en el main, si no en los .h

La varibles local se almacenan en la stack el tiempo que la función este corriendo. 

