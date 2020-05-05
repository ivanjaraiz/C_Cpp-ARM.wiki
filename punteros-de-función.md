void display()
{
 cout<<"Hello";
}
int main()
{
  display();
}
// DECLARACIóN. metodo para declarar un puntero de función. retorno (*p)(parametros entrada)
void (*fp) ();
// INICIALIZACIóN. asignamos el nombre de la función al puntero. 
fp=display; 
// LLAMADA
(*fp)();