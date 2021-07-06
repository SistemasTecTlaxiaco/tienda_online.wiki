## IDENTIDADES, OBJETOS Y ACTORES DEL SISTEMA 
En el siguiente recuadro se identifican los actores, objetos y actores de sistemas que se involucran en el sistema. 

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/1cbd55fcb926672fe2d55dbae7857229df5d2f9f/ImgPack/identidad.png)

# MENSAJES EN DS 
Se diseñan los mensajes del diagrama de secuencia:
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/1cbd55fcb926672fe2d55dbae7857229df5d2f9f/ImgPack/mensaje%20dns%201.png)

## ESCENARIOS
A continuación, se desglosan los escenarios que se pudieran presentar de acuerdo a los casos de uso, esto con fin de comprender de mejor manera la intención entre los objetos y como se debería de comportar el sistema en cada uno de los casos.
###  Escenario: Registrar
Desde esta opción, el usuario no registrado podrá darse de alta en la base de datos de nuestra aplicación.
Inicialmente se nos pedirá que rellenemos un formulario con los datos personales, así como nuestro identificador y contraseña. Se comprobará que el identificador elegido no este dado de alta por otro usuario en nuestra base de datos, si ya existe mostraremos un mensaje advirtiéndolo, en caso contrario se efectuará el alta, con su respectiva pantalla de confirmación.
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/1cbd55fcb926672fe2d55dbae7857229df5d2f9f/ImgPack/ERegistro.png)

### Escenario: Buscar producto.
Desde esta opción cualquier usuario puede efectuar la búsqueda de un producto. Se buscarán las coincidencias dentro de la categoría seleccionada y se mostrarán los resultados en un listado.
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/1cbd55fcb926672fe2d55dbae7857229df5d2f9f/ImgPack/EBuscar.png)

### Escenario: Comprar producto. 
Una vez seleccionados los productos a comprar, se confirma que se quiere realizar la compra, se guardan los datos del pedido en nuestra base de datos se envía un mensaje de confirmación o en caso contrario un mensaje de advertencia.
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/1cbd55fcb926672fe2d55dbae7857229df5d2f9f/ImgPack/EComprar.png)

### Escenario: alta categoría. 
El administrador una vez identificado, tiene la opción de introducir nuevas categorías en nuestro catálogo de productos. Para ello introducirá el nombre de la nueva categoría y se realizará el alta en nuestra base de datos.
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/1cbd55fcb926672fe2d55dbae7857229df5d2f9f/ImgPack/EACategoria.png)

### Escenario: baja categoría. 
Al igual que la operación de alta será el administrador el encargado de efectuar las bajas de categorías. Se seleccionará la categoría que queremos borrar de nuestra base de datos y pulsando el botón de eliminar efectuaremos la operación indicada.
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/1cbd55fcb926672fe2d55dbae7857229df5d2f9f/ImgPack/EBCategoria.png)

### Escenario: alta producto. 
Nuestro administrador, tendrá la función de dar de alta productos, para realizar esta operación deberá rellenar un pequeño formulario con el nombre del producto, precio, características. Una vez enviado el formulario se procederá al alta del producto.
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/1cbd55fcb926672fe2d55dbae7857229df5d2f9f/ImgPack/EAP.png)

### Escenario: Baja producto. 
Esta operación consiste en seleccionar un producto y proceder a su eliminación de nuestra base de datos.
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/1cbd55fcb926672fe2d55dbae7857229df5d2f9f/ImgPack/EBP.png)

### Escenario: listar pedidos. 
El administrador desde esta opción obtiene un listado con los pedidos efectuados. 
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/1cbd55fcb926672fe2d55dbae7857229df5d2f9f/ImgPack/ELP.png)

### Escenario: Cambio estado pedido. 
El administrador dispone de esta funcionalidad consistente en seleccionar el producto y modificar el estado en que se encuentra. 
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/1cbd55fcb926672fe2d55dbae7857229df5d2f9f/ImgPack/ECEP.png)


