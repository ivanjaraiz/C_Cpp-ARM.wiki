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
* opción 1: Intervalo normal es un objeto que no es de esta clase, por lo tanto no puedes acceder a sus atributos porque 
            esta en la parte privada. 