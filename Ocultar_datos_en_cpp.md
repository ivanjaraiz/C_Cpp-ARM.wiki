Ahora mismo todo es públic, tanto datos, como funciones. 
Por ejemplo, una TV es un caja negra, es decir, no tienes acceso a los datos, solo a la funciones. Encerder/apagar la TV es una función, incrementar/decrementar el volumen es otra función, ect. 

Encapsular los datos es muy buena idea. Es decir, tenemos acceso a los datos puede hacer que la TV no funcione apropiadamente. 

Establecer los datos privados es por defecto.  Al ser privados, no puedo leer los valores desde el punto de vista de usuario.  

GARBAGE: BASURA. 
HIDING: OCULTAR. 

Necesitamos funciones públicas que nos permiten configurar los datos. Lo que hacemos es tener parámetro de entrada y no devuelve nada, ya que solo configuramos. COn los set, configuamos.. y con los get devolvemos en valor para comprobar la configuración. 

Una buena práctica es usar get, set.. para configurar los parámetros. 
Pero, ¿QUé pasa si introducer un valor negativo a una lonfigud?. Podemos meter en el proceso chequeos, de que los valores son correctos, es decir, un if-else. De esta manera validamos los datos. 

Importante: 

Accesor ==> get

Mutator ==> set

