## Producto
![](https://github.com/BloodCoding/Desing-SI/blob/master/imagenes/Producto_botones.PNG?raw=true)
### Descripción
Pantalla donde nos muestra los productos, y nos permita acceder a las demás acciones de los productos.
### Datos
Id, codigoBarras, precio, ultimaEntrada, stock, categoría.
### Sentencias
Nuevo: CALL sp_productos_nuevo(Id, codigoBarras, precio, ultimaEntrada, stock, categoría);

Modificar: CALL sp_productos_modificar(Id, codigoBarras, precio, ultimaEntrada, stock, categoría);

Eliminar: CALL sp_productos_eliminar(Id, codigoBarras, precio, ultimaEntrada, stock, categoría);
