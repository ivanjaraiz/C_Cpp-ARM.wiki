1. No inicializar los punteros. Opciones para solucionarlo: 
1.1. int *p=&x;
1.2. p(int *)0x5638; // estoy no es común usarlo. 
1.3. p=new int[5]; // en heap memory sería así, apuntando a un array. 

2. Memory leak. Este problema está relacionado con heap memory. Hay que deslocalizar los punteros. 
Ej: int *p= new int[5]:
    ...
    delete []p;
    p=NULL; // p=0; p=nullptr;(modern C)
    

3. Dangling pointer. Este tipo de problema tiene que ver con los arrays. 
 void main()
 {
   int *p=new int[5];
   ...
   fun(p);
 }

 void fun(int *V)
 {
 ...
 delete []V;
 }
En este caso, la memoria en heap, es un array que apunte un P , te metes en la función y el puntero V apunta tb al array. 
En esta función el puntero V delete array en heap y el puntero V desaparece, pero al volver a la fucnión principal si hacemos *p, no accedes porque ya no existe esa memoria en heap. ERROR. 
  




