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
**Punto de sensibilidad:** Agregar un componente Validador que gestiona el estado de salud del componente “Motor de Emparejamiento”. Este segundo componente se comunica con el componente “Perfiles” que a medida que crezca la base de clientes puede tardar en responder. Se busca que el componente Validador detecte las respuestas erróneas producidas por la lógica del motor el 100% de las veces.

**Historia de arquitectura asociada:** HA005 (Motor de emparejamiento produce respuesta erronea)
- **Como** sistema, **cuando** se produce una respuesta errónea **quiero** detectar esta falla y notificar al administrador de ABC **para** que se apliquen las respectivas soluciones. Esto **debe suceder** el 100% de las veces

**Nivel de incertidumbre:** Medio-Bajo
- a
- b
- a
- b
- a
- b
- a
- b