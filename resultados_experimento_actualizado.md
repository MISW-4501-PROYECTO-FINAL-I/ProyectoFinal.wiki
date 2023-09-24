# Resultados Experimento Actualizado

**Titulo del experimento:** Detectar respuestas erróneas del componente Motor de Emparejamiento.

**Propósito del experimento:** Determinar si la táctica Votación detecta el 100% de respuestas erróneas del componente Motor de Emparejamiento, además, disminuir los tiempos de espera en el motor de emparejamiento con la implementación de Redis en el componente Perfiles.

## Disposición de la arquitectura implementada en el experimento

![modelo_funcional_experimento drawio](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/4fa7cca2-5e94-4cb2-9854-d98071a14c44)

# Configuración del ambiente de pruebas

### Escenarios de pruebas
Los escenarios planteados en el experimento para validar la hipótesis se mantienen, con la implementación del caché debería variar unicamente los tiempos de espera. 

* Escenario 1: Todas las instancias de motor de emparejamiento retornan la misma respuesta.
* Escenario 2: Una de las instancias del Motor de emparejamiento retorna una respuesta diferentes a los otras dos instancias.
* Escenario 3: Todos las instancias del Motor de emparejamiento retornan respuestas diferentes

### Microservicios 

Se construyeron los 3 microservicios usando Flask/Python y se desplegaron en contenedores para facilitar las pruebas. En el docker-compose se agrega la dependencia del componente Perfiles del componente Redis. 

| Microservicio           | puerto | Descripción |
|------------------------|--------|-------------|
| motor-emparejamiento-1 | 5001   | Realiza un procesamiento de una lista de candidatos y retorna una lista filtrada que cumplen mejor con el perfil solicitado de acuerdo a una puntuación por cada habilidad             |
| motor-emparejamiento-2 | 5002   | Realiza un procesamiento de una lista de candidatos y retorna una lista filtrada que cumplen mejor con el perfil solicitado de acuerdo a una puntuación por cada habilidad         | 
| motor-emparejamiento-3 | 5003   | Realiza un procesamiento de una lista de candidatos y retorna una lista filtrada que cumplen mejor con el perfil solicitado de acuerdo a una puntuación por cada habilidad           | 
| perfiles               | 5004   | Retorna una lista de candidatos que cumple con los criterios de búsqueda. Estos los consulta de una base de datos PostgreSQL en AWS o desde caché almacenado en Redis.           | 
| validador              | 5005   | Compara el resultado de las tres instancias del motor de emparejamiento y evalúa si hay diferencias para determinar si alguno se encuentra en falla. El criterio de decisión debe ser igual o mayor al 66%, es decir que 2 o más respuestas son idénticas. En caso contrario responde con el mensaje: "_En este momento no es posible realizar la búsqueda candidatos solicitada, vuelva a intentarlo._" | 
| redis | 6379 |Componente que se encarga de almacenar en caché el resultado de la búsqueda de candidatos dado un perfil dado. |          

### Implementación Caché

**Docker-Compose**

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/311cc4b6-86e9-4d54-aa78-7c33b6760e9f)

**Microservicio Perfiles**

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/3aa4815d-a877-46d3-aa24-7ab9f2b55fd3)

### Hilos de Ejecución y Enmascaramiento de la falla
Se busca que la falla no llegue al usuario, se crea lógica en Validador para controlar cada caso y evitar al máximo errores como "Internal server error". Esto puede ser por inconsistencia eventual entre los datos de cada consulta en los Motor de Emparejamiento o porque alguno de ellos o todos están fuera de servicio.

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/1251da63-1fc6-4497-ae92-c1940dabe8b5)

### Microservicios funcionando individualmente

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/acb89472-2556-4769-9637-d5baafd16107)

### Configuración JMeter

Para los 3 escenarios se configuró JMeter para enviar una petición por segundo 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/6968962a-5c45-4a6f-b17d-00b3153515b5)

Carga útil de la petición: es un objeto que contiene 3 listas con id's de las habidades requeridas. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/9937fe7d-7d38-4714-b220-a3985055a968)


# Resultados Obtenidos
Tiempo de respuesta con base de datos, 4.3 segundos

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/6b5f4879-715a-4e66-9263-85e605cd29b2)

Tiempo de respuesta con Redis, 22 milisegundos

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/f74327a1-d900-43d8-84c3-0442c73a9d7a)

