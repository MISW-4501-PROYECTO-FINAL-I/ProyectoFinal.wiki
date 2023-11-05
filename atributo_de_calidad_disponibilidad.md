# Atributo Disponibilidad

# Historias de arquitectura
* [ABCJ-68: Motor de emparejamiento produce respuesta errónea](https://proyecto-final-15.atlassian.net/browse/ABCJ-68)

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

* [ABCJ-65: Motor de emparejamiento fuera de operación](https://proyecto-final-15.atlassian.net/browse/ABCJ-65)

**Punto de sensibilidad:** Se busca que el Motor de Emparejamiento (**Matchmaking Engine**) se recupere ante la falla automáticamente, esto para garantizar la alta disponibilidad y producir el mínimo de errores.

**Estrategia:** Se configura el numero de replicas del componente para que si falla, automáticamente la carga se pase a la replica. Esto se consigue con las estrategias de despliegue de EKS de AWS. Esta configuración se encuentra en el archivo **k8s-service.yml** del repositorio. 

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/cc99d4b1-b685-4084-ab70-c0b47b91acd3)


Como estrategia para controlar cuando un Motor de Emparejamiento produce se hace una serie de validaciones

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/7147c6ff-0dd2-4815-bbca-786b5d985a27)
* []()


