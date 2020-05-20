Nuestro programa consta de ocho funciones, incluyendo el main.

Las funciones correspondientes al **banner**, **calendario** y el **main** son las únicas que no reciben ningún tipo de dato.
Las dos funciones que van a trabajar con los datos del fichero, **registro** e **inicio de sesión**, están compuestas por dos argumentos:
* El vector de estructuras, _struct datosEvau alumno[]_ , empleado para poder utilizar los datos del fichero.
`	char titulo[4];
	char nombre[50];
	char apellido[50];
	float nota[7];
	int nMat;
	char correo[100];
	char contr[100];`

* Un parámetro de tipo entero, en este caso _int j_, el cual corresponde al contador de alumnos registrados que se va incrementando mediante la función **cfichero**.

Las funciones **registro** e **iSesion** han sido creadas con el propósito de realizar las opciones principales del menú, el cual también es una función, el resto son implementaciones de esas dos funciones pilares del programa.

Conforme avanza el programa se van encontrando diversas líneas `system("cls");` que permiten ir limpiando la pantalla, su uso requiere la librería **#include <windows.h>**

### Banner:
Esta función imprime por pantalla una "logo" al ejecutarse el programa.
Al estar compuesta únicamente por printf se ha declarado como **void banner**.
Cabe destacar que se hace uso de `getch(0)` para que permanezca en pantalla hasta que se presione otra tecla.
![](https://github.com/aigora/twQ103_1920-twq103-he-tsidi-lp/blob/master/Imagenes/banner.png)

### cFichero:
Esta función es básica para el correcto funcionamiento del programa ya que el usuario que consiga poder inscribirse en uno de los grados quedará guardado en, _Usuarios.txt_, único fichero utilizado en el programa.
Para poder hacer uso de los datos almacenados en él mismo, requerido para el inicio de sesión, se emplea el vector de estructuras 
`	int j = 0;
	FILE*pfichero;

	pfichero = fopen("Usuarios.txt", "r");

	while(feof(pfichero) == 0){
		fscanf(pfichero,"%s %s %s %d %s %s", alumno[j].titulo, alumno[j].nombre, alumno[j].apellido, &alumno[j].nMat, alumno[j].correo, alumno[j].contr);
		j++;
	}

	fclose(pfichero);

	return j;`






 
