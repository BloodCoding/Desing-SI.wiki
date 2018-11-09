# Bloques a analizar
1. Usuarios
2. Productos
3. Cajas
4. Ventas y Movimientos de Caja

## Bloque Usuarios
#### Nota: Se le agregará un campo de estado del usuario el cual indicará si el usuario esta activo o inactivo.
### Log-in
#### Consideraciones
1. El usuario debe ser capaz de saber si su contraseña o correo son incorrectos y ser capaz de ingresar en caso contrario.
2. Su Nombre de usuario y rol serán visibles desde la pantalla principal al momento de ingresar.
3. Hay un limite de caracteres en el nombre de usuario y contraseña que se deben de respetar en los campos de texto.
4. En caso de olvidar la contraseña solo el administrador será capaz de hacer una modificación de la misma.
5. El nombre de usuario y/o contraseña no aceptan caracteres especiales.
### Operaciones con usuarios
#### Consideraciones
1. Los usuarios de tipo administrador serán los únicos capaces de acceder y operar con este proceso.
2. Se debe poder agregar un usuario y no debe permitir que algún dato se ingrese vacío.
3. Los datos ingresados deben respetar su dominio.
4. Debe de ser capaz de modificar los datos de algún usuario.
5. El filtro debe permitir encontrar usuarios de manera rápida y eficiente.
6. Al darle click a algún usuario se debe poder realizar cualquier operación al dar click a un botón.
7. Debe notificar si existe algún error al momento de realizar una operación.

## Bloque Productos
#### Nota: A productos se le agregará un campo de nombre o descripción.
### Operaciones con Productos
#### Consideraciones
1. El usuario debe de ser capaz de agregar un nuevo producto.
2. Se podrá visualizar todos los productos.
3. Se debe poder editar el producto, este solo lo podrá hacer el administrador.

## Bloque Cajas
### Operaciones con Cajas
#### Consideraciones
1. El usuario podrá iniciar una caja al momento de realizar una venta o desde un botón.
2. Para iniciar una caja se debe realizar un movimiento de caja al que se le denominará apertura de caja que incluirá la cantidad que el usuario tiene en caja al momento de iniciarla.
3. En caso de cerrar sesión sin cerrar la caja se le informará al siguiente usuario logueado que hay una caja abierta.
4. Al momento de corte o cierre de caja se le informará al usuario la cantidad que debe existir en caja para su reporte.
