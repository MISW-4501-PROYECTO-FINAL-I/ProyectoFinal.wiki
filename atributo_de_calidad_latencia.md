# Latencia

## ASR LAT001: Calcula el nivel de dificultad de la siguiente pregunta correctamente

### Enunciado del ASR

| ID                                | LAT001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Candidato    | Responde correctamente a una pregunta    | El Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se calcula el nivel de dificultad de la siguiente pregunta correctamente.  | Debe ocurrir en menos 0.5 segundos  |         |          |

### Historias de Arquitectura

* [HA ABCJ-72: Calcula el nivel de dificultad de la siguiente pregunta](https://proyecto-final-15.atlassian.net/browse/ABCJ-72)
* [HA ABCJ-71: Programación de pruebas](https://proyecto-final-15.atlassian.net/browse/ABCJ-71)
### Punto de sensibilidad

El sistema debe calcular el nivel de dificultad de la siguiente pregunta correctamente en menos de 0.5 segundos.

### Estrategia de solución

La estrategia se centra en la descentralización de responsabilidades al propietario de la información. El frontend, equipado con el contexto del test, los datos asociados y la información de la pregunta actual y su respuesta por parte del candidato, puede delegar la obtención de la siguiente pregunta a otro servicio mediante un endpoint específico. Esto resulta en una reducción significativa de las interacciones con la base de datos a prácticamente cero. Además, se asigna la responsabilidad de evaluar la respuesta de la pregunta a otro componente dentro de la aplicación. Esta descentralización optimiza la eficiencia y la distribución lógica de tareas en la arquitectura del sistema.

### Arquitectura de la solución 

![diagramas_atributos_de_calidad-ESC001 drawio](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/e8e3c122-b075-4185-8472-b891f2c53a5e)

### Implementación de la solución

La función `get_next_level` toma el nivel de dificultad actual (`current_difficulty`) y si la respuesta fue correcta (`was_right`) como parámetros, realiza algún cálculo lógico interno y devuelve el nuevo nivel de dificultad (`new_difficulty`). Luego, se actualiza el diccionario `answer_data` con el resultado de la evaluación (`was_right`) y el próximo nivel de dificultad calculado (`next_difficulty`).

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/9d46bb1c-008c-48c2-a9f3-761fe1c6a7ab)

La función `get_next_level` recibe dos parámetros: `current_level`, que representa el nivel de dificultad actual, y `was_right`, un indicador booleano que señala si la respuesta fue correcta. La función utiliza una enumeración llamada `Difficulty`, que contiene todos los niveles de dificultad posibles.

Primero, se obtiene la lista de todos los niveles de dificultad y se encuentra el índice del nivel actual en esta lista. Luego, la función evalúa si la respuesta fue correcta. Si es así, avanza al siguiente nivel de dificultad, a menos que ya estemos en el nivel máximo; en ese caso, se mantiene en el nivel actual. Si la respuesta fue incorrecta, retrocede al nivel anterior, a menos que ya estemos en el nivel mínimo; en ese caso, se mantiene en el nivel actual.

Finalmente, la función devuelve el nivel de dificultad resultante después de este proceso.

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/46dd16bd-092d-44f9-9d96-c0d240a1ecf6)

Siguiendo las definiciones establecidas, el ajuste del nivel de dificultad se realiza en función de la corrección de la respuesta. Si la respuesta es incorrecta, el nivel de dificultad disminuye; si es correcta, aumenta. En el siguiente ejemplo, donde "correct_answer" es 1 y "candidate_answer" es 2, la respuesta se considera incorrecta. Dado que el nivel actual es "DIFICIL", la función retorna "INTERMEDIO". Este proceso se repite sucesivamente para todos los niveles definidos en la enumeración `Difficulty`, garantizando un ajuste dinámico del nivel de dificultad en función de las respuestas proporcionadas.

```python
class Difficulty(str, Enum):
    VERY_EASY = "MUY FACIL"
    EASY = "FACIL"
    INTERMEDIATE = "INTERMEDIO"
    DIFFICULT = "DIFICIL"
    VERY_DIFFICULT = "MUY DIFICIL"
```

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/fed661bc-a93b-490e-b845-fe05730a38ca)

# Pruebas en Jmeter
