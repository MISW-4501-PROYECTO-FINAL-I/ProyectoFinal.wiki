# Escalabilidad

## ASR ESC001: Procesar pruebas de los aspirantes

### Enunciado del ASR

| ID                                | ESC001                                        | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Sistema    | Procesar pruebas de los aspirantes    | El Sistema       | Operacion normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se generan satisfactoriamente los resultados de las calificaciones  | Se debe poder pasar de procesar 30 usuarios por minuto a 100 usuarios por minuto hasta por 60 minutos  |         |          |

### Historias de Arquitectura

* [HA ABCJ-69: Procesar pruebas de los aspirantes](https://proyecto-final-15.atlassian.net/browse/ABCJ-69)
* [HA ABCJ-73: Calificación preguntas](https://proyecto-final-15.atlassian.net/browse/ABCJ-73)
* [HA ABCJ-76: Registro de respuestas](https://proyecto-final-15.atlassian.net/browse/ABCJ-76)

### Punto de sensibilidad
El sistema debe ser capaz de manejar un aumento significativo en la carga de trabajo, pasando de 30 a 100 usuarios por minuto y mantener esta eficiencia durante una hora continua. Representa un cambio crítico en la capacidad operativa del sistema.

### Estrategia de solución
Para mejorar la capacidad del sistema y abordar el punto de sensibilidad, se propone la implementación de una cola de mensajes SQS de AWS. En esta estrategia, el microservicio de Pruebas se encargará de recibir respuestas y determinar el nivel de dificultad de las preguntas, sin interactuar directamente con la base de datos. En cambio, enviará los resultados mediante la cola de mensajes al microservicio de Calificación de Pruebas, que se encargará de la calificación y persistencia en la base de datos. Esta separación de responsabilidades mejora la eficiencia y facilita la escalabilidad del sistema.

### Arquitectura de la solución 

![diagramas_atributos_de_calidad-ESC001 drawio](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/d2b57fc1-1e39-4399-bef2-9b275ab3917d)

### Implementación de la solución

* **Endpoint que recibe la solicitud:** La responsabilidad de procesar y almacenar los resultados de una pregunta de prueba se delega a una función asincrónica en segundo plano. La información a procesar se envía a través de un mensaje en cola, y se utiliza el módulo asyncio para ejecutar la tarea de manera segura en un hilo separado. El código demuestra la conversión de los datos de respuesta a formato JSON y su envío a una cola de mensajes SQS mediante la función publish_answer_to_sqs.
 
![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/46ad2703-92d5-4a04-9635-a224ea71ff6a)

* **Proceso de Envío del Mensaje a la Cola SQS:** Para gestionar eficientemente el envío de mensajes a la cola SQS, se emplea un patrón de conexión Singleton para establecer la conexión con SQS de manera única y eficiente.

**Patrón de Singleton para Conexión SQS:** Se utiliza la clase **SQSClient** como un patrón Singleton, asegurando que solo exista una instancia de la conexión a SQS. Esta instancia se crea mediante el patrón Singleton para garantizar la eficiencia y reutilización de la conexión.

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/698f42d6-55ea-42ad-a8fc-872c2382c1f3)

La función **get_sqs_client()** se encarga de proporcionar la instancia única de **SQSClient**.

**Envío del Mensaje a la Cola:** La función **publish_answer_to_sqs** se encarga de enviar el mensaje a la cola SQS. Utiliza la instancia única de **SQSClient** obtenida mediante **get_sqs_client()**.

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/79d91198-63a8-400d-bf7b-85345ea5b43d)

Esta implementación asegura la eficiencia en el envío de mensajes a la cola SQS al utilizar una única instancia de conexión.

* **Procesamiento de las pruebas**

El componente de calificación de pruebas (scores) se encarga de evaluar las respuestas a preguntas realizadas por los candidatos. Recibe la información de la respuesta a través de un mensaje en la cola y procesa dicha información. El proceso implica actualizar el registro de preguntas del test, calcular la calificación total y marcar el test como completado si se han respondido todas las preguntas. Además, se gestiona la persistencia de los datos en la base de datos. La lógica del componente está implementada en la función process_message, que realiza estas operaciones basándose en la información proporcionada en el mensaje.

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/2c78f0ef-ffa3-4e20-adc7-ba2247be01c6)

El componente encargado de la calificación calcula la puntuación acumulativa basándose en las respuestas proporcionadas por el candidato. La función calculate_qualification toma como entrada la lista de preguntas respondidas y determina el puntaje total, así como el porcentaje de respuestas correctas en relación con el total de preguntas. Además, realiza un seguimiento de la puntuación según la dificultad de las preguntas, acumulando estadísticas detalladas que contribuyen al proceso general de calificación. Este enfoque proporciona una evaluación cuantitativa de la actuación del candidato en la prueba.

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/b9068d13-3a3b-4d81-91a4-1be6efb38f0e)

* **Desempeño en el Entorno Productivo:**
En el entorno productivo, la solicitud desde Postman tiene un tiempo de respuesta promedio de 90 ms, considerando que la petición atraviesa el API Gateway. Por otro lado, en el entorno local, el tiempo de respuesta promedio es de 6 ms. Estos valores inicialmente cumplen con las expectativas al ser menores a 0.3 segundos, una métrica que será validada durante las pruebas con JMeter.

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/e4103f9d-b470-49bd-b9f1-6b4ee7366800)

## Resultados Pruebas con  Jmeter

### Configuración de la prueba

