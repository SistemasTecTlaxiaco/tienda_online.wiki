# PRACTICA FRONT END

### INDICE

INTRODUCCION	

OBJETIVO	

MATERIALES	

DESARROLLO	

METODOLOGÍA SCRUM	

HISTORIA DE USUARIO	

APLICACIÓN WEB RESPONSIVA	

MODELO VISTA CONTROLADOR	

VISTAS- Head	

VISTAS -Index	

VISTAS -Fooder	

LOGIN	

GitHub y Heroku	

RESULTADOS	

CONCLUSIÓN	


## INTRODUCCION
Dentro del siguiente documento se presenta el reporte de practica de la creación Front End del login diseñado para la pagina web que se esta desarrollando, como sabemos el login es un sistema de registro que han implantado en la mayoría de las páginas web, blog, foros y demás aplicaciones, gracias a este sistema, el usuario tiene la posibilidad de registrarse en el sitio a través de alguna red social, así las empresas pueden utilizar estos datos para que los procesos de comunicación tengan más valor y sean personalizados. Para el diseño es de suma importancia crear diseños responsivos los cuales se adaptan a los dispositivos en los que se ingrese al sitio ya sean móviles, tabletas, pc., es de suma importancia crear un diseño coherente y familiar para que el usuario comprenda la forma correcta en la que debe rellenar el formulario, otro gran punto a tomar en cuenta es la validación de la información que se ingresa en los registros, con el fin de mantener información confiable.

## OBJETIVO
Diseñar, codificar, validar el login de un sistema que sea responsivo, emplear el modelo vista controlador, diseñar y mejorar el mockup.

## MATERIALES
•	Editor de código

•	Laptop

•	Internet

•	Git Hub

## DESARROLLO
### METODOLOGÍA SCRUM
Como sabemos la metodología SCRUM es un marco de trabajo que se utiliza dentro de equipos que manejan proyectos complejos. Es decir, se trata de una metodología de trabajo ágil que tiene como finalidad la entrega de valor en períodos cortos de tiempo y para ello se basa en tres pilares: la transparencia, inspección y adaptación.

 El sprint planning es fundamental para nosotros como equipo ya que es ene donde planeamos las actividades que se realizaran tomando en cuenta siempre los requisitos con los que debemos cumplir, se definen tiempos, métodos y para cada una de las actividades. Dentro de la siguiente lista de Product Backlog se establecen las actividades y tiempos en los que se deben cumplir.
			
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/ec02fd21f360cf0f071806f41541a90a4831d265/ImgPack/metodologia%20scrum.PNG)


### HISTORIA DE USUARIO

Una historia de usuario es la unidad de trabajo más pequeña en un marco ágil. Es un objetivo final, no una función, expresado desde la perspectiva del usuario del software. Una historia de usuario es una explicación general e informal de una función de software escrita desde la perspectiva del usuario final o cliente.

Las historias encajan perfectamente en marcos ágiles como scrum y kanban. En el scrum, las historias de los usuarios se añaden a los sprints y se "queman" a lo largo del sprint. Los equipos de kanban introducen las historias de usuario en su backlog y las ejecutan siguiendo su flujo de trabajo. Es este trabajo sobre las historias de usuario lo que ayuda a los equipos de scrum a mejorar en la estimación y planificación del sprint.

Realizar el diseño Front End responsivo del login, crear la hoja de estilos, dar diseño al formulario, la programación de Back End conectarlo con la base de datos, validar formularios con el modelo vista controlador y el trabajo de probar que funcione correctamente se calcula que con 24hrs se podría cumplir esta labor de login y todos los aspectos que involucra.

Como sabemos es de suma importancia tomar en cuenta los requisitos funcionales que se establecieron previamente, esto con el fin de satisfacer las necesidades del usuario y hacer más funcional la página. Esta debe contener elementos coherentes que ayuden al usuario a entender cómo funciona y que sea agradable a la vista.

Dentro de nuestro equipo de trabajo se trabajan 4hrs diarias, destinando 1 día para el acondicionamiento de la base de datos, 2 días para la programación Front End, 2 días para la programación Back end y un día para Test, y realizar modificaciones.

