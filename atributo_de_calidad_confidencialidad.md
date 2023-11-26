# Confidencialidad

## ASR CON002: Creación de una prueba con permisos incorrectos

### Enunciado del ASR

| ID                                | CON002                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Administrador de pruebas   | Creación de una prueba con permisos incorrectos   | Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Notificar al usuario el error en la creación de la prueba  | Debe suceder en menos de 10 minutos  |         |          |


### Historia de Arquitectura

* [HA ABCJ-80: Creación de pruebas](https://proyecto-final-15.atlassian.net/browse/ABCJ-80)

### Historia de Usuario

* [HA ABCJ-128: Creación de pruebas](https://proyecto-final-15.atlassian.net/browse/ABCJ-128)

### Punto de sensibilidad

Este punto de sensibilidad es crucial, el sistema debe manejar situaciones inusuales relacionadas con los permisos. Un error en esta área podría tener implicaciones de seguridad o funcionales significativas.

Por lo tanto, para este caso en particular, el punto de sensibilidad es la manipulación incorrecta de permisos durante la creación de una prueba por parte del administrador. Al identificar y probar este comportamiento debe notificarse en pantalla el error

### Estrategia de solución

Se crea el microservicio de Users el cual expone un servicio que retorna dado un token de autorización el cual retorna el dato del rol del usuario registrado

La creación de un sistema de gestión de usuarios (MS de usuarios) para validar el acceso y perfilar a los usuarios en una aplicación o sistema tiene varios beneficios como: 

Control de Acceso: Permite definir roles y permisos para cada usuario, asegurando que solo tengan acceso a las funciones y datos necesarios para realizar sus tareas.

Administración Eficiente: Facilita la administración centralizada de cuentas de usuario. Los administradores pueden agregar, modificar o eliminar cuentas fácilmente.

Perfiles de Usuario: Permite la creación de perfiles de usuario, lo que facilita la personalización de la experiencia del usuario según sus necesidades y responsabilidades.
Configuración Individual: Los usuarios pueden personalizar su propia configuración y preferencias dentro de los límites establecidos por el sistema.

Recuperación de Contraseñas: Ofrece funcionalidades para la recuperación segura de cuentas, en caso de que un usuario olvide su contraseña.

Reutilización de Componentes: Un MS de usuarios proporciona componentes reutilizables para la gestión de identidad y acceso, lo que puede acelerar el desarrollo de nuevas aplicaciones.

Validación Centralizada: La validación centralizada reduce la posibilidad de errores y garantiza que la autenticación y la autorización se realicen de manera coherente en todo el sistema.

### Arquitectura de la solución

![diagramas_atributos_de_calidad-CON002](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/29d15a8c-25f4-48b0-b582-48139bcf43ff)

### Implementación de la solución

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/29f125ec-9471-481e-97ce-f401a10ee08f)



* Creación componente auth dentro de nuestro microservicio con la responsabilidad de gestionar la autenticación y autorización de usuarios con tokens JWT. Además, se incorpora el cifrado seguro de contraseñas y la gestión de la activación de usuarios.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/ff417146-46ad-4571-b310-ca70980326a1)


### Pruebas de la implementación

* Desde Postman podemos validar el token generado cuando se autentica un usuario en el sistema previamente registrado

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/f37d53c0-681c-449b-bfa1-0e70f7eccbcf)

* Adicional podemos consultar el endpoint correspondiente para validar usuario y rol, dado un token valido 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/5b0d3c19-7817-43a8-a372-3fc351978cda)


En el Front podemos ver en una vista muy intuitiva como hemos aplicado los beneficios mencionado con anterioridad 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/2141fb95-c8d9-4de2-95b5-09a6406394d4)

* Cuando ingresamos como candidato podemos ver como el microservicio de usuarios perfila al usuario y la opción de creación de pruebas no esta disponible para este perfil

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/0d3991ae-4572-402e-ab6b-5a0ef9e9a974)

* Cuando ingresamos como una empresa igualmente es perfilada y como tal no podrá ver opciones de pruebas ni crear una nueva

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/202f5056-dda6-4fe1-aa00-441ddd6ff0d3)

* Finalmente cuando ingresamos como empleado de ABC Jobs, son perfilados y autorizado a usar el componente de creación de pruebas 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/8bc17421-9395-4972-9788-f34cb3e36bf9)




