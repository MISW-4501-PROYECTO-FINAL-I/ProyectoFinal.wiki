# Título del experimento
Detectar respuestas erróneas del componente Motor de Emparejamiento.

- **Propósito del experimento:** Determinar si la táctica Votación detecta el 100% de respuestas erróneas del componente Motor de Emparejamiento.

- **Resultados esperados:** El porcentaje de respuestas erróneas detectadas por el componente Validador. Se espera que el componente detecte el 100% de respuestas erróneas.

- **Recursos requeridos:** AWS(Elastic BeanStalk), Python, Flask, Base de Datos(Postgres)

- **Elementos de arquitectura involucrados:** ASR Disponibilidad DIS001 y DIS003.  Componentes Web, Validador, MotorEmparejamiento y conectores asociados. Estos elementos se encuentran en la vista funcional y de despliegue. El componente Validador busca identificar cuando el componente Motor emparejamiento falla mediante la táctica Votacion. 
- **Esfuerzo estimado:** 12 horas/hombre

# Hipótesis de diseño
- **Punto de sensibilidad:** Se busca que el componente Validador detecte las respuestas erróneas producidas por la lógica del motor el 100% de las veces. Este segundo componente se comunica con el componente “Perfiles”, encargado de la consulta de los candidatos en la base de datos con las coincidencias. A medida que crece la base de clientes el Motor de Emparejamiento puede fallar y el Validador debe garantizar que esto no ocurra.

- **Historia de arquitectura asociada:** HA005 (Motor de emparejamiento produce respuesta erronea)

- **Nivel de incertidumbre:** Medio-Bajo

# Estilos de Arquitectura  asociados al experimento
El estilo que esta involucrado en el experimento es **Microservicio**. Este estilo favorece y desfavorece algunos atributos de calidad:
### **Favorece:**
- Disponibilidad:  Puede aplicar varias tácticas de disponibilidad en este estilo de microservicios, por ejemplo, detección de fallas, votación, validador. 
- Escalabilidad: Cada microservicio es totalmente independiente 
- Modificabilidad: La aplicación no se entiende como un todo empaquetado, sino en granularidad,  elevando la alta cohesión. Logrando responsabilidades únicas y así el cumplimiento del primer principio SOLID.
### **Desfavorece:**
- Latencia: En una arquitectura de microservicios, las solicitudes a menudo deben viajar a través de la red para interactuar con diferentes microservicios. Esto puede introducir latencia en las comunicaciones, lo que puede afectar la velocidad de respuesta de la aplicación en comparación con una arquitectura monolítica donde las llamadas a funciones son locales.
- Seguridad: La seguridad en una arquitectura de microservicios puede ser más compleja debido a la necesidad de gestionar la seguridad en varios puntos de acceso y comunicaciones entre microservicios. La gestión de permisos y la autenticación pueden requerir un enfoque más cuidadoso y una mayor atención.

# Tácticas de Arquitectura asociadas al experimento
- Votación: Buscamos reducir el riesgo de errores o resultados incorrectos debido a fallas en una fuente de datos o algoritmo. Esto es esencial en un proceso de emparejamiento crítico para la selección de candidatos adecuados, representado en los componentes Validador y MotorEmparejamiento.
- Módulo dividido: separar en módulos las funcionalidades de adicionar o cambiar nuevos algoritmos de analítica de emparejamiento de candidatos vs motor de búsqueda de candidatos. Esta división en módulos cohesivos lo vemos reflejado en MotorEmparejamiento y MotorBusqueda.

# Listado de componentes involucrados en el experimento

| Componente | Propósito y comportamiento esperado | Tecnología Asociada |
|------------|-------------------------------------|---------------------|
| Web | Envía un perfil de habilidades al motor de emparejamiento con el propósito de obtener una lista de candidatos idóneos para un puesto en un proyecto. | Python, Flask, API Rest |
| Validador  | Intercepta las respuestas del motor de búsqueda para detectar una respuesta errónea | Python, Flask, API Rest |
| Microservicio MotorEmparejamiento  | Realiza una solicitud al microservicio Perfiles para que retorne los posibles candidatos y luego realiza una comparación para establecer cuáles candidatos son los más apropiados (umbral de compatabilidad) para el perfil de habilidades solcitado para que de esta manera las empresas continúen con su proceso de selección | Python, Flask, API Rest |
| Microservicio Perfiles| Retornar los candidatos que cumple con las habilidades |

# Listado de conectores  involucrados en el experimento

| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
|------------|-------------------------------------|---------------------|
| Conexión sincrona entre el componente Validador (API Gateway) y los 3 microservicios MotorEmparejamineto | Una vez el Validador realice la solicitud, debe esperar la respuesta antes de generar cualquier otra acción                                    | Python - Flask                    |
| Conexión sincrona entre los 3 microservicios MotorEmparejamiento y el microservicio Perfiles| Una vez los microservicios MotorEmparejamiento realicen la solicitud al microservicio Perfiles, debe esperar la respuesta antes de generar cualquier otra acción | Python - Flask

# Tecnología asociada con el experimento
Desarrollo, infraestructura, almacenamiento

| Tecnología | Justificación |
|------------|---------------|
| Lenguaje de programación | Python. Es un lenguaje que conoce el equipo. |
| Plataforma de despliegue | - AWS, Plataforma donde se despliegan los diferentes componentes. <br> - S.O linux, permite trabajar con herramientas optimizadas simulando ambientes operacionales reales. <br> - Docker, permite contenerizar las aplicaciones en unidades pequeñas para su ejecución. |
| Bases de datos | PostgreSQL  |
| Herramientas de análisis | Jmeter para realizar peticiones controladas, Python. |
| Librerías | Flask-RESTful, marshmallow-sqlalchemy, Flask-SQLAlchemy, Flask.  |
| Frameworks de desarrollo | Flask, para crear microservicios y ejecutarlos. |

# Distribución de actividades por integrante
| Integrante| Tareas a realizar | Esfuerzo |
|------------|---------------|-------------|
| Nelson Alonso Barreto Pastrana | - Creación del fake Web (Postman) <br>- Preparación de los datos de entrada <br>- Documentación de los resultados|    4h         |
| David Castro González. | - Creación del componente validador <br>- Preparación del componente en el ambiente <br>- Documentación de los resultados  | 4h |
| Luis Padilla | - Creación de bash script para generar peticiones aleatorias <br>- Documentación de los resultados <br>- Creación microservicio Perfiles  | 4h |
| Edinson Morales | - Alistamiento de evidencias. <br>- Análisis de resultados <br>- Documentación de los resultados  | 4h |

Total: 16 horas



