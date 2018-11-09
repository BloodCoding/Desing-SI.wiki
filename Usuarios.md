## Login
![](https://github.com/BloodCoding/Desing-SI/blob/master/imagenes/Login.png?raw=true)
### Descripción
Pantalla donde se ingresa el usuario. Se verifica que el usuario y contraseña coincidan con algún registro de la tabla de usuarios en la base de datos, y si existe se lanza a la pantalla principal y sino arroja mensaje de que ocurrió algo. 
### Datos
username, password, clave.
### Sentencia
Acceder: CALL sp_usuario_existe(username, password, clave);

## Inicio
![](https://github.com/BloodCoding/Desing-SI/blob/master/imagenes/Ventana%20inicial.png?raw=true)
### Descripción
En esta pantalla se podrá acceder a los distintos procesos que requerirá la aplicación. También mostrará el usuario que lo esta usando y su rol (administrador o empleado), así como también podremos cerrar la sesión que se esta usando y poder abrir otra.

## Usuario
![](https://github.com/BloodCoding/Desing-SI/blob/master/imagenes/Usuarios.png?raw=true)
### Descripción
Pantalla donde nos muestra los usuarios y sus datos, se registra un usuario nuevo, se edita el usuario. También se prueba la función del login y se cargan los datos al dataGridview con la posibilidad de filtrarlos según su contenido.
### Datos
id, username, nombre, password, rol.
### Sentencias
Iniciar Sesion: CALL sp_usuario_existe(username, password, clave);

Nuevo: CALL sp_usuario_nuevo(id, username, nombre, password, rol);

Editar: CALL sp_usuario_modificar(id, username, nombre, password, rol);

Cargar datos: CALL sp_usuarios_list();

Filtro: Es una función interna realizada para verificar que lo que se esta escribiendo en el textBox coincida con lo que muestra en el dataGridview.

## Nuevo Usuario
![](https://github.com/BloodCoding/Desing-SI/blob/master/imagenes/NuevoUsuario.PNG?raw=true)
### Descripción
Pantalla que nos despliega después de pulsar el botón de "Add Usuario" para poder agregar los datos correspondientes de un nuevo usuario.
### Datos
username, nombre, password, rol.
### Sentancias
Agregar Nuevo: CALL sp_usuario_nuevo(id, username, nombre, password, rol);

Cancelar: Cancela la operación sin guardar datos.

## Editar Usuario
![](https://github.com/BloodCoding/Desing-SI/blob/master/imagenes/EditarUsuario.PNG?raw=true)
### Descripción
Pantalla que nos despliega después de pulsar el botón de "Editar Usuario" para poder editar los datos correspondientes al usuario seleccionado.
### Datos
username, nombre, password, rol.
### Sentancias
Editar Usuario: CALL sp_usuario_modificar(id, username, nombre, password, rol);

Cancelar: Cancela la operación sin guardar datos.

