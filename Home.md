El programa se basa en agilizar el proceso de admisión a los grados de la ETSIDI.

Al plantearlo propusimos los siguientes objetivos:
* Calcular la nota del estudiante que solicite el acceso a un grado de la ETSIDI.
* Superada la nota mínima establecida por la facultad, el estudiante * podrá elegir un grado e intentar matricularse.
* De resultar apto para la titulación, el programa dará la opción al estudiante de registrarse.
* En el registro se pedirán los datos del solicitante y se generará un número de matricula y un correo, todo ello se guardará en el fichero correspondiente a la titulación.
* La función de inicio de sesión sirve para los alumnos ya registrados.
* Para contactar con secretaría se ofrece un apartado de ayuda en el menú.

Comparando esos objetivos iniciales con el resultado final nos parece haberlos desarrollado completamente mediante la ampliación del algoritmo y conseguido todos. Además, hemos implementado el inicio de sesión con dos funciones básicas ya que el peso del programa ha recaído en torno al registro.
Respecto al objetivo inicial 3, en vez de guardar los datos del solicitante en el fichero correspondiente a su titulación, hemos creado un fichero en el que se recojan todos los datos y la titulación correspondiente de cada alumno.


### Demostración:
En primer lugar, una vez ejecutado el programa aparecerá el menú principal, en el cual se le mostrarán 4 opciones para elegir. 
Para poder acceder a la opción que desea deberá introducir por teclado el número de la opción, y a si poder acceder a lo demás. Según el número que introduzca, podrá hacer lo siguiente:

![](https://github.com/aigora/twQ103_1920-twq103-he-tsidi-lp/blob/master/Imagenes/Menu.png)


**1. Registrarse como nuevo usuario**  
En esta opción, se le pedirán los datos sobre la evau. Primero se le pedirá que introduzca por teclado el numero de asignaturas examinadas, que deberá ser mayor que 4 y menor que 7.

![](https://github.com/aigora/twQ103_1920-twq103-he-tsidi-lp/blob/master/Imagenes/opcion1.png)

A continuación, cumpliendo esa condición, se le pedirá que introduzca la nota de dichas asignaturas, y automáticamente se le hará la media. Si la media es superior a 6.23, podrá cursar algún grado de la facultad, si su nota no superó la nota mínima de corte de la facultad, no podrá acceder a ella.

![](https://github.com/aigora/twQ103_1920-twq103-he-tsidi-lp/blob/master/Imagenes/notas.png)

Posteriormente, una vez superado la nota de corte seleccionará la carrera en la que quiera matricularse. Cada grado requiere una nota mínima, por lo que se comprobará que es mayor, y de ser así, se le pedirán los datos para poder registrarse.   

![](https://github.com/aigora/twQ103_1920-twq103-he-tsidi-lp/blob/master/Imagenes/seleccionar%20carrera%20que%20desee.png)

Se le solicitará que introduzca el nombre y el apellido. Automáticamente, se le generará un número de matrícula y un correo, con la extensión @alumnos.upm.es. Después, se le pedirá que introduzca una contraseña para el correo. 

![](https://github.com/aigora/twQ103_1920-twq103-he-tsidi-lp/blob/master/Imagenes/introducir%20datos.png)

Finalmente, ya quedaría registrado en la ETSIDI.

**2. Iniciar sesión**  
Al pulsar esta opción, el programa cuenta con que ya ha sido registrado, por lo que para verificarlo se le pedirá el correo de la politécnica y su contraseña. 

![](https://github.com/aigora/twQ103_1920-twq103-he-tsidi-lp/blob/master/Imagenes/opcion%202.png)

De ser introducidos incorrectamente, se le pedirá de nuevo indefinidamente hasta que lo introduzca bien.
Una vez introducido bien los datos, le daremos la bienvenida y le mostraremos el mes de junio para que pueda consultar cuando tendrá sus exámenes finales, pero todavía se tendrá que decidir de que asignatura se examinará ese día. Según el día que introduzcas, podrás ver si tienes algo programado para ese día.

![](https://github.com/aigora/twQ103_1920-twq103-he-tsidi-lp/blob/master/Imagenes/calendario.png)

Después de esto, se le mostrará un mensaje de despedida.

![](https://github.com/aigora/twQ103_1920-twq103-he-tsidi-lp/blob/master/Imagenes/despedida.png)

**3. Ayuda**  
En esta opción se le proporcionará la información sobre secretaría, tanto el correo, como dos números telefónicos.
![](https://github.com/aigora/twQ103_1920-twq103-he-tsidi-lp/blob/master/Imagenes/opcion%203.png)

**4. Salir del programa**

Una vez seleccionada esta opción, se le volverá a preguntar si está seguro de que quiere salir, por si fuese un error. De no serlo, con introducir de nuevo el número 4 se saldrá del programa y se le mostrará un mensaje de despedida.

![](https://github.com/aigora/twQ103_1920-twq103-he-tsidi-lp/blob/master/Imagenes/opcion%204.png)

Link a una presentación:

[Presentación](https://www.powtoon.com/c/b9V9RocDfKw/1/m)