### Resultados tiempos de respuesta
- Tiempo de respuesta sin implementar Redis, tomado de experimento 1
![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/96622c87-d848-4fb3-bbbd-6c8e385d0fb7)

- Híbrido con consulta a base de datos y el cache, aleatoriamente.
![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/cdc0994b-b082-4999-a6eb-eba3ce1871a7)

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/7b2a0583-1bfb-4b3a-b122-39162462f8c0)

### Enmascaramiento de la respuesta
Escenario 1. 99% Grado de compatibilidad, la respuesta de los tres Motor de Emparejamiento son iguales

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/c75a167f-dadf-4807-8e9d-2342f1eac320)

Escenario 2. 66% Grado de compatibilidad, un Motor de Emparejamiento responde distinto, o inconsistencia eventual causada por alguna modificación del usuario en base de datos (con el cache se disminuye la probabilidad de error por esta casuística)

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/bcb9c0fa-06d1-4614-bc84-c448942ad4f6)

Escenario 3. 0 % Grado de compatibilidad, los tres Motor de Emparejamiento dan una respuesta distinta, sea por fallo o por inconsistencia eventual. En cuyo caso se retorna las coincidencias que existan por lo menos en tres, o dos de ellos.

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/46ea278f-1ae3-428a-a365-ca391625a8bc)

## Análisis de Resultados

- En este experimento se logró demostrar que la táctica propuesta para la detención de fallas donde el componente validador evalúa las tres respuestas del componente Motor de Emparejamiento y detecta si alguno entregó una respuesta diferente, logrando detectar el 100% de respuestas erróneas, cumpliendo así la métrica de nuestra historia de arquitectura.
- Se evidenció mejoras en los componente Motor de Emparejamiento debido a la implementación de estrategias de Caching en el componente Perfiles, ademas de disminuir errores debidos a la inconsistencia eventual que puede ocurrir sobre un cambio en base de datos, dado que se aísla en cache la información de los candidatos, garantizado que el Motor de Emparejamiento accede a la misma información.

**Esfuerzo total invertido:** Distribución de actividades por integrante

| Integrante| Tareas a realizar | Esfuerzo |
|------------|---------------|-------------|
| Nelson Alonso Barreto Pastrana | - Creación del componente Validador <br>- Creación de las pruebas con Postman. <br>- Preparacion pruebas JMeter. <br>- Documentación de los resultados|    5h         |
| David Castro González. | - Preparación del repositorio y estructura del proyecto. <br>- Refactor del componente Motor de Emparejamiento. <br>- Apoyo al equipo. <br>- Documentación de los resultados.  | 1h |
| Luis Padilla | - Creación del componente Motor de Emparejamiento.  | 1h |
| Edinson Morales | - Creación microservicio Perfiles <br>- Preparación de los datos de entrada  <br>- Alistamiento de evidencias. <br>- Análisis de resultados <br>- Documentación de los resultados  | 5h |

Total: 52 horas

# Hipótesis de diseño
**Punto de sensibilidad:** Se busca que el componente Validador detecte las respuestas erróneas producidas por la lógica del motor el 100% de las veces. Este segundo componente se comunica con el componente “Perfiles”, encargado de la consulta de los candidatos en la base de datos con las coincidencias. A medida que crece la base de clientes el Motor de Emparejamiento puede fallar y el Validador debe garantizar que esto no ocurra.  
 
**Historia de arquitectura asociada:** HA005 (Motor de emparejamiento produce respuesta errónea)
- **Como** sistema, **cuando** se produce una respuesta errónea **quiero** detectar esta falla y notificar al administrador de ABC **para** que se apliquen las respectivas soluciones. Esto **debe suceder** el 100% de las veces

**Nivel de incertidumbre:** Medio-Bajo
1. Conocimiento en tácticas de arquitectura para detección de fallas. calificación 9
2. Conocimiento de la tecnología, python,celery, flask. calificación 8
3. Conocimiento de las herramientas de despliegue, Docker, Kubernetes. calificación 10
4. Conocimiento de las herramientas de monitoreo, Jmeter. calificación 10
5. Experiencia en experimentación de arquitectura. calificación 9

Incertidumbre esta evaluada en 0,8/10, donde el 9,2 es la confiabilidad de desarrollar el experimento.



