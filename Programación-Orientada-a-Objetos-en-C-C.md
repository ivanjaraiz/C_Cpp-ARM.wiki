## IMPORTANTE
* Practicar la cohesividad. 
* No reutilizar métodos. 
* Practicar acoplamiento. 

## Explicaciones

1. Implantar una clase es manejar objetos de otras clases. 
2. Array dinámico es un puntero a un array de objetos.
3. Si ves que necesitas una clase o método según codificas, se añade. 

Tengo un clase Contrato de limpieza, en la cual estoy implementado la parte privada. Esta esta formada por: 

* array de objetos intervalo
* double preciohoranormal
* double preciohoraextra
* Intervalo intervaloNormal (Este va desde 8 - 12)

Si quiero inicializar los intervalos de de un array de intervalos ,¿Cómo lo hago?. 
* **opción 1:** Intervalo normal es un objeto que no es de esta clase, por lo tanto no puedes acceder a sus atributos 
 porque esta en la parte privada. Luego se debe hacer un for recorriendo el array por todos los días del año, incluyendo 
  el intervalonormal y estableciendo su maximo y mínimo.

** fallo de opción 1:** No se está planteando el nivel correctamente, es decir, como que los colaboradores no saben hacer su trabajo. De esta manera, tu no te metes en la vida de los demás y tenemos un reparto equilibrado de responsabilidad. 

* **explicación opción 1:** El intervalo normal lo tienen incializado a 8, 12. Y posteriormente recorren el array poniendo 
 en cada intervalo el mínimo del intervalo normal que es 8 y el máximo en el intervalo normal que es un 12. 
 Esta opción es MUY REDUNDANTE, MUY POCO A POCO. No se tratan los intervalos a nivel de intervalo. Estas tratando los  
 intervalos a nivel de los intervalos, es decir, estas haciendo tu el trabajo de los intervalos. 

* **Respuesta a la explicación opción 1:** Se puede asignar a cada elemento del array el intervalo normal directamente. 
 **this->intervalos[i] = intervaloNormal;**

* **opción 2:** Puedes acceder a su método de su clase intervalo y la propia clase accede a los atributos que tenga que 
 acceder. Te da igual realmente como estén, es decir, cuando tu inicializas intervalo no tienes que añadirle el mínimo y
 máximo , porque te da igual como esté implementado intervalo. Eso lo sabe la clase que lo tenga que saber. Cada objeto
 tendrá un valor 8-12h. 

* **Respuesta a opción 2:** Pero no has puesto el 8-12h ¿Cómo lo sabes?. Tienes el intervalo normal si, pero este no está 
 asociado a intervalo. 



***
* El intervalo tiene un constructor sin parámetros, este se inicializa con los valores que tiene el constructor si parámetros. 

* Si no tiene constructores, sale indefinido. Es decir, los intervalos del array e intervalo normal están sin con valores random. 

***
La opción 1, es un poco MARUJA, es decir, te dicen como tiene que hacerse y además lo hace. Te da un orden y se inmiscuye en como la están llevando a cabo. Entonces volviendo al ejemplo, el contrato de limpieza está diciendo a intervalo normal lo siguiente: 

1. IntervaloNormal, toma tu mínimo. IntervaloNormal toma tu máximo... (Esto es maruja).

 Un señor contrato de limpieza, yo no estoy para andar con estas mariconadas. Entonces la pregunta es: 
**¿Yo puedo asignar un objeto a otro?**
OJO!! si tiene un atributo que es un puntero, ¿que pasaría?.UFF!


***
**array de objetos intervalo**

Soy clase Contrato de limpieza, con la fecha accedo a uno mis atributos (privados). Accedo a un array de objetos intervalo. Luego **Indexo** para coger uno de los objetos intervalo. Cómo no es un dirección , es un objeto no pongo **"->"**
sino que pongo **"."** 


Cuanto se construye se tiene que decir de que año es el contrato. 
this->anio (anio)
De esta manera puedo corroborar que esta fecha es de este año. 
fecha.get(years)= anio;
Porque no tiene sentido escalar una fecha que no sea de este contrato. 


***

**Método diferencia de fechas, ¿Cómo sería?**

Se tiene la clase Fecha, que tiene un objeto que recibe el mensaje diferencia y como parámetro, ¿Qué recibe?. 
Solo una fecha. 

Quiero definir un objeto que se llave newFecha de tipo Fecha y llame al constructor de fecha con los parámetros 1, 1, anio. 

**Fecha newFecha (1,1,anio);**  // ESTA MAL PORQUE 3 ENTEROS NO ES UN FECHA, son tres trozos de marilyn.

**NO ES LO MISMO EL TODO QUE EL CONJUNTO DE LAS PARTES. **

Tres entero recubiertos de la capsula fecha, permiten métodos de fecha. Sin la capsula no son una fecha, y no se tiene ninguna operación disponible, tienes 3 enteros. 

