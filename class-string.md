Cuando creas un objeto string, internamente se crea un array. 
El tamaño del array lo gestina la clase. 

Cin solo admite one word. Si quieremos multiple words needs getline(cin,str)

Respecto a los métodos incluidos en la clase string, tenemos: 

s.length() // Nos reporta la longitud. 
s.size() // Nos reporta el tamaño 
s.capacity // nos reporta la capacidad del string. 
s.resize()
s.max_size() // Te da el tamaño máximo dependiendo del compilador. Sería el máximo tamaño. 
s.clear()
s.empty() // esta función es para chequear. 