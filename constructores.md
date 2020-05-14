Se crea el objeto con los dos datos en la stack memory. Con set configuras los datos. Aunque tenemos el objeto creado y los metodos set para configurar los datos, no tenemos inicializados los datos, tenemos valores basura. 

No crear el objeto y luego con los métodos set configurar los valores. 
La idea del constructor es generar los valores necesarios peeeeero según se realiza la instancia del constructor.
 
Existen 3 tipos de constructores. 
1. no parametrizado
2. parametrizado
3. copia de constructor. 

Si no se define ninguno, el constructor por defecto es proporcionado por el compilador.

El constructor tiene el mismo nombre que la clase.Este no tienen return y no hay parámetros de entrada si no parametrizado. 
Otra opción es tener parametros de entrada, y se establecen con set los parámetros de entrada. El último tipo de parámetro es pasar por referencia en parametros de entrada del constructor. 
Por ejemplo: 

Rectangle(Rectangle &rect)

{
length = rect.lenght;

breadth= rect.breadth;

}
 

En el main, sería: 

