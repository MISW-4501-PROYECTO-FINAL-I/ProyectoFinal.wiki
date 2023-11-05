# Pruebas de Usabilidad
Destacamos varios patrones de diseño y características que mejoran la usabilidad y la experiencia del usuario en la aplicación, tanto en la versión web como en la versión móvil.

* Retroalimentación de entrada
* Patrón de alternar colores en las filas de la tabla
* Visibilidad del estado del sistema
* Menú de acordeón en la vista de detalle de una prueba
* Retroalimentación de entrada en la aplicación móvil
* Diseño minimalista y uso de estándares conocidos

## Pruebas de usabilidad aplicación Web

Como se muestra en la imagen, aplicamos el **patrón de retroalimentación de entrada** que permite la prevención de errores y dar visibilidad del estado del sistema. En este caso en particular se muestra al usuario los errores para cada uno de los inputs del formulario.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/21da35f3-b73a-469a-8505-c732364a0e91)

Igualmente, se muestran alertas que permiten notificar al usuario el cambio o estado de una acción en concreto, como la creación exitosa de un proyecto.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/b1806f83-d53b-4669-a064-24c431a46e3c)

Por otra parte, se implementó el **patrón alternar colores en las filas** que permite separar visualmente las filas de aspecto similar en tabla que lista las entrevistas del usuario para identificar los valores de cada fila

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/b49b1603-73c8-4761-be76-3706b01f25a2)

En todas las vistas se implementó el **patrón visibilidad del estado del sistema** que permite al usuario identificar en dónde se encuentra ubicado mientras navega por las diferente opciones. Como se observa en la figura, el usuario se encuentra posicionado en la ruta Home -> Proyectos-> Editar proyecto, permitiendo volver facilmente a una ubicación anterior.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/2bc2beb1-9dee-4e5b-8de4-8e0df361eb9a)

## Pruebas de usabilidad aplicación Móvil

En la vista de detalle de una prueba, se utilizó un menú de acordeón para agrupar las preguntas de una prueba. En caso de que el usuario despliegue (4) el acordeón, ve el detalle de la pregunta con sus opciones de respuestas (3). Por su parte, en el header del acordeón se muestra un icono de check de color verde que le indica al usuario si la pregunta fue correcta (1) o un icono de equis (x) de color rojo si la pregunta fue fallada (2), sin necesidad de expandir el detalle. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/ab190356-e7cd-4ebf-80fc-9167e82fe311)

Así como en la aplicación web, en la aplicación móvil se aplicó el **patrón retroalimentación de entrada** que premite prevenir errores al diligenciar información en los diferentes formularios, en este caso, al agrega una experiencia laboral.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/cfcae3aa-e953-4422-834d-5438aa093ba9)

Por último, se menciona que se utilizó un **diseño y estetica minimalista** y se tuvo en cuenta el uso de _estandares conocidos_, que permite al usuario operar la aplicación mediante tabs tanto en el menú principal (2) como en el detalle de su información (1). También se dispuso de un botón flotante para acceder rápidamente a la creación de un recurso (4). Desde todas las vistas o pantallas, se tiene acceso al menú principal (3) en la parte superior izquierda, o desplazando de izquierda a derecha en cualquier parte tactil de la aplicación. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/23879311-f816-4d6a-a5da-b9fd95d4923a)