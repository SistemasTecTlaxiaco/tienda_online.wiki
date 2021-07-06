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


