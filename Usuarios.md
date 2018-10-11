## Login
![](https://github.com/BloodCoding/Desing-SI/blob/master/imagenes/Login.PNG?raw=true)
### Descripción
Pantalla donde se ingresa el usuario
### Datos
username, password, clave.
### Sentencia
Acceder: CALL sp_usuario_existe(username, password, clave);

## Usuario
![](https://github.com/BloodCoding/Desing-SI/blob/master/imagenes/Usuarios.PNG?raw=true)
### Descripción
Pantalla donde nos muestra los usuarios y sus datos, se registra un usuario nuevo, se edita el usuario y se elimina algún usuario. 
### Datos
id, username, nombre, password, rol.
### Sentencias
Nuevo: CALL sp_usuario_nuevo(id, username, nombre, password, rol);

Editar: CALL sp_usuario_modificar(id, username, nombre, password, rol);

Eliminar: CALL sp_usuario_eliminar(id, username, nombre, password, rol);
