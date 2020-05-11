Los parametros de entrada de la función serían direcciones, es decir, f(&x, &y) como parámetros actuales.
Los parámetros formales son (int *a, int *b) punteros.    
Por ejemplo, para realizar un intercambio de números, se desreferencian los punteros *a,*b y se se utiliza una variable temporal auxiliar para realizar la operación. 

Respecto a cómo trabaja la memoria. La variable declaradas e inicializadas en main, cuando corre el programa, se almacenan en stack memory, nivel 1. Los parámetros formales, punteros, se guardan en stack memory, nivel 2. Esto punteros apuntan a las variables de nivel 1. 