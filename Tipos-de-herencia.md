Existen diferentes tipos de herancias. 

Single/Simple: clase padre tiene solo una hija. Ej: rectangulo/cuboid 

Herarchical: clase padre tiene varias hijas. Figura/rect, cir, cuadra. o coche/ skoda, ford, toyota. 

Multilevel: clase padre tiene hija y la hija tiene hija tb. Ej: punto/circulo/cilindro

Multiple: Varios padres una sola hija. Phone,camara/smartphone

JAVA NO TIENE MULTIPLE HERENCIA

Hibridas/mixtas: Clase padre, dos hijas. Esta dos hijas tienen un solo hijo. Mezcla de multilevel/multiple. 

Para acceder a A desde D, se puede hacer por multipath. Para removed this ambiguedad, we have this.. 

SI se tiene clase padre A y dos clases hijas B y C. Estas acceden al interfaz publica de A con virtual. 

Class B:virtual public A. 

Class C:virtual public A. 

Si las clases B,C tiene un solo hijo seria: 

Class D:public B, public C. 

El virtual se usa principalmente para eliminar la ambiguedad de la interfaz cpuvlica de la clase padre. 