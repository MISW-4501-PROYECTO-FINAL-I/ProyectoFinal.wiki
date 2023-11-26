# Atributo Disponibilidad

## ASR DIS001: Produce una respuesta errónea

| ID                                | DIS001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Motor de Emparejamiento        | Produce una respuesta errónea      | El Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El sistema detecta esta falla y notifica al administrador de ABC  | Esto debe ocurrir el 100% de las veces  |         |          |

## ASR DIS003: Produce tres respuestas erróneas consecutivas

| ID                                | DIS003                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Motor de Emparejamiento    | Produce tres respuestas erróneas consecutivas    | El Sistema       | Operacion normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Se detecta el componente en falla y se remueve satisfactoriamente.   | Esto debe ocurrir el 100% de las veces  |         |          |

## ASR DIS004: El sistema enmascara el error y sigue funcionando con normalidad

| ID                                | DIS004                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Motor de Emparejamiento    | Produce una respuesta errónea    | El Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El sistema enmascara el error y sigue funcionando con normalidad  | Esto debe suceder el 100% de las veces  |         |          |

# Arquitectura de la solución

![diagramas_atributos_de_calidad-DIS001 drawio](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/00045ac4-8167-46a8-8e4f-f41ddf796f76)

# Implementación de la solución

* [HA ABCJ-68: Motor de emparejamiento produce respuesta errónea](https://proyecto-final-15.atlassian.net/browse/ABCJ-68)

**Punto de sensibilidad:** Se busca que el componente validador (**Validator**) detecte las respuestas erróneas producidas por la lógica del motor el 100% de las veces. Este segundo componente se comunica con el componente perfiles (**Profiles**), encargado de la consulta de los candidatos en la base de datos con las coincidencias. A medida que crece la base de clientes el motor de emparejamiento (**Matchmaking Engine**) puede fallar y el componente validador debe garantizar que esto no ocurra.

**Estrategia:** Validar la respuesta y según el grado de coincidencias responder a cada uno de los casos que se puedan presentar.

**Despliegue de los tres Motor de Emparejamiento**
![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/3a112d6d-4ac4-47e8-af53-461cc4a08bf8)

**Validar la respuesta de los tres componentes**
* Caso 1: Los tres componentes retornan la misma respuesta
* Caso 2: Uno de los tres da una respuesta distinta
* Caso 3: Los tres dan una respuesta distinta

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/72440863-5600-411c-804a-1768906d265a)

**Test Unitarios**

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/04d9bf0e-e513-4d69-b247-10d4157c4a15)

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/75996d57-c504-4023-8b44-10047d7e2091)

* [HA ABCJ-65: Motor de emparejamiento fuera de operación](https://proyecto-final-15.atlassian.net/browse/ABCJ-65)

**Punto de sensibilidad:** Se busca que el Motor de Emparejamiento (**Matchmaking Engine**) se recupere ante la falla automáticamente, esto para garantizar la alta disponibilidad y producir el mínimo de errores.

**Estrategia:** Se configura el numero de replicas del componente para que si falla, automáticamente la carga se pase a la replica. Esto se consigue con las estrategias de despliegue de EKS de AWS. Esta configuración se encuentra en el archivo **k8s-service.yml** del repositorio. 

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/cc99d4b1-b685-4084-ab70-c0b47b91acd3)

* [HA ABCJ-66: Motor de emparejamiento enmascara error](https://proyecto-final-15.atlassian.net/browse/ABCJ-66)

**Punto de sensibilidad:** Se desea que si hay un error al realizar una búsqueda de candidatos el usuario no se entere de que lo hubo.

**Estrategia:** Para cada una de las peticiones que se hace desde Validador hacia el motor de emparejamiento, si hay un error este se capture y se enmascare. Ademas, si llegase a fallar uno, la respuesta se obtiene de los otros dos Motor.

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/71049f7c-7002-4975-a5dc-ce221f33bec2)

* [HA ABCJ-67: Motor de Emparejamiento re intento respuesta correcta](https://proyecto-final-15.atlassian.net/browse/ABCJ-67)

El problema ABCJ-67, que trata sobre el motor de emparejamiento y su reintento de respuesta correcta, ha sido revisado. En lugar de abordarlo, se ha decidido implementar una solución alternativa. Se ha optado por la estrategia de replicación, lo que significa que ahora tenemos tres instancias del Motor de Emparejamiento.

Este enfoque de replicación se ha adoptado para introducir redundancia en la arquitectura. En otras palabras, se hemos duplicado el Motor de Emparejamiento en tres instancias diferentes para garantizar una mayor fiabilidad y disponibilidad del servicio. Esta estrategia proporciona una capa adicional de resiliencia y asegura que, en caso de una falla en una de las instancias, las otras dos puedan continuar funcionando sin problemas, garantizando así una respuesta correcta y una experiencia de usuario ininterrumpida.