Contemplando que en 2hrs se realiza el diseño de una hoja de estilo, se cuantifican 12 punto de historias.

### APLICACIÓN WEB RESPONSIVA
El diseño web responsivo es uno de los temas más actuales del desarrollo web Su configuración gráfica se ajusta durante el proceso de la carga a las posibilidades de los terminales, con el objetivo de que la página ofrezca a todos los usuarios un grado similar de visibilidad y usabilidad, es decir se trata de redimensionar y colocar los elementos de la web de forma que se adapten al ancho de cada dispositivo permitiendo una correcta visualización y una mejor experiencia de usuario.

El tamaño y definición de las diferentes pantallas es el criterio principal, aunque la diversidad de métodos de entrada disponibles, como por ejemplo la pantalla táctil o el ratón, así como el ancho de banda de la conexión a Internet, también son aspectos importantes que deben tenerse en cuenta en el diseño web responsivo.

El diseño responsivo permite reducir el tiempo de desarrollo, evita los contenidos duplicados, y aumenta la viralidad de los contenidos ya que permite compartirlos de una forma mucho más rápida y natural.

Uno de los grandes problemas que nos encontramos cuando hacemos una auditoría es que en los diseños responsive no se diferencia a nivel de servidor la carga de elementos. Esto es un gran problema en la carga de página ya que al hacer la web responsive se cargan exactamente los mismos recursos que para tu web de escritorio.

Dentro del desarrollo de la página web para resolver esta problemática se implementa el código en css en media queries, estas son útiles cuando deseas modificar tu página web o aplicación en función del tipo de dispositivo o de características y parámetros específicos como la resolución de la pantalla o el ancho del viewport del navegador. 

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/ec02fd21f360cf0f071806f41541a90a4831d265/ImgPack/s3.PNG)

Dentro del diseño de login en cabecera se hace el llamado a la hoja de estilo donde se definen las dimensiones del diseño para cualquier otro dispositivo. Con el fin de que el diseño no se distorsione.
 
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/ec02fd21f360cf0f071806f41541a90a4831d265/ImgPack/s4.png)

### MODELO VISTA CONTROLADOR
La rama de la ingeniería del software se preocupa por crear procesos que aseguren calidad en los programas que se realizan y esa calidad atiende a diversos parámetros que son deseables para todo desarrollo, como la estructuración de los programas o reutilización del código, lo que debe influir positivamente en la facilidad de desarrollo y el mantenimiento.

Los ingenieros del software se dedican a estudiar de qué manera se pueden mejorar los procesos de creación de software y una de las soluciones a las que han llegado es la arquitectura basada en capas que separan el código en función de sus responsabilidades o conceptos.

**Las capas se clasifican de la siguiente manera:**

**Modelos**

Es la capa donde se trabaja con los datos, por tanto, contendrá mecanismos para acceder a la información y también para actualizar su estado. Los datos los tendremos habitualmente en una base de datos, por lo que en los modelos tendremos todas las funciones que accederán a las tablas y harán los correspondientes selects, updates, inserts, etc.

**Vistas**

Las vistas, como su nombre nos hace entender, contienen el código de nuestra aplicación que va a producir la visualización de las interfaces de usuario, o sea, el código que nos permitirá renderizar los estados de nuestra aplicación en HTML. En las vistas nada más tenemos los códigos HTML y PHP que nos permite mostrar la salida.

**Controladores**

Contiene el código necesario para responder a las acciones que se solicitan en la aplicación, como visualizar un elemento, realizar una compra, una búsqueda de información, etc.

Como podemos analizar las capas dentro de las vistas es en donde se codifica la parte Front End, en ella se crea la interfaz de usuario esta no obstante de cumplir los requerimientos ya solicitados debe contar con las características de una buena interfaz gráfica, que sea coherente, navegable, familiar y responsiba para el usuario, para el diseño Front End del Login se emplea código en HTML, Hojas de estilo y CSS.


### VISTAS- Head
 Dentro de la carpeta de vistas se crea una carpeta de Login, dentro de las cuales almacenara todas las vistas del Login, dentro de este archivo se crea el diseño, se comienza a definir con ayuda de la etiqueta meta la compatibilidad con el navegador, se define de igual forma la compatibilidad de que este diseño sea responsivo, ya que debemos recordar que uno de los principales requerimientos es que debe ser responsivo, se define el template color, dentro del cual se define el color que cargara dentro de los dispositivos móviles, de igual forma se crean los links para definir el favicon, de igual forma se hace el llamado de las hojas d estilo las cuales son las responsables de darle formato. 

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/ec02fd21f360cf0f071806f41541a90a4831d265/ImgPack/s5.png)

Seguido a esto se define la barra de menú, se hace la inserción de imágenes, las clases definidas hacen referencia a las hojas de estilo que definen el diseño, y se definen las categorías de la barra principal.
 
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/ec02fd21f360cf0f071806f41541a90a4831d265/ImgPack/s6.png)

### VISTAS -Index
Dentro de la pagina principal podemos observar la estructura creada con html y hojas de estilo, donde se realiza la inserción de imágenes, se hace referencia a clases que se encuentran en hojas de estilo, en esta parte se hace uso de PHP con el cual nos ayuda a hacer la llamada de la cabecera y el pie de pagina esto con el fin de no tener redundancia de código de esta forma nuestra pagina es mas ligera y evitar errores.
 
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/ec02fd21f360cf0f071806f41541a90a4831d265/ImgPack/s7.png)

### VISTAS -Footer
Dentro del archivo de footer se define la estructura del diseño de código, la inserción de imágenes etiquetas de texto, se emplean listas desordenadas, las hojas de estilo hacen referencia a esta sección de código.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/ec02fd21f360cf0f071806f41541a90a4831d265/ImgPack/s8.png)

### LOGIN
Dentro del siguiente código se hace uso de clases que corresponden  a la hoja de estilos que se diseñó previamente, también se hace uso de las vistas creadas esto con el fin de tener una mejor estructura del login, se hace uso de la inserción de un vector, se define la estructura del formulario en el cual se solicita, el correo, nombre de usuario, contraseña, se crean los botones para iniciar sesión, registrarse, con el form que se crea se define la llamada al controlador y se define el método post, este nos servirá para poder hacer el llamado a los controlador.
 
En esta sección tambien se debe realizar la importación de los archivos de animación, librerías, y se debe agregar código php con el cual se manda a llamar a la función media, y se concatena el directoria para que pueda encontrar los archivos. Se hace el llamado del controlador en donde se colocaron las funciones.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/ec02fd21f360cf0f071806f41541a90a4831d265/ImgPack/s9.png)


***

# PRACTICA BACK END

## INDICE

INTRODUCCION	

OBJETIVO	

MATERIALES	

DESARROLLO	

MVC	

LOGIN CONTROLADOR	

LOGIN CONTROLADOR FUNCIONES SEGURIDAD	

SEGURIDAD Y ENCRIPTACIÓN	

LOGIN MODELO -VALIDACION	

BASE DE DATOS	

GitHub y Heroku	

RESULTADOS	

CONCLUSION	

***
## INTRODUCCION
A continuación, se presenta el reporte de practica de la programación back end que se empleó para lograr conectar la interfaz gráfica diseñada en html y php, con la base de datos, de igual forma se describe el código empleado para realizar la validación del formulario de inicio de sesión y registro de usuario, dentro del reporte se detalla la estructura modelo vista controlador, como sabemos este modelos permite clasificar la arquitectura del diseño en tres principales categorías la primera de ellas es el modelo dentro del cual se trabaja con los datos, con la información que tiene almacenada en la base de datos, la siguiente categoría es la vista dentro de la cual podemos encontrar la interfaz de usuario, para diseñar esta interfaz debemos tomar siempre en cuenta que debe se coherente, navegable, familiar para el usuario, la última categoría son los controladores, dentro de los cuales se encuentra el código para lograr realizar las acciones.




## OBJETIVO
Estructurar la base de datos, validar campos de login, empleando el modelo vista controlador.

## MATERIALES
•	Editor de código

•	Laptop

•	Internet

•	Git Hub

## DESARROLLO
### MVC
La rama de la ingeniería del software se preocupa por crear procesos que aseguren calidad en los programas que se realizan y esa calidad atiende a diversos parámetros que son deseables para todo desarrollo, como la estructuración de los programas o reutilización del código, lo que debe influir positivamente en la facilidad de desarrollo y el mantenimiento.
Los ingenieros del software se dedican a estudiar de qué manera se pueden mejorar los procesos de creación de software y una de las soluciones a las que han llegado es la arquitectura basada en capas que separan el código en función de sus responsabilidades o conceptos. 

**Modelos**

Es la capa donde se trabaja con los datos, por tanto, contendrá mecanismos para acceder a la información y también para actualizar su estado. Los datos los tendremos habitualmente en una base de datos, por lo que en los modelos tendremos todas las funciones que accederán a las tablas y harán los correspondientes selects, updates, inserts, etc.

**Vistas**

Las vistas, como su nombre nos hace entender, contienen el código de nuestra aplicación que va a producir la visualización de las interfaces de usuario, o sea, el código que nos permitirá renderizar los estados de nuestra aplicación en HTML. En las vistas nada más tenemos los códigos HTML y PHP que nos permite mostrar la salida.

En la vista generalmente trabajamos con los datos, sin embargo, no se realiza un acceso directo a éstos. Las vistas requerirán los datos a los modelos y ellas se generará la salida, tal como nuestra aplicación requiera.


**Controladores**

Contiene el código necesario para responder a las acciones que se solicitan en la aplicación, como visualizar un elemento, realizar una compra, una búsqueda de información, etc.

### LOGIN CONTROLADOR
Dentro de la carpeta de controllers crearemos un archivo en el cual definimos la clase Login y definimos que hereda de Controllers, posterior se define un método constructor dentro del cual se inicializa la variable de SESSION.

Dentro de la función login se crea el array que se enviara a la vista, definimos las etiquetas que nos ayudaran a identificar, dentro del page_function_js, se define el nombre del archivo que pose las funciones que corresponden a la vista del controlador. Y por ultimo se hace el llamado de la vista login.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/5b8beda16826e283f76fd7a7774df092938a3ab9/ImgPack/b1.png)

### LOGIN CONTROLADOR FUNCIONES SEGURIDAD
Dentro del archivo functions_log.js, se define el evento en donde se valida que exista el formulario de login, si existe se crea una variable que es la responsable de indicar que existe un evento, dentro de esta función se pasa como parámetro el evento, dentro de las sentencias let se manda a llamar el id de los campos del formulario, y con .value se obtiene el valor de los campos. 

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/09ea56e7d2c291ff51f8abc80bfc551297328fac/ImgPack/back.PNG)

Con el condicional if definimos una validación en la cual se establece que, si el formulario se encuentra vacío, se mostrara un mensaje al usuario para que rellene los campos. De lo contrario es decir si los campos estan rellenados, se mandaran los datos al controlador, se definen variables para crear el objeto, se define la ruta, se concatena el login el cual se dirige al método login user.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/09ea56e7d2c291ff51f8abc80bfc551297328fac/ImgPack/b3.png)

### SEGURIDAD Y ENCRIPTACIÓN
La encriptación de datos o cifrado de archivos es un procedimiento mediante el cual los archivos, o cualquier tipo de documento, se vuelven completamente ilegibles gracias a un algoritmo que desordena sus componentes. Así, cualquier persona que no disponga de las claves correctas no podrá acceder a la información que contiene.

SHA256 significa Algoritmo de Hash Seguro de 256 bits y se utiliza para la seguridad criptográfica. Los algoritmos de hash criptográfico generan hashes irreversibles y únicos. Cuanto mayor sea la cantidad de hashes posibles, menor será la probabilidad de que dos valores creen el mismo hash.

Dentro del controlador en el método loginUser, recibe la información que se envía desde el formulario, dentro de post podemos verificar que los datos se obtienen correctamente, sin embargo, para corroborar este hecho se realiza la validación en donde si algún dato se pierde o no cumple con la estructura, se envía un mensaje de error, de lo contrario se crean las variables para almacenar los datos que se reciben. Dentro de password con “SHA256”, se realiza la encriptación y se le pasa como parámetro la cadena de texto que se obtiene del campo de contraseña. Por último, se manda al archivo de login User que estará en la carpeta modelo, el usuario y la contraseña.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/09ea56e7d2c291ff51f8abc80bfc551297328fac/ImgPack/b4.png)

Ahora se valida si la varible esta vacia, si lo esta se crea un array en donde se almacen el mensaje de que alguno de los datos esta erroneo, y se valida si el registro fue encontrado, debe de devolver el valir del status que seria 1, si el status se encuentra en 0 se mostrar el mensaje de que el usuario esta inactivo. Si la coneccion es corresta se define el mesaje ok, por utltimo se convierte en estructura JSON los valores que se han comprobado y este se devuelve al archivo de funciones.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/09ea56e7d2c291ff51f8abc80bfc551297328fac/ImgPack/b4.png)

### LOGIN MODELO -VALIDACION
Dentro del archivo como primer paso se definen una clase de nombre LoginModel que hereda de Mysql, con el fin de poder tener acceso a la base de datos, se define como privado el ID de usuario, nombre de usuario, contraseña y token. 

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/09ea56e7d2c291ff51f8abc80bfc551297328fac/ImgPack/b6.png)

Se crea el método que se invoca en el controlador que corresponde a loginUser, y recibe como parámetro al usuario, y a la contraseña, a las variables que definimos como privadas se le asigna respectivamente los valores que recibe, se crea la variable sql esta posee el valor de una consulta la cual ejecutara en la base de datos, esta consulta seleccionara en la tabla persona al usuario que tenga el mismo id que se ingresó y comprueba que el correro ingresado sea equivalente al que se tiene registrado.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/09ea56e7d2c291ff51f8abc80bfc551297328fac/ImgPack/b7.png)


### BASE DE DATOS
Para esta pagina web se crea la base de datos db_tiendavirtual dentro de la cual se definien tas tablas necesarias que se empleara para almacenar la información correspondiente de usuarios, productos, categorías, pedidos. Todas tablas cuentan con identificadores que nos permite identificar y relacionar estas tablas.
 
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/09ea56e7d2c291ff51f8abc80bfc551297328fac/ImgPack/b8.png)


Dentro del entorno de MySQL se crea una base de datos en la cual se crea la tabla de personas, esta tabla tendrá las columnas de nombre, correo y contraseña,  se define el id como llave primaria y auto incrementable, debemos recordar que el id es el identificador de cada registro.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/09ea56e7d2c291ff51f8abc80bfc551297328fac/ImgPack/b9.png)
 

Al realizar el ingreso a la base de datos podemos verificar que los datos se almacenan en la tabla correspondiente, es importante verificar que dentro de la base de datos la contraseña no se visualiza, si no que se almacena encriptada gracias a SHA256.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/09ea56e7d2c291ff51f8abc80bfc551297328fac/ImgPack/b10.PNG)

***
## GitHub y Heroku
Los servicios en la nube pueden suministrarse rápidamente con un mínimo esfuerzo de gestión por parte de la empresa, pues la logística de la administración de estos servicios está distribuida y funciona desde internet. La nube es una opción atractiva para las empresas con diversas necesidades.
Para iniciar con Heroku creamos una cuenta, una vez realizadas todas las configuraciones creamos un nuevo proyecto. Este proyecto estará conectado con github. 
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/H1.PNG)

Se proporciona la autorización a heroku para que se pueda conectar con github, en donde se tiene almacenado nuestro proyecto.
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/H2.png)

Como medida de seguridad se ingresa la contraseña donde para confirmar el acceso a github.
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/H3.png)

Seleccionamos nuestro repositorio desde nuestra organización.
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/H4.PNG)

Se realiza el deploy con la rama principal que es donde se aloja nuestro proyecto. 
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/H5.png)

Una vez que la rama ha sido cargada damos clic en view para ver nuestro alojamiento. 
![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/H6.PNG)


***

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
