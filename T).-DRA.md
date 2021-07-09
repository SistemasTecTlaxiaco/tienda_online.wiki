![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/e98fe02f6439a0892c547896baef6e586b64bbbe/ImgPack/header.PNG)

 ## TECNOLÓGICO     NACIONAL    DE    MÉXICO
 ## INSTITUTO TECNOLOGICO DE TLAXIACO
 ### INGENIERIA DE SOFTWARE
 ### DOCUMENTANCION DE LA ARQUITECTURA DEL PROYECTO 
 ### **Presenta:**
 Julio Cesar López Sanjuan 18620149

 María Guadalupe Quiroz Gómez 18620036

 Joel Alonso Ramírez Bernardino 17620047

 ### **Carrera:** Ingeniería en Sistemas Computacionales
 **Semestre: 6 US**
 ### **Profesor:** Ing. José Alfredo Román Cruz

 ### Tlaxiaco, Oax., 21 de abril de 2021

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/e98fe02f6439a0892c547896baef6e586b64bbbe/ImgPack/foot.PNG)
***
#  Indice

INTRODUCCION	

PARTICIPANTES DE PROYECTO	

ALCANCE DE LA ARQUITECTURA	

OBJETIVO DE LA ARQUITECTURA	

MOCKUP	

Página Principal	

Login	

Carro de Compras	

Método de Pago	

Check In	

Categorías	

DIAGRAMA DE CLASES	

DIAGRAMA DE SECUENCIA	

Escenario: Registrar	

Escenario: Buscar producto.	

Escenario: Comprar producto.	

Escenario: alta categoría.	

Escenario: baja categoría.	

Escenario: alta producto.	

Escenario: Baja producto.	

Escenario: listar pedidos.	

Escenario: Cambio estado pedido.	

VISTA DE DATOS DEL DIAGRAMA RELACIONAL	

DIAGRAMA DE COMPONENTES	

DIAGRAMA DE ESTADOS	

Usuario	

Administrador	

DIAGRAMA DE DESPLIEGUE	

MODELO DE VISTA CONTROLADOR	

El modelo	

El Controlador	

Las Vistas	

RESULTADO	

CONCLUCION	

***
# Tabla de Ilustraciones

Ilustración 1 Página Principal	

Ilustración 2 Login	

Ilustración 3 Carro de Compras	

Ilustración 4 Método de Pago	

Ilustración 5 Check In	

Ilustración 6 Categorías	

Ilustración 7 Diagrama de Clases	

Ilustración 8 Escenario de registro	

Ilustración 9 Escenario buscar producto.	

Ilustración 10 Escenario: Comprar producto.	

Ilustración 11 Escenario alta categoría	

Ilustración 12 Escenario: baja categoría	

Ilustración 13 Escenario alta producto	

Ilustración 14 Escenario: Baja producto.	

Ilustración 15 Escenario listar pedidos	

Ilustración 16 Escenario cambio estado pedido	

Ilustración 17 Vista de datos	

Ilustración 18 Diagrama de Componentes	

Ilustración 19 Diagrama de casos de uso: Usuario	

Ilustración 20 Diagrama de casos de uso: Administrador	

Ilustración 21 Diagrama de Despliegue	

Ilustración 22 Modelo de vista controlador	

***

## INTRODUCCION

El objetivo principal que se presentara en la siguiente documentación, es mostrar de manera detallada la arquitectura empleada, de esta manera permitirnos identificar posibles situaciones que se nos puedan ir presentando en el proceso de desarrollo del sistema. En ello nos iremos basando en los requisitos del sistema, los cuales fueron realizados con anticipación y aceptados por el cliente y en este caso nuestro líder del proyecto. Con todo lo que se llevara a cabo es importante ir haciendo todo con su debido tiempo y al final podamos entregar una documentación solida con argumentos claros, para que todo sea una estructura viable.

***
## PARTICIPANTES DE PROYECTO
Dentro de la siguiente tabla se muestra
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/e98fe02f6439a0892c547896baef6e586b64bbbe/ImgPack/Tabla%20integrantes.PNG)

***
## ALCANCE DE LA ARQUITECTURA

En el presente documento de Arquitectura de Software se presenta la arquitectura del sitio web a desarrollar, el objetivo principal de establecer el alcance de la arquitectura, es brindar al lector una visión comprensible del diseño general del sitio desarrollado. Este proyecto está enfocado en el desarrollo del sitio para mejorar e impulsar el crecimiento del establecimiento PC BOX, el cual tiene por giro comercial la venta de artículos de cómputo, dentro de la documentación se establecen atreves de diagramas, los aspectos en lo que estará basado el desarrollo del proyecto, se ofrecen diferentes vistas, cada una de las cuales ilustra un aspecto en particular del software, se muestran los procesos a realizar, y se diseña un modelo de negocio innovador el cual conjunto al sitio, cumple con los requerimientos funcionales establecidos, ya que este es el objetivo principal, satisfacer las necesidades del usuario con nuestro software.


