# Resultados Experimento
**Titulo del experimento:** Detectar respuestas erróneas del componente Motor de Emparejamiento.

**Propósito del experimento:** Determinar si la táctica Votación detecta el 100% de respuestas erróneas del componente Motor de Emparejamiento.
 
**Resultados Obtenidos:** 
- 1. 
- 2. 
- 3. 
- 4. 
- 5. 
- 6. 
- 7. 
- 8. 
- 9. 
- 10.
 
**Esfuerzo total invertido:** Distribución de actividades por integrante

| Integrante| Tareas a realizar | Esfuerzo |
|------------|---------------|-------------|
| Nelson Alonso Barreto Pastrana | - Creación del fake Web (Postman) <br>- Preparación de los datos de entrada <br>- Documentación de los resultados|    4h         |
| David Castro González. | - Creación del componente validador <br>- Preparación del componente en el ambiente <br>- Documentación de los resultados  | 4h |
| Luis Padilla | - Creación de bash script para generar peticiones aleatorias <br>- Documentación de los resultados <br>- Creación microservicio Perfiles  | 4h |
| Edinson Morales | - Alistamiento de evidencias. <br>- Análisis de resultados <br>- Documentación de los resultados  | 4h |

Total: 16 horas

# Hipótesis de diseño
**Punto de sensibilidad:** Se busca que el componente Validador detecte las respuestas erróneas producidas por la lógica del motor el 100% de las veces. Este segundo componente se comunica con el componente “Perfiles”, encargado de la consulta de los candidatos en la base de datos con las coincidencias. A medida que crece la base de clientes el Motor de Emparejamiento puede fallar y el Validador debe garantizar que esto no ocurra.  



 Agregar un componente Validador que gestiona el estado de salud del componente “Motor de Emparejamiento”. 
**Historia de arquitectura asociada:** HA005 (Motor de emparejamiento produce respuesta erronea)
- **Como** sistema, **cuando** se produce una respuesta errónea **quiero** detectar esta falla y notificar al administrador de ABC **para** que se apliquen las respectivas soluciones. Esto **debe suceder** el 100% de las veces

**Nivel de incertidumbre:** Medio-Bajo
1. Conocimiento en tácticas de arquitectura para detección de fallas. calificación 9
2. Conocimiento de la tecnología, python,celery, flask. calificación 8
3. Conocimiento de las herramientas de despliegue, Docker, Kubernetes. calificación 10
4. Conocimiento de las herramientas de monitoreo, Jmeter. calificación 10
5. Experiencia en experimentación de arquitectura. calificación 9

Incertidumbre esta evaluada en 0,8/10, donde el 9,2 es la confiabilidad de desarrollar el experimento.

# Arquitectura implementada en el experimento
![modelo_experimento-funcional](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/12e11c27-f682-4bf2-abf9-f6d94a743ff9)

# Análisis de los resultados obtenidos