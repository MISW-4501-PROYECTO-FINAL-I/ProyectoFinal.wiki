# ASR
A continuación listamos los **ASR** significativos que guiaran la arquitectura del sistema a desarrollar. Son 10 escenarios de calidad seleccionados, es el resultado de priorizarlos con el árbol de utilidad y priorización de entre los escenarios de calidad candidatos.

## Atributos de calidad
- Disponibilidad
- Escalabilidad
- Confidencialidad
- Latencia
- Modificabilidad
- Integridad

## Escenarios
| ID                                | DIS001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Motor de Emparejamiento        | Produce una respuesta erronea      | El Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El sistema detecta esta falla y notifica al administrador de ABC  | Esto debe ocurrir el 100% de las veces  |         |          |

<br>

| ID                                | DIS003                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Motor de Emparejamiento    | Produce tres respuestas erróneas consecutivas    | El Sistema       | Operacion normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se detecta el componente en falla y se remueve satisfactoriamente.   | Esto debe ocurrir el 100% de las veces  |         |          |

<br>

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
| Usuario    | Inicio de sesión    | El Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El usuario ingresa al sistema satisfactoriamente.  | Se debe poder pasar de procesar 1000 usuarios por segundo a 10,000 usuarios por segundo hasta por 10 minutos  |         |          |

<br>

| ID                                | DIS004                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Motor de Emparejamiento    | Produce una respuesta errónea    | El Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El sistema enmascara el error y sigue funcionando con normalidad  | Esto debe suceder el 100% de las veces  |         |          |

<br>

| ID                                | CON002                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Administrador de pruebas   | Creación de una prueba y su infraestructura con permisos incorrectos   | Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Notificar al administrador de la prueba el error  | Debe suceder en menos de 10 minutos  |         |          |

<br>

| ID                                | LAT001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Candidato    | Responde correctamente a una pregunta    | El Sistema       | Operacion normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se recalcula el nivel de dificultad de la siguiente pregunta correctamente.  | Debe ocurrir en menos 0.5 segundos  |         |          |

<br>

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

| ID                                | INT001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Empresa   | Guardar información de registro de la empresa   | Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Los datos guardados corresponden a los que se digitó en el formulario de registro  | Debe suceder el 100% de las veces  |         |          |

<br>