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