* [Archivo de configuración](https://uniandes.sharepoint.com/:u:/r/sites/ProyectoFinal179/Documentos%20compartidos/General/Ciclo2/Sprint%203/PruebaPreguntas.jmx?csf=1&web=1&e=WO0V9d)

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/20650ea7-18bc-49ca-85ee-6b34e43db479)

Configuración Petición HTTP

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/dc0e1390-93c5-40f8-b28d-7d4fd85a5042)


***

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/c88775ba-67c5-45a7-807d-87f9dd3935f0)

La media de 253 indica el rendimiento promedio de las muestras. El mínimo de 0 y el máximo de 21478 proporcionan una visión de la variabilidad en el rendimiento, así mismo a desviación estándar de 1075.6 es relativamente alta. Esto indica una variabilidad significativa en los resultados de las pruebas, también es importante mencionar que el porcentaje error es de 0%, lo que sugiere una vista positiva desde la perspectiva de la disponibilidad del sistema


***

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/df2dbcd6-11b9-41cf-bcb0-836fc8a39f63)
1.	Media y Desviación Estándar: La media es de 253, pero la desviación estándar es considerablemente alta (1075). Esto indica una variabilidad significativa en los datos. 
2.	Rendimiento: El rendimiento de 962.835 transacciones por minuto es una métrica esencial en pruebas de carga. Esto satisface los requisitos de disponibilidad del sistema. 
3.	Mediana: La mediana, que es 155, es otra medida de tendencia central. Al ser significativamente menor que la media, indica que puede haber valores más altos que están afectando la media
4.	Pruebas de Disponibilidad: Dado que las pruebas están destinadas a evaluar la disponibilidad del sistema, es esencial considerar la estabilidad y el rendimiento del sistema bajo carga. 

***

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/8a4fa06c-c2d6-4079-b98b-8f0115ccd6d0)

Aquí podemos observar los primeros registros los cuales no generar error, con una muestra de 1000, con una media de 253 lo que indica el valor promedio de la muestra y una desviación 1075, puede ser un indicativo no tan satisfactorio en el rendimiento del sistema.

*** 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/bbdad753-bee9-4c62-af1c-075cc06cfce3)

1.	Media: La media de los tiempos de respuesta es de 253 milisegundos. Esto significa que, en promedio, lo que puede considerarse tiempos óptimos de respuesta.
2.	Mediana: La mediana es de 155 milisegundos. Esto significa que las respuestas del sistema están variando entre 100 y 250 milisegundos.

*** 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/30455daa-d1b0-45ab-92fb-e30e54bdeb22)

En términos generales, la muestra comenzó a 200 milisegundos y se mantuvo constante hasta las 17:30:00. Luego, experimentó un aumento gradual hasta alcanzar su máximo de 450 milisegundos a las 17:30:10, seguido de un rápido descenso a 170 milisegundos a las 17:30:20, donde se mantuvo constante. Lo que indica que en general la respuesta en los mejores tiempos0.15 segundos, lo que indica una respuesta apropiada para el proceso que se ejecutó. 

## ASR ESC002: Inicio de sesión 

| ID                                | ESC002                                        | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Usuario    | Inicio de sesión    | El Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El usuario ingresa al sistema satisfactoriamente.  | Se debe poder pasar de procesar 1000 usuarios por segundo a 10,000 usuarios por segundo hasta por 10 minutos  |         |          |


### Historias de Arquitectura

* [HA ABCJ-70: Inicio de sesión](https://proyecto-final-15.atlassian.net/browse/ABCJ-70)

### Punto de sensibilidad
Aumentar la capacidad del sistema para procesar el inicio de sesión de usuarios, pasando de 1000 a 10,000 usuarios por segundo y manteniendo esta eficiencia durante hasta 10 minutos.

### Estrategia de solución
Se configura Amazon Elastic Kubernetes Service (EKS) para replicar el microservicio de usuarios, permitiendo así manejar grandes cargas de peticiones de inicio de sesión. La redirección de las peticiones se gestiona mediante un balanceador de carga (load balancer), que distribuye de manera equitativa el tráfico entre las distintas instancias del pod que aloja el microservicio de usuarios. Esta configuración asegura una distribución eficiente de la carga y optimiza la capacidad del sistema para cumplir con los requisitos de procesamiento de inicio de sesión de usuarios establecidos en el punto de sensibilidad.

### Arquitectura de la solución 

![diagramas_atributos_de_calidad-ESC002 drawio](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/3a406ff8-9546-471e-b83a-7344c46a5101)

### Implementación de la solución

* Configuración de las replicas en k8s-service.yml

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/a233c43d-4d17-48c2-b306-7d2725cf2d11)

La estrategia de implementación se centra en la configuración de un despliegue denominado "users-pod", el cual consta de 4 réplicas del microservicio "users". Cada réplica se basa en un contenedor que utiliza la última imagen disponible en el registro de contenedores de Amazon ECR. Además, se establecen límites y solicitudes de recursos para garantizar una gestión eficiente de la memoria y la CPU.

Esta táctica, orquestada a través de Kubernetes, se enfoca en asegurar una eficiente asignación de recursos y una distribución equitativa del tráfico. Este despliegue es esencial para la consecución de una arquitectura escalable y robusta, respaldada por un servicio LoadBalancer que facilita la gestión del tráfico entre las réplicas del microservicio "users".

* Endpoint de Inicio de Sesión

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/ddc16675-9373-42be-a656-409cfe2f1bcf)

## Resultados Pruebas con  Jmeter
