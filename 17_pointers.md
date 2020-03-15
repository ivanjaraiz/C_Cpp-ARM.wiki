Cuando no inicializamos un puntero, lo que se hace es apuntar a NULL. 
NULL es una macro en C y pre-cpp11. 
Se define como 0 en los compiladores y se usa para inicializar punteros. 

En C++11 se introduce un nuevo tipo de null, que es nullptr. 

nullptd: es un macro mas seguro y mejor que la macro NULL. 
Siempre usar entonces nullptr para inicializar punteros que la macro NULL. 


Intentar leer o escribir un puntero a NULL o nullptr da error!!! no hacerlo! 
	int *ptr = nullptr;
	//int* ptr = &x;	
	cout << *ptr << endl;