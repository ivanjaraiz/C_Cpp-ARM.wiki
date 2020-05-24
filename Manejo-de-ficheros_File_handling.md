#include <fstream>

int main()

{

  ofstream outfile("My.txt");  // se crear el fichero my.txt en el HDD. 

  outfile<<"Hello"<<endl;

  outfile<<25<<endl;
 
  outfile.close();// Muy importante cerrar el fichero. Esto como los pendrives al sacarlos. 

  
}

por defecto, trunc es el contenido. para otras opciones podemos usar append. 
ES UNA BUENA PRACTICA CERRAR EL FICHERO CUANDO TERMINAS DE USARLO. 

 