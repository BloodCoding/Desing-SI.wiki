## Producto
![](https://github.com/BloodCoding/Desing-SI/blob/master/imagenes/Productos.PNG?raw=true)
### Descripción
Pantalla donde nos muestra los productos, y nos permita acceder a las demás acciones de los productos. En esta pantalla simulamos el proceso de gestión de inventario ya que se pueden modificar los datos del producto, insertar los productos y mostrarlos. 
### Datos
Id, codigoBarras, precio, ultimaEntrada, stock, categoría.
### Sentencias
Nuevo: INSERT INTO ‘productos’(Id, codigobarras, precio, ultimaentrada, stock, categoría);

Modificar: Update ‘productos’ (Id, codigobarras, precio, ultimaentrada, stock, categoría);

Filtro: Es una función interna realizada para verificar que lo que se está escribiendo en el textBox coincida con lo que muestra en el dataGridview.


## Nuevo Producto
![](https://github.com/BloodCoding/Desing-SI/blob/master/imagenes/AddProductos.PNG?raw=true)
### Descripción
Pantalla que permite ingresar los datos de un nuevo producto al presionar el botón “Agregar Nuevo”
### Datos
Id, codigoBarras, precio, stock, categoría, descripción.
### Sentencia
INSERT INTO ‘productos’(Id, codigobarras, precio, ultimaentrada, stock, categoría);

## Editar Producto
![](https://github.com/BloodCoding/Desing-SI/blob/master/imagenes/EditProductos.PNG?raw=true)
### Descripción
Pantalla que permite ingresar nuevos datos de un producto para modificarlos al presionar el botón “Agregar Nuevo”
### Datos
Id, codigoBarras, precio, ultimaEntrada, stock, categoría.
### Sentencia
Update ‘productos’ set (Id, codigobarras, precio, ultimaentrada, stock, categoría);