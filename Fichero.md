En nuestro programa se usa un fichero, Usuarios.txt, en el que se guardan los usuarios registrados. 
Se accede a él al principio del main con una función, para trasladar los datos de todos los usuarios a un vector de estructuras y así trabajar más cómodamente en las funciones registro e inicio de sesión. 
Los datos se guardan en el fichero Usuarios.txt tras registrarse, ya que solo se añaden datos al fichero en la opción registro. 
Usamos la opción "a" para añadir los nuevos datos al fichero, ya que la "w" los sobreescribe y nos parecía ineficiente debido al funcionamiento de nuestro programa. Usamos el vector de estructuras con los datos del fichero para hacernos más fácil el trabajar con ellos, y ahorrarnos líneas de algoritmo y sobrecarga del compilador. 

En el fichero los datos están ordenados de la siguiente manera:

"Titulo" "Nombre" "Primer Apellido" "Número de Matrícula" "Correo UPM" "Contraseña"

Se abre en modo lectura en la opción 1 del menú:
`switch (opCarrera){

   					pfichero = fopen("Usuarios.txt", "r");

   					if(pfichero == NULL){
						printf("No se encuentra el fichero");
						return 0;
					}

					fclose(pfichero);`

Y en modo añadir al final de la misma:
`	pfichero = fopen("Usuarios.txt", "a");

			    fprintf(pfichero, "%s ", alumno[j].titulo);
				fprintf(pfichero, "%s ", alumno[j].nombre);
				fprintf(pfichero, "%s ", alumno[j].apellido);
				fprintf(pfichero, "%04d ", j); //Numero Matricula en el fichero
				fprintf(pfichero, "%s.%s@alumnos.upm.es ", alumno[j].nombre, alumno[j].apellido); // Correo en el fichero
				fprintf(pfichero, "%s\n", alumno[j].contr);

				fclose(pfichero);`

Así es como se guardarían los datos en el fichero:

![](https://github.com/aigora/twQ103_1920-twq103-he-tsidi-lp/blob/master/Imagenes/fichero.png)