***
## OBJETIVO DE LA ARQUITECTURA
Los objetivos de la arquitectura nos ayudan a tener claro los puntos que queremos lograr en el proyecto, los establecidos son los siguientes:

**Confiabilidad:** La habilidad que tiene un sistema de realizar sus funciones requeridas bajo condiciones específicas en periodos de tiempo determinados, con el fin de salvaguardar la información que se maneja.

**Mantenible:** Facilidad con que el sistema software puede ser modificado para corregir faltas, mejoras de rendimiento u otros atributos, adaptar un entorno cambiante.

**Funcionalidad:** Capacidad que tendrá nuestro sitio web para suministrar las funciones y de la cual satisfaga los requerimientos funcionales, todo ello al ser utilizado bajos las condiciones que lo pongamos a prueba.

**Portabilidad**: La característica que tendrá nuestro sitio web para ejecutarse en diferentes plataformas sin sufrir problemas en sus ejecuciones.

**Reutilización:** Empleo de elementos del software, para este modo reducir los tiempos y simplificar el desarrollo del software, mejorando la calidad y reduciendo su costo.

**Eficiencia:** Nuestro producto de software tenga un desempeño optimo, en relación con la cantidad de recurso utilizado, bajo condiciones establecidas en determinado momento de tiempo. 

***
## INTERFAZ GRAFICA MOCK UP
## Login
El login es una parte fundamental de un sitio web ya que es donde los usurarios se registran, este formulario solicita el nombre de usuario y contraseña, al igual que tenemos los campos de recordar usuario para facilitar el ingreso a los usuarios, también tenemos la opción de cambiar contraseña si es que algún usuario la a olvidado, tenemos el botón con el cual iniciamos sesión.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/775ed70e3495ce61ce5c12f67998960c003f6e3d/ImgPack/login.PNG)

## Plantilla Administrativa 
Al iniciar sesión dentro del login que corresponde a la parte administrativa de primera instancia podremos encontrar el siguiente panel, donde se visualiza una barra principal con el nombre de la empresa, un icono de menú y un icono en donde se visualiza la información del usuario que ingreso.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/PA.png)

## Roles
Dentro del panel de roles, el administrador de la página puede ser capaz de visualizar y registrar a los roles de la empresa como personal administrativo, empleados. A cada uno de estos roles que se crean se pueden modificar, eliminar datos.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/Rol.png)

## Formulario de Registro de Rol
A continuación, se visualiza la siguiente ventana en donde se pueden crear las nuevas categorías de rol.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/Reg%20Rol.png)

## Usuarios
Dentro del panel de usuarios, el administrador de la página puede ser capaz de visualizar y registrar a los usuarios que forman parte de la empresa, dentro de cada registro se solicita ID, Nombre, Apellidos, Email, Teléfono y se les define el rol dentro de la empresa, de igual forma se define si es un usuario activo o inactivo. De igual forma se puede ver la información detallada de cada registro, se pueden editar y eliminar cada registro. 

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/Usuarios.png)

## Formulario de Registro de Usuario
A continuación, se visualiza la siguiente ventana en donde se pueden crear los nuevos registros de usuarios.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/Reg%20Usuario.png)

***
## Diagrama de clases

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Software-PC-BOX/blob/wiki/ImgPack/015.png)

***
## Diagrama de secuencia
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


***
## DIAGRAMA RELACIONAL

Dentro de este apartado podemos encontrar los datos que componen el diagrama relacional del cual el sitio hace uso para poder mantener la información en orden, el objetivo principal es identificar las entidades que forman parte del sistema, en primer lugar será necesario identificar todos los elementos presentes e información existente acerca del sitio, se identifican campos posibles a atributos junto con su tipo de dato y candidatos a llaves primarias y foráneas.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/b8f45ea5ce292877a7551f965fba84c702971639/ImgPack/diagrama%20relacional.PNG)

***
## DIAGRAMA DE COMPONENTES
Los diagramas de componentes se utilizan para visualizar la organización de los componentes del sistema y las relaciones de dependencia entre ellos, proporcionan una visión de alto nivel de los componentes de un sistema. Estos componentes pueden ser componentes de software, como una base de datos o una interfaz de usuario o bien componentes de hardware como una unidad de negocio, como es en este ejemplo.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/b8f45ea5ce292877a7551f965fba84c702971639/ImgPack/diagrama%20de%20componentes.png)
***
## DIAGRAMA DE ESTADOS
Se define como un modelo de comportamiento que consiste en acciones y estados o transiciones a otros estados, este diagrama proporciona un estado inicial y uno final, así como al menos un estado intermedio para cada objeto. El diagrama de estado permite, de este modo, representar el ciclo de vida completo de cualquier sistema, subsistema o componentes.

### Usuario

A continuación, se establece el diagrama de estados del Usuario en el se muestran las acciones que deberá realizar dentro del sitio para lograr acceder al sitio. Se muestra tanto para usuarios potenciales, como para el usuario gestor.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/b8f45ea5ce292877a7551f965fba84c702971639/ImgPack/diagrama%20de%20estados.png)

### Administrador 

