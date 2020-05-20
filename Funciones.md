Nuestro programa consta de ocho funciones, incluyendo el main.

Las funciones correspondientes al **banner**, **calendario** y el **main** son las únicas que no reciben ningún tipo de dato.
Las dos funciones que van a trabajar con los datos del fichero, **registro** e **inicio de sesión**, están compuestas por dos argumentos:
*El vector de estructuras, _struct datosEvau alumno[]_ , empleado para poder utilizar los datos del fichero.
``	char titulo[4];
	char nombre[50];
	char apellido[50];
	float nota[7];
	int nMat;
	char correo[100];
	char contr[100]; 
``

*Un parámetro de tipo entero, en este caso _int j_, el cual corresponde con el número de alumnos registrados según pase la función cfichero

 