**Fecha newFecha (origen);**

¿Si lo quiero dinámico?

new Fecha (1,1,anio) ==> Esto devuelve la dirección a un objeto. Y el objeto espera un objeto de la clase Fecha entonces le metemos "*".

Nota: esto hay que liberarlo luego, porque sino esta memoria se queda chupando. 


**Fecha *pOrigen= new Fecha (1,1,anio);**

**...**

**delete pOrigen;**

Indexo el intervalo correspondiente en el array y cuando sea desplazado, pues desplazado. 

***
**método escalar()**

tengo que saber que me están dando una fecha del año correspondiente. 

int contratoLimpieza::numdias (Fecha fecha)
return fechaDiferencia(origen);

**int numDias = this->numDias (fecha);**
le asigno a la variable numDias el valor de que devuelve el método numDias (fecha);

***
**método anular**
1. En el contrato de limpieza comprueba que es el anio correcto. 
2. Me calculo el numDias para indexar.
¿cómo hago anular?
Puedo poner el escalar a 0. 

Si yo fuera software y estoy escribiendo en papel ¿Qué hago?. tacho, lo borro, pero nunca lo pondría a 0.
**PROGRAMAR LO QUE GESTIONAS A MANO, LA GENTE TE ENTIENDE. **
***
**tengo que encontrar a la persona mas alta de todas ¿Cómo lo hago?**
Tengo que inicializar el primer valor, y para mí esta es la persona mas alta. 
Ahora del segundo en adelante, si alguno de ellos es mayor que el mayor pues entonces me quedo con el mas alto. 
Es decir, según entran lo comparo con el más alto y si es el más alto pues se asigna como el más alto. 

**PROGRAMAR PARA QUE SE ENTIENDA; NO PARA QUE FUNCIONE;**

Para empezar, quiero los 365 objetos intervalo en mi array, pero luego si me empiezan a anular intervalos los quito. 

**¿DE un array de intervalo yo puedo quitar un cacho?**

NO. 

opción 1: Pero puedo poner una lista de flags o booleanos, en rollo paralelo indicando cual está y cual no. Y antes de tocar cualquier intervalo miro si está anulado o no anulado. 

opción 2: meter atributo anulado en la clase intervalo. Cada intervalo tiene un booleano que dice si está anulado y meto 
anulado en la clase intervalo. Porque no es de la clase intervalo. NO ES COHESIVO.
El intervalo que tenemos todos en la cabeza es un intervalo mínimo y máximo. Eso de que está anulado o no anulado es tu 
rollito de limpieza y se está hablando al mundo entero de los intervalos, de un tema de tu mierda. 


**AY TE VAN A FALTAR PALABRAS**

Estaría muy bien Array de Intervalos y Array de anulados porque es un tema de Contrato de Limpieza no de Intervalo.
No se va a manchar el mundo de los intervalos por un tema que otros intervalos no tienen. 

**idea: **una estructura u otra clase. Que contenga el día y si se va a limpiar o no. 
La Fecha, si se va a limpiar o no, el intervalo de horas. (CHAPU!!)
Una estructura, que tuviera intervalo y fecha y si se limpia o no. Tengo intervalos que no quiero tener intervalos. 

**¿de que manera puedo tener un objeto y de repente dejar de tenerlo?**
Pues en vez de tener 365 intervalos, tendremos 365 punteros a intervalo. En el constructor me construyo los 365 intervalos de 8 a 12h. Si me dice desplazar en vez de poner "." pongo "->". Y en anulado hago un **DELETE** de esa posición de memoria. Si le meto NULL, me olvido de el, pero se queda chupando. 

Correspondencia del orden de la fecha que ocupa dentro del año, y la posición del array. Me interesa porque así encuentro 
muy fácilmente el intervalo de la fecha. Si lo empiezas a quitar, mover.. Eso se jode. 

**¿no puedo tener un día estandar al que todos apunten?**

Si tengo un array de punteros a un intervalo base.
Ostias!!! si yo voy a crear 365 intervalos con los mismos valores! Es una gilipollez! porque no mejor construir un objeto intervalo estandar y los 365 punteros apuntan al mismo objeto. Porque tienes lo métodos que te modifican pero no te devuelven. Pues que vas a tener distintos punteros que vas a tener que no tenias que haber modificado apuntando a una dirección que has modificado en otro momento. 

Desplaza el 3 de Enero dos unidades. Ese puntero me apunta a mi, paso de 8 a 12h, paso a 10-14h. 

**¿cuando hago una copia?**

Si todos me apuntais a mi, es para las fechas que no me han dado problemas.
Si escalas el 3 de Enero, se dice ¿estas apuntando al estandar?SI. A ese no le toques. Te haces una copia para ese tio (le das los valores del estandar y lo desplazas).

 d3_2_36_41