# Escenarios de calidad
A continuación listamos los escenarios de calidad detallados por atributo de calidad

## Disponibilidad

| ID                                | DIS001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Motor de Emparejamiento        | Produce una respuesta erronea      | El Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El sistema detecta esta falla y notifica al administrador de ABC  | Esto debe ocurrir el 100% de las veces  |         |          |

<br>

| ID                                | DIS002                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Motor de Emparejamiento   | Produce una respuesta erronea     | El Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El sistema detecta esta falla y se envía a un log  | Esto debe ocurrir el 100% de las veces  |         |          |
  
<br>
 
| ID                                | DIS003                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Motor de Emparejamiento    | Produce tres respuestas erróneas consecutivas    | El Sistema       | Operacion normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se activa el componente alterno y se remueve el componente en falla.   | Esto debe ocurrir el 100% de las veces  |         |          |

<br>

| ID                                | DIS004                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Motor de Emparejamiento    | Produce una respuesta errónea    | El Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El sistema enmascara el error y sigue funcionando con normalidad  | Esto debe suceder el 100% de las veces  |         |          |

<br>

| ID                                | DIS005                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Motor de Emparejamiento    | Produce una respuesta errónea    | El Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El sistema debe reintentar obtener una respuesta correcta por lo menos 3 veces  | Esto debe suceder el 100% de las veces  |         |          |

<br>

## Escalabilidad

| ID                                | ESC001                                        | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Sistema    | Procesar las pruebas de los aspirantes    | El Sistema       | Operacion normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se generan satisfactoriamente los resultados de las calificaciones  | Se debe poder pasar de procesar 30 usuarios por minuto a 100 usuarios por minuto hasta por 60 minutos  |         |          |

<br>

| ID                                | ESC002                                        | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Usuario    | Inicio de sesión    | El Sistema       | Operacion normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El usuario ingresa al sistema satisfactoriamente.  | Se debe poder pasar de procesar 1000 usuarios por segundo a 10,000 usuarios por segundo hasta por 10 minutos  |         |          |

<br>

| ID                                | ESC006                                        | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Responsable de pruebas de ABC    | cuando se programe un equipo para realizar pruebas en la nube,    | El Sistema       | dado que el sistema opera normalmente |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se generan satisfactoriamente los resultados de las calificaciones  | Se debe poder pasar de procesar 30 usuarios por minuto a 100 usuarios por minuto hasta por 60 minutos  |         |          |

<br>

## Latencia

| ID                                | LAT001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Candidato    | Responde correctamente a una pregunta    | El Sistema       | Operacion normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se recalcula el nivel de dificultad de la siguiente pregunta correctamente.  | Debe ocurrir en menos 0.5 segundos  |         |          |

<br>

| ID                                | LAT002                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Un Candidato  | Responde una pregunta    | Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| La pregunta se evalúa satisfactoriamente.  | Debe realizarse en menos de 0.3 segundos.  |         |          |

<br>

## Integridad

| ID                                | INT001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Empresa   | Guardar información de registro de la empresa   | Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Los datos guardados corresponden a los digitados en el formulario de registro  | Debe suceder el 100% de las veces  |         |          |

<br>

| ID                                | INT002                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Empresa   | Guardar información de los recursos de un proyecto   | Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Solo la empresa autorizada puede modificar su contenido  | Debe suceder el 100% de las veces  |         |          |

<br>

| ID                                | INT003                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Candidato | Registrar las respuestas de las pruebas técnicas y psicológicas   | Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Únicamente el motor calcula la calificación y guarda los resultados correctamente.  | Debe suceder el 100% de las veces  |         |          |

<br>

## Modificabilidad

| ID                                | FAM001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Desarrollador    | Adicionar o cambiar nuevos algoritmos de analítica basados en aprendizaje de máquina e inteligencia artificial para la clasificación de los candidatos    | Componente Clasificación de Candidatos       | Tiempo de desarrollo. |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Realizar modificación exitosamente  | Debe suceder en máximo 2 horas  |         |          |

<br>

| ID                                | FAM002                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Desarrollador   | Agregar o modificar nuevos tipos de pruebas para nuevas tecnologías o versiones de productos   | Componente de Pruebas Practicas       | Tiempo de desarrollo |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El tipo de prueba es implementada correctamente.  | Debe suceder en máximo 1 hora  |         |          |

<br>

## Confidencialidad

| ID                                | CON001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Candidato    | Modificar el resultado de una prueba técnica y psicológica    | Sistema       | Bajo Ataque |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se detecta el acceso no autorizado y se registra en un log de eventos  | Debe suceder en menos de 3 segundos.  |         |          |

<br>

| ID                                | CON002                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Administrador de pruebas   | Creación de una prueba y su infraestructura con permisos incorrectos   | Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Notificar al administrador de la prueba el error  | Debe suceder en menos de 10 minutos  |         |          |

<br>

| ID                                | CON003                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Empresa    | Enviar información de los recursos de un proyecto    | Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Solo la empresa autorizada puede ver su contenido  | Debe suceder el 100% de las veces  |         |          |

<br>

| ID                                | CON004                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Empresa     | Consultar la información de los proyectos registrados    | Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Solo la empresa autorizada puede visualizarlos.  | Debe suceder el 100% de las veces  |         |          |

<br>







