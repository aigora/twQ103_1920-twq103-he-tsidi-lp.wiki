Nuestro programa consta de ocho funciones, incluyendo el main.

Las funciones correspondientes al **banner**, **calendario** y el **main** son las únicas que no reciben ningún tipo de dato.
Las dos funciones que van a trabajar con los datos del fichero, **registro** e **inicio de sesión**, están compuestas por dos argumentos:
* El vector de estructuras, _struct datosEvau alumno[]_ , empleado para poder utilizar los datos del fichero y que se va actualizando con cada nuevo registro mediante el empleo de la variable **valido**.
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
Para poder hacer uso de los datos almacenados en el mismo, esta función abre el fichero en modo lectura y los saca por pantalla mediante el siguiente código:
`	int j = 0;
	FILE*pfichero;

	pfichero = fopen("Usuarios.txt", "r");

	while(feof(pfichero) == 0){
		fscanf(pfichero,"%s %s %s %d %s %s", alumno[j].titulo, alumno[j].nombre, alumno[j].apellido, &alumno[j].nMat, alumno[j].correo, alumno[j].contr);
		j++;
	}

	fclose(pfichero);

	return j;`
Consiste en una función paso por referencia que recibe el vector de estructuras _struct datosEvau alumno[]_ y devuelve el entero _j_ que se usará en el main como contador.
Su uso en el main consiste en `j = cFichero(alumno)` que incrementa el alumno que se va a registrar y en ``

### Menú:
La función menú es del tipo void ya que no devuelve ningún valor, consiste en una serie de **printf** 
``printf("Bienvenido al Programa de Preinscripcion de la Politecnica\n");

printf("Introduzca opcion:\n");
printf("1 - Registrarse como nuevo usuario\n");
printf("2 - Iniciar sesion\n");
printf("3 - Ayuda\n");
printf("4 - Salir del programa\n");``

Es llamada en el main con un bucle **do while**
`	do{

		menu();
		fflush(stdin);
		scanf("%d", &opcion);

		system("cls");

		break;

	}while(opcion != 4);

		if(opcion == 4){
			valido=1;
			printf("Seguro que quiere salir?\n\n");
			menu();
			fflush(stdin);
			scanf("%d", &opcion);`




### Registro:
En el main, tras haber seleccionado la opción **1-Registrarse como nuevo usuario** y completado las preguntas con las calificaciones obtenidas en la Evau, de resultar admitido en alguno de los grados(o tras haber podido elegir entre varios), se llama a la función y se le introducen los parámetros enteros _alumno_ y _j_ para poder guardarlo en el fichero.
Esta función se llama en cada uno de los 7 **cases** del **switch (opCarrera)** , por ejemplo:
`case 2: //Mecanica
if(mediaEvau < 7.89){
printf("\nLo sentimos, su nota es menor de la requerida para esta carrera");
break;
}

printf("Ha seleccionado Ingenieria Mecanica\n");

strcpy(alumno[j].titulo, tm);
					
fflush(stdin);

j = registro(alumno, j);

break;`

### Inicio de sesión:
La función 







 
