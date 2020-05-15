Si tenemos un constructor copia, hay que tener cuidado con la asignaciones si es por referencia. Porque si se crea un array en heap memory el constructor copia asigna el puntero al mismo array que el objeto base.. entonces modificamos el mismo array. Generar un nuevo array en heap con el constructor copia es buena idea. 


