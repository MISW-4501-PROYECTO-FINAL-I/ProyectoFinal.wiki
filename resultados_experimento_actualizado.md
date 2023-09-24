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

A continuación se muestra la evidencia de los 3 microservicios funcionando individualmente. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/cf2b1a19-8b45-400f-be14-dce0a16f1947)

### Configuración JMeter

Para los 3 escenarios se configuró JMeter para enviar una petición por segundo 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/6968962a-5c45-4a6f-b17d-00b3153515b5)

Carga útil de la petición: es un objeto que contiene 3 listas con id's de las habidades requeridas. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/9937fe7d-7d38-4714-b220-a3985055a968)


# Resultados Obtenidos
Tiempo de respuesta con base de datos, 4.3 segundos

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/6b5f4879-715a-4e66-9263-85e605cd29b2)

Tiempo de respuesta con Redis, 31 milisegundos

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/bc02e58f-51c3-445d-a5b4-1b7506ba3ae5)

Respuesta con las lista de candidatos. Esto sucede si 2 o más instancias del microservicios tiene una respuesta idéntica. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/1a7a2120-afa6-4bed-9a69-3da398d2e282)

En caso de que las respuesta de las instancias de los microservicios motor-emparajamiento sea distinta, se responde con el mensaje que aparece en la imagen

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/a81ea4a7-d52d-4295-85b7-cb141bd138ec)

Igualmente, el microservicio Validador guarda en un log los registros de las valoraciones de acuerdo con las respuestas de las instancias de los microservicios motor-emparajemiento. La evidencia consiste en capturar la fecha y hora, la instancia o instancias que fallaron.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/572b6c5b-7c08-4b87-8a9a-689116f73751)

## Análisis de Resultados

- En este experimento se logró demostrar que la táctica propuesta para la detención de fallas donde el componente validador evalúa las tres respuestas del componente Motor de Emparejamiento y detecta si alguno entregó una respuesta diferente, logrando detectar el 100% de respuestas erróneas, cumpliendo así la métrica de nuestra historia de arquitectura.
- Detectamos que los resultados del componente Validador, sean de fallo o de éxito, es conveniente tenerlos monitorizados con herramientas como Prometheus y Grafana, para una alerta temprana si llegase a ocurrir un fallo o simplemente prevenirlo. 
- Se evidenció que el Motor de Emparejamiento al realizar una petición al microservicio Perfiles, que consulta la información a la base de datos, el tiempo de respuesta es lento y puede derivar en errores hacia el Validador. Si hay un alto tráfico de usuarios candidatos del sistema la respuesta que se obtiene en validador, de los tres componentes Motor de Emparejamiento será distinto, y por tanto, habrá una inconsistencia eventual.
- Teniendo en cuenta el punto anterior, una forma de solucionar el problema es incluir un componente de Cache entre el Motor de Emparejamiento y Perfiles, así la probabilidad de falla se reduciría al tener un conjunto de datos consistentes en un tiempo determinado.

**Esfuerzo total invertido:** Distribución de actividades por integrante

| Integrante| Tareas a realizar | Esfuerzo |
|------------|---------------|-------------|
| Nelson Alonso Barreto Pastrana | - Creación del componente Validador <br>- Creación de las pruebas con Postman. <br>- Preparacion pruebas JMeter. <br>- Documentación de los resultados|    20h         |
| David Castro González. | - Preparación del repositorio y estructura del proyecto. <br>- Refactor del componente Motor de Emparejamiento. <br>- Apoyo al equipo. <br>- Documentación de los resultados.  | 8h |
| Luis Padilla | - Creación del componente Motor de Emparejamiento.  | 4h |
| Edinson Morales | - Creación microservicio Perfiles <br>- Preparación de los datos de entrada  <br>- Alistamiento de evidencias. <br>- Análisis de resultados <br>- Documentación de los resultados  | 20h |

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



