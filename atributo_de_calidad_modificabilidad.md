# Modificabilidad

## Historias de arquitectura

* [HA ABCJ-77: Adicionar o modificar algoritmos](https://proyecto-final-15.atlassian.net/browse/ABCJ-77)
* [HA ABCJ-78: Agregar o modificar pruebas](https://proyecto-final-15.atlassian.net/browse/ABCJ-78)

## ASR FAM001: Adicionar o cambiar nuevos algoritmos de analítica

| ID                                | FAM001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Desarrollador    | Adicionar o cambiar nuevos algoritmos de analítica basados en aprendizaje de máquina e inteligencia artificial para la clasificación de los candidatos    | Componente Clasificación de Candidatos       | Tiempo de desarrollo. |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Realizar modificación exitosamente  | Debe suceder en máximo 2 horas  |         |          |


### Punto de sensibilidad
El "Tiempo de desarrollo" relacionado con la adición o cambio de nuevos algoritmos de analítica basados en aprendizaje de máquina e inteligencia artificial para la clasificación de los candidatos. El objetivo es que esta modificación se realice exitosamente en un tiempo máximo de 2 horas.

### Estrategia de solución

Implementar estilos, tácticas y patrones que promuevan la modificabilidad, buscando la máxima separación de responsabilidades. El objetivo es asegurar que la modificación de un componente específico no impacte el comportamiento general de la solución, maximizando así la tolerancia al fallo y garantizando una arquitectura más flexible y adaptable a cambios futuros.

### Arquitectura de la solución

![diagramas_atributos_de_calidad-DIS001 drawio](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/bc661d2c-3ff0-4730-a981-e3ac8941375e)

### Implementación de la solución 
#### Configuración Motor de Emparejamiento (Matchmaking-Engine)

![280560596-cc99d4b1-b685-4084-ab70-c0b47b91acd3](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/7991f923-0965-422f-bc8c-9d344a9e0b43)

#### Lógica de negocio (Algoritmos de emparejamiento) 

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/b53f2d78-5166-4a0c-884e-9fb69f7ffae4)

## ASR FAM002: Agregar o modificar nuevos tipos de pruebas para nuevas tecnologías o versiones de productos

| ID                                | FAM002                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Desarrollador   | Agregar o modificar nuevos tipos de pruebas para nuevas tecnologías o versiones de productos   | Componente de Pruebas Practicas       | Tiempo de desarrollo |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El tipo de prueba es implementada correctamente.  | Debe suceder en máximo 1 hora  |         |          |

### Punto de sensibilidad

El "Tiempo de desarrollo" asociado con la adición o modificación de nuevos tipos de pruebas para nuevas tecnologías o versiones de productos en el Componente de Pruebas Prácticas. En este caso, se busca que la implementación del nuevo tipo de prueba se realice correctamente en un tiempo máximo de 1 hora.

### Estrategia de solución

Se implementó un enfoque arquitectónico macro utilizando el patrón de microservicios, lo que permite la modularización y la separación clara de responsabilidades. En este contexto, cualquier modificación realizada en el componente de pruebas no repercute en otros componentes que no dependen de él, garantizando una mayor flexibilidad y mantenibilidad del sistema.

A nivel micro, dentro del propio componente, se sigue un patrón de separación de responsabilidades por capas, identificadas como: models, logic, routes y schemas. Este enfoque favorece la organización y la claridad en el código, mejorando la legibilidad y facilitando el mantenimiento.

En específico, la lógica interna para agregar o cambiar un nuevo algoritmo se incorpora en la capa lógica, utilizando el patrón de inyección de dependencias. Esta estrategia facilita la flexibilidad al permitir el cambio fácil entre distintos algoritmos o componentes, mejorando la escalabilidad y la adaptabilidad del sistema a futuras modificaciones.

### Arquitectura de la solución

![diagramas_atributos_de_calidad-FAM001 drawio](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/9b05995c-ddc2-4f08-a959-f2aa9f743133)

#### Application
- Contiene todos los componentes de la aplicación.

#### Routes
- Define rutas y maneja interacciones con el cliente.
- Comunica con los controladores para manejar solicitudes HTTP.

#### Controllers
- Manejan la lógica de la aplicación.
- Reciben solicitudes de las rutas.
- Interactúan con la lógica de negocios y actualizan la base de datos.

#### Logic
- Contiene la lógica de negocios principal.
- Maneja operaciones complejas antes de interactuar con la base de datos.

#### Database
- Maneja la conexión y las interacciones con la base de datos.
- Define modelos de datos y ejecuta consultas.

#### Views (OpenAPI, etc.)
- Representa las vistas expuestas por la aplicación.
- Puede incluir la interfaz OpenAPI generada automáticamente por FastAPI.

## Implementación de la solución

```
.
|-- Dockerfile
|-- buildspec.yml
|-- deployment.yml
|-- k8s-service.yml
|-- readme.md
|-- requirements.txt
|-- src
|   |-- __init__.py
|   |-- application.py
|   |-- config.py
|   |-- database.py
|   |-- logic
|   |   |-- tests_logic.py
|   |   `-- tests_validator.py
|   |-- models
|   |   |-- __init__.py
|   |   |-- enums.py
|   |   `-- models.py
|   |-- openapi.py
|   |-- routes
|   |   |-- __init__.py
|   |   |-- ping.py
|   |   |-- tests.py
|   |   `-- tests_types.py
|   `-- schemas
|       |-- __init__.py
|       |-- exceptions.py
|       |-- response.py
|       `-- schemas.py
|-- test
|   |-- __init__.py
|   |-- mock_data.py
|   `-- test_tests.py
`-- testspec.yml
```

