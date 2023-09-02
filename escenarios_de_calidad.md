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

## Latencia

| ID                                | LAT001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Candidato    | Responde correctamente a una pregunta    | El Sistema       | Operacion normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se recalcula el nivel de dificultad de la siguiente pregunta correctamente.  | Debe ocurrir en menos 0.5 segundos  |         |          |

<br>

| ID                                | INT008                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Un Candidato  | cuando se registre un candidato    | El Sistema       | en operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| quiero que la información del candidato se replique de forma automática en los diferentes componentes del sistema de ABC  | Esto debe ocurrir el 100% de las veces  |         |          |

<br>

| ID                                | FAM009                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Como directora de selección y contratación    | cuando necesite agregar o modificar nuevos tipos de pruebas para nuevas tecnologías o versiones de productos    | El Sistema       | dado que el sistema opera normalmente |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| quiero que el sistema sea fácil de modificar, asegurando un proceso ágil y eficiente, para mantener el sistema al día con los avances tecnológicos y las novedades del mercado laboral  | Estos cambios deberán realizarse en un plazo máximo de 1 hora  |         |          |

<br>

| ID                                | FAM010                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Como directora de selección y contratación   | cuando se requiera adicionar o cambiar nuevos algoritmos de analítica basados en aprendizaje de máquina e inteligencia artificial para la clasificación de los candidatos    | El Sistema       | dado que el sistema opera normalmente |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| quiero que el sistema sea fácil de modificar, para seleccionar a los candidatos más adecuados de manera eficiente y efectiva, además, asegurará que podamos mantenernos a la vanguardia en las prácticas de evaluación de candidatos  | Estos cambios deberán realizarse en un plazo máximo de 2 horas  |         |          |

<br>

| ID                                | FAM011                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Como directora de contratación    | cuando necesite trabajar con empresas sujetas a regulaciones laborales diferentes y gestionar múltiples monedas y tasas de cambio    | El Sistema       | dado que el sistema opera normalmente |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| quiero que el sistema permita configurar y ajustar las reglas contables y legales según los requisitos de su región, además de poder manejar las diferencias de moneda y tasas de cambio de manera eficiente, para garantizar una gestión precisa y transparente de nuestras operaciones, sin importar las diferencias en las regulaciones laborales y las divisas utilizadas  | Esto deberá ocurrir el 100% de las veces  |         |          |

<br>

| ID                                | CON012                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Los Usuarios    | cuando se accedan a los datos como pruebas técnicas y psicológicas    | El Sistema       | en operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| quiero que solo puedan ser consultados por las personas autorizadas de ABC  | Esto debe ocurrir el 100% de las veces  |         |          |

<br>

| ID                                | CON013                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Administrador de pruebas   | cuando programe un equipo de trabajo para llevar a cabo una prueba   | El Sistema       | dado que el sistema opera normalmente |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| quiero que la creación automática de la infraestructura necesaria incluya la asignación precisa de permisos y depósitos de código, garantizando la confidencialidad de la información sensible para asegurar que los candidatos tengan acceso solo a los recursos necesarios y reducirá el riesgo de filtración de datos confidenciales, brindando un entorno seguro y controlado para las pruebas  | Esto deberá ocurrir el 100% de las veces  |         |          |

<br>

| ID                                | USA014                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Usuario de la herramienta   | cuando desee configurarla en un idioma de mi preferencia    | El Sistema       | dado que el sistema opera normalmente |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| quiero que el proceso de cambio de idioma sea sencillo e intuitivo, para que pueda utilizar la herramienta en el idioma con el que me siento más cómodo  | Esto deberá ocurrir el 100% de las veces  |         |          |

<br>

| ID                                | USA015                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Responsable de diseño de sistemas    | cuando esté diseñando el nuevo sistema de gestión de intermediación de recursos calificados en TI para ABC    | El Sistema       | dado que el sistema opera normalmente |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| quiero garantizar que la experiencia del usuario evite la redigitación de información, para mejorar la consistencia y precisión de los registros, lo que a su vez mejorará la calidad general de la información  | Esto deberá ocurrir el 100% de las veces  |         |          |

<br>

| ID                                | CAL016                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Analista de recursos técnicos    | cuando esté ingresando los detalles de un recurso técnico en el nuevo sistema    | El Sistema       | dado que el sistema se encuentra en operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| quiero que el sistema me ayude a describir de manera completa las habilidades y conocimientos en tecnología, así como las habilidades blandas, personalidad y conocimientos en idiomas de cada candidato, para asegurar que la información proporcionada sea más completa y específica, mejorando la calidad de los perfiles de los candidatos y facilitando la coincidencia con las oportunidades laborales adecuadas  | Esto deberá ocurrir el 100% de las veces  |         |          |

<br>

| ID                                | EFI017                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Responsable de operaciones    | cuando esté gestionando el registro de horas, la generación de cuentas de cobro y los pagos a las personas;     | El Sistema       | dado que el sistema se encuentra en operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| deseo que el sistema automatice estos procesos tanto como sea posible para que los procedimientos se realicen de manera rápida y eficiente, evitando demoras y errores en la facturación y los pagos  | el 100% de las veces  |         |          |

<br>

| ID                                | EFI018                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Los Usuarios    | cuando se realice la calificación de una pregunta correcta    | El Sistema       | dado que el sistema opera normalmente |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| quiero que la siguiente pregunta tenga mayor dificultad, para poder evaluar mejor al aspirante, esto debe suceder en menos de 0.5 segundos  | el 100% de las veces  |         |          |

<br>

| ID                                | REN019                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Un candidato   | cuando se esté realizando la calificación de una prueba    | El Sistema       | dado que el sistema opera normalmente |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| quiero que se realice la evaluación de una pregunta en menos de 0.3 segundos  | el 100% de las veces  |         |          |

<br>