Se presenta en el siguiente diagrama de estado, las acciones que realizara el administrador desde la inicialización del sistema, dar de alta los productos, revisar los pedidos y realización de envíos.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/b8f45ea5ce292877a7551f965fba84c702971639/ImgPack/diagrama%20de%20estadosAD.png)

***
## DIAGRAMA DE DESPLIEGUE

Esta muestra la arquitectura de ejecución de un sistema, incluyendo nodos como entornos de ejecución de hardware o software, y el middleware que los conecta, los diagramas de despliegue se utilizan normalmente para visualizar el hardware y el software físico de un sistema. En el sistema que se esta desarrollando que es el sitio web, tenemos como componentes de servidor a PHP, HTML y como gestor de base de datos MySQL. Como componentes físicos para hacer posible la visualización del sitio tenemos el dispositivo del Administrador, dispositivo del Cliente y dispositivos de proveedores para realizar el abastecimiento del establecimiento.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/b8f45ea5ce292877a7551f965fba84c702971639/ImgPack/diagrama%20de%20despliegue.png)
***
## MODELO VISTA CONTROLADOR
Modelo-vista-controlador es un patrón de arquitectura de software, que separa los datos y principalmente lo que es la lógica de negocio de una aplicación de su representación y el módulo encargado de gestionar los eventos y las comunicaciones.

### El modelo 
Contiene una representación de los datos que maneja el sistema, su lógica de negocio, y sus mecanismos de persistencia, es decir, representa la información con la cual el sistema opera, gestiona todos los accesos a dicha información, tanto consultas como actualizaciones, implementando también los privilegios de acceso que se hayan descrito en las especificaciones de la aplicación como la lógica de negocio. Se encarga de enviar a la vista aquella parte de la información para que sea mostrada al usuario. Las peticiones de acceso o manipulación de información llegan al modelo a través del controlador, se compone de:

* Capa donde se trabaja con los datos.
* Acceder a la capa de almacenamiento de datos. 
* Define las reglas de la funcionalidad del sistema.
* Lleva un registro de las vistas y controladores del sistema.
* Si estamos ante un modelo activo, notificará a las vistas los cambios que en los datos pueda producir un agente externo.

### Las Vistas 
Usualmente conocidas como interfaz de usuario, que compone la información que se envía al cliente y los mecanismos interacción con éste. presenta los datos del modelo es decir la información y lógica del negocio en un formato adecuado para que este interactúe. La vista sabe cómo acceder a los datos del modelo, pero no sabe qué significa esta información o qué puede hacer el usuario para manipularla, por tanto, requiere de dicho modelo para representar como salida, se encarga de:
* Producir la visualización de las interfaces de usuario
* Tienen un registro de su controlador asociado.
* Pueden dar el servicio de actualizaciones con el fin de que sea invocado por el controlador o por el modelo.



### El Controlador 
Es el intermediario entre el Modelo y la Vista, responde a eventos del usuario e invoca peticiones al modelo cuando se hace alguna solicitud sobre la información, es decir que gestiona el flujo de información entre ellos y las transformaciones para adaptar los datos a las necesidades de cada uno. Escucha los eventos desencadenados por la vista y ejecuta el procedimiento adecuado a estos eventos.  También puede enviar comandos a su vista asociada, si se solicita un cambio en la forma en que se presenta de modelo. Su función consiste en:
* Recibe los eventos de entrada.
* Enlace entre las vistas y los modelos.
* Responde a los mecanismos que puedan requerirse para implementar las necesidades de nuestra aplicación.
* Contiene reglas de gestión de eventos. 

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/b8f45ea5ce292877a7551f965fba84c702971639/ImgPack/mvc.png)


***
## CONCLUSION

Finalmente, al haber terminado todos los procesos de la documentación en este caso del sitio web, obtenemos una interfaz gráfica, que es intuitiva, coherente, navegable y familiar para el usuario, con buenas funcionalidades, la cual podemos ir mejorando, pero sobre todo cumple con los requerimientos funcionales. Las recomendaciones establecen que el diseño de la arquitectura debe ser un proceso iterativo, esto es con el propósito de mitigar los riesgos relativos a la arquitectura y ayudar al entendimiento de los requerimientos, por ello la arquitectura presentada en este documento, debe ser iterativa con el objetivo de detectar mejoras a las soluciones expuestas. Es importante mencionar que el sitio web cumple con un sistema gestor de base de datos que se manejara en MySQL, la base de datos se diseñó con el fin de mantener la información de los usuarios de la página en orden, segura y que esta información sea confiable, evitando la redundancia de información con el fin de optimizar los procesos de información.
***

## BIBLIOGRAFIA

* Kruchten Philippe, “Architectural Blueprints—The “4+1” View Model of Software Architecture”, IEEE Software 12, 1995

* IEEE Computer Society, “IEEE Recommended Practice for Architectural Description of Software-Intensive Systems”, IEEE Std 1471-2000, 2000

* Clements P. et al. Documenting Software Architectures, Views and Beyond. Addison Wesley, 2003






