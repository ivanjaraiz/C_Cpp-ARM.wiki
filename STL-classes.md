STL tiene: 

altoritmos

contenedores (array, linked list, stack, queue...) colecciones de datos. 

iteradores , iteracion el colecciones de valores. 

 
***
algorirmos para buscar colecciones en las estructuras de datos. 
search(),sort(), binary-search(),reserve(), concat() para concatenar colecciones de datos, copy(),
union() operaciones de unión, intersection() operaciones de interseccion de las colecciones. 
merge() para realizar operaciones de merge, heap() crear heap

***
las clase de contenedores son: 

vector : array only. No es fijo, aumenta o disminuye. añadir o eleiminar elementos. Gestión dinámica del array. 

tenemos estas funciones: 

push_back()-- insetar elementos

pop_back().. delete element

insert() .. insertar elementos

remove().. eliminar elementos. 

size().. saber el tamaño

empty()-- esta vacio?

***
list : doble lista bidireccional. Usamos directamente esta clase. template, con int, float, object. 

push_back()-- insetar elementos

pop_back().. delete element

insert() .. insertar elementos

remove().. eliminar elementos. 

size().. saber el tamaño

empty()-- esta vacio?

push_front().. insertar o quitar al principio. 

pop_front()

front() .. conseguir el primer elemento. 
 
back() .. consguir el último elemento

***
forward_list : esta es lista simple, un sentido. Puede ser interesante porque hay veces que no es bueno tener mas recursos de lo necesarios.  

idénticos métidos a la lista bidireccional.  


***
deque: es como el vector, un array, pero con doble acceso, pero con los metodos de la lista. 

***
priority_queue: es para heap data structures

push() insertar

pop() quitar

empty() esta vacio o no 

size() tamaño

Tu insertar y no están en orden. 

***

stack: LIFO

push() insertar

pop() quitar

empty() esta vacio o no 

size() tamaño

***
set : colección de elementos, solo tiene un unico elemento

***

mulset: como set,pero permite duplicar. 


***
map: <key:value> pair

ej: 

1 "John"

2 "Ajay"

3 "kahn"

tiene clave y valor. Puede obtener la clave y tener el valor. 
ESto es usa en hash table. 

***
multimap

como map pero se puede duplicar. Esto es para hash table. 

 y todas estas tienen templates, es decir, generic, es decir, cualquier tipo de datos.  