cuando se realiza comparaciones entre letras, se coge su valor ASCII

EJ: 

char s1[20]="Hello";

char s2[20]="Hello";

cout<<strcmp(s1,s2)<<endl; // o/p: 0, porque son iguales. 

Sin embargo, si tenemos esto: 
