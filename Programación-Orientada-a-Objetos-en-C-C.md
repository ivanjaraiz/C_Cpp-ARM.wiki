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
* **opción 1:** Intervalo normal es un objeto que no es de esta clase, por lo tanto no puedes acceder a sus atributos porque 
  esta en la parte privada. Luego se debe hacer un for recorriendo el array por todos los días del año, incluyendo 
  el intervalonormal y estableciendo su maximo y mínimo. 

* **explicación opción 1:** El intervalo normal lo tienen incializado a 8, 12. Y posteriormente recorren el array poniendo 
 en cada intervalo el mínimo del intervalo normal que es 8 y el máximo en el intervalo normal que es un 12. 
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