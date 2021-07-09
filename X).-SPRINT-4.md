# PRACTICA CASOS DE PRUEBA
## COMPLEJIDAD CICLOMÁTICA
La Complejidad Ciclomática es una métrica del software en ingeniería del software que proporciona una medición cuantitativa de la complejidad lógica de un programa, el resultado nos muestra los distintos caminos que puede seguir una aplicación, desde su entrada hasta su salida, según los bucles y condiciones que contenga, es fundamental para la realización de pruebas de caja blanca, ya que son las pruebas que se realizan sobre las estructuras de control de flujo y buscan principalmente defectos de fiabilidad o disponibilidad, y para ello, es clave la ruta que seguirá la aplicación según las condiciones que vaya cumpliendo la ejecución. 

Unas de las más grandes ventajas para reducir la complejidad ciclomática son:
* Facilitar el mantenimiento
* Simplificar la refactorización
* Ver de forma rápida y global la calidad de tu aplicación
* Hacer más fácil la escalabilidad del proyecto

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/Grafo.png)
1. Ingresa a la página que de primera instancia visualiza el login.
1. El usuario posee una cuenta.
1. El usuario no tiene una cuenta
1. Se registra para crear una cuenta.
1. Validación de formulario de registro.
1. Encripta contraseña y Registra en la base de datos.
1. Rellena el formulario de inicio de sesión
1. Valida el formulario inicio de sesión
1. Consulta en la base de datos
1. Ingresa al sitio (fin)

## Test Rail
TestRail permite a los usuarios gestionar todos los proyectos de prueba, paquetes, secciones y casos en una sola ubicación. Los casos de prueba se pueden organizar en paquetes y jerarquías y los historiales de casos de prueba completos permiten el seguimiento de todos los cambios para garantizar la transparencia. Se pueden gestionar todos los detalles de casos de prueba, incluidos los requisitos previos, los pasos y los resultados esperados. Los casos de prueba se pueden seleccionar en función de varios filtros y los usuarios pueden ejecutar pruebas, registrar, agrupar, ordenar y filtrar resultados para enfocarse en consecuencias importantes.

Dentro de Test Rail se crea una cuenta online en donde se podrá ir evaluando la funcionalidad del Login. Dentro de esta fase se define el nombre de la organización

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/tr1.PNG)

Una vez dentro se agrega el proyecto, en esta sección se define la información, del proyecto y es importante definir que es una prueba de Login no general, de esta forma se lleva un mejor registro en caso de encontrar errores.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/tr2.png)

En la siguiente imagen se puede visualizar la creación de casos de prueba en donde se le asigna a cada una un identificador, título y opcionalmente podría ser una descripción, esto con el fin de identificar cada caso de prueba.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/tr3.png)

Dentro de cada caso de prueba se debe modificar la prioridad, estimar la frecuencia que se espera, las referencias y el tipo de automatización, esto permitirá tener definidos algunos parámetros importantes para la puntuación final.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/tr4.png)

Se evalúa cada caso, se define el estado de resultado, dentro de la ventana que se visualiza se ingresa el estado que se obtuvo cada caso, se define algún comentario que permita comprender la acción que realiza o si existiera algún error se puede escribir cual es el problema.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/tr5.png)

Una vez se termina de realizar la evaluación de los casos de prueba dentro de la pestaña de resultados podemos verificar en la gráfica el porcentaje de aceptación, esta grafica nos indica los casos aprobados, boqueados, advertencia de ejecución y fallas.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/tr6.png)

TestRail ofrece una gama de informes y métricas en tiempo real y los usuarios pueden generar informes resumidos que cubren proyectos, planes, hitos y ejecuciones, comparar resultados en múltiples configuraciones de pruebas y ejecuciones, rastrear cargas de trabajo del equipo, ejecutar informes de cobertura y trazabilidad para pruebas, requisitos y defectos, identificar pruebas fallidas.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/tablaTR.PNG)

## Reporte de error
Una vez que se detecta algún error, una falla dentro del sistema se debe de informar para que este se le encuentre una solución pronta y permita tener un proyecto de calidad y brindar al usuario una buena experiencia en el uso de nuestra página. En este caso en particular no se detecto como tal una falla que bloqueara del todo el proceso de Login, sin embargo, se identificó una irregularidad al momento de agregar el registro ya que dentro de la base de datos algunas contraseñas se encriptan y otras no, esta incidencia se asigna dentro de GitHub para que se verifique y solucione.

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/876b968671547c493b94dfb0c64feb95ca127fce/ImgPack/TRR.png)

## Reportes dentro de Test Rail

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/775ed70e3495ce61ce5c12f67998960c003f6e3d/ImgPack/Captura.PNG)

![](https://github.com/SistemasTecTlaxiaco/tienda_online/blob/775ed70e3495ce61ce5c12f67998960c003f6e3d/ImgPack/reporte.PNG)




