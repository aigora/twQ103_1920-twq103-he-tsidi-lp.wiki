En nuestro programa se usa un fichero, Usuarios.txt, en el que se guardan los usuarios 
registrados. Se accede al principio del main con una función, para trasladar los datos
de todos los usuarios a un vector de estructuras y así trabajar más cómodamente en las
funciones registro e inicio de sesión. Los datos se guardan en el fichero tras registrarse,
ya que solo se añaden datos al fichero en el registro. Usamos la opción "a" para añadir los
nuevos datos al fichero, ya que la "w" los sobreescribe y nos parecía ineficiente. Usamos el vector de estructuras con los 
datos del fichero para hacernos más fácil el trabajar con los datos, y ahorrarnos líneas de
programa y sobrecarga del compilador. En el fichero los datos están ordenados de la siguiente manera:

"Titulo" "Nombre" "Primer Apellido" "Número de Matrícula" "Correo UPM" "Contraseña"
