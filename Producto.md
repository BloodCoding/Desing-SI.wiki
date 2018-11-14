## Producto
![](https://github.com/BloodCoding/Desing-SI/blob/master/imagenes/Productos.PNG?raw=true)
### Descripción
Pantalla donde nos muestra los productos y toda su información (inventario), también nos permite buscar algún producto por medio del filtro al igual que nos permite agregar un nuevo producto al igual que editarlo al seleccionar el producto.
### Datos
Id, codigoBarras, precio, ultimaEntrada, stock, categoría, descripción.
### Sentencias
Nuevo: CALL sp_productos_nuevo(Id, codigoBarras, precio, ultimaEntrada, stock, categoría);

Modificar: CALL sp_productos_modificar(Id, codigoBarras, precio, ultimaEntrada, stock, categoría);
