Existen dos tipos de ficheros.

Ficheros de texto: Legibles por los humanos. 

Ficheros binarios: legibles por las máquinas. 

EJ:
si tenemos un int =23; Ocupa dos bytes: 000000110101 (binario)

El 23 lo convertimos a ASCII, que sería 2(50) y 3(51). El 50 y 51 se pasa a binario. y Esta numero binario es interpretado por el editor de texto (notepad) y visualiza en fichero. 

Si queremos usar un fichero binario, tenemos que usar el siguiente modificador: 

ios::binary

read()

write()

El fichero binario es mas rápido, porque el fichero de texto necesita conversión de datos.

El fichero de texto usa mas espacio, el fichero binario usa menos espacio.

El fichero de texto es mas lento, el fichero de binario es mas rápido.   