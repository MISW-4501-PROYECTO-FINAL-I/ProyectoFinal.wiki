# Modificabilidad

## ASR FAM001: Adicionar o cambiar nuevos algoritmos de analítica

| ID                                | FAM001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Desarrollador    | Adicionar o cambiar nuevos algoritmos de analítica basados en aprendizaje de máquina e inteligencia artificial para la clasificación de los candidatos    | Componente Clasificación de Candidatos       | Tiempo de desarrollo. |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Realizar modificación exitosamente  | Debe suceder en máximo 2 horas  |         |          |

## ASR FAM002: Agregar o modificar nuevos tipos de pruebas para nuevas tecnologías o versiones de productos

| ID                                | FAM002                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Desarrollador   | Agregar o modificar nuevos tipos de pruebas para nuevas tecnologías o versiones de productos   | Componente de Pruebas Practicas       | Tiempo de desarrollo |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| El tipo de prueba es implementada correctamente.  | Debe suceder en máximo 1 hora  |         |          |

# Punto de sensibilidad
Punto de sensibilidad: Tiempo de desarrollo para la mejora y expansión del sistema. Este abarca tanto el ASR FAM001, que se centra en la adición o cambio de algoritmos de analítica para la clasificación de candidatos, como el ASR FAM002, que se enfoca en agregar o modificar tipos de pruebas para nuevas tecnologías o versiones de productos. En ambos casos, se busca que las modificaciones o adiciones se realicen de manera exitosa dentro de un tiempo máximo de 2 horas y 1 hora, respectivamente.

# Estrategia de solución

Se implementó un enfoque arquitectónico macro utilizando el patrón de microservicios, lo que permite la modularización y la separación clara de responsabilidades. En este contexto, cualquier modificación realizada en el componente de pruebas no repercute en otros componentes que no dependen de él, garantizando una mayor flexibilidad y mantenibilidad del sistema.

A nivel micro, dentro del propio componente, se sigue un patrón de separación de responsabilidades por capas, identificadas como: models, logic, routes y schemas. Este enfoque favorece la organización y la claridad en el código, mejorando la legibilidad y facilitando el mantenimiento.

En específico, la lógica interna para agregar o cambiar un nuevo algoritmo se incorpora en la capa lógica, utilizando el patrón de inyección de dependencias. Esta estrategia facilita la flexibilidad al permitir el cambio fácil entre distintos algoritmos o componentes, mejorando la escalabilidad y la adaptabilidad del sistema a futuras modificaciones.

# Arquitectura de la solución



## Arquitectura MVC

![diagramas_atributos_de_calidad-FAM001 drawio](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/9b05995c-ddc2-4f08-a959-f2aa9f743133)

### Application
- Contiene todos los componentes de la aplicación.

### Routes
- Define rutas y maneja interacciones con el cliente.
- Comunica con los controladores para manejar solicitudes HTTP.

### Controllers
- Manejan la lógica de la aplicación.
- Reciben solicitudes de las rutas.
- Interactúan con la lógica de negocios y actualizan la base de datos.

### Logic
- Contiene la lógica de negocios principal.
- Maneja operaciones complejas antes de interactuar con la base de datos.

### Database
- Maneja la conexión y las interacciones con la base de datos.
- Define modelos de datos y ejecuta consultas.

### Views (OpenAPI, etc.)
- Representa las vistas expuestas por la aplicación.
- Puede incluir la interfaz OpenAPI generada automáticamente por FastAPI.

# Implementacion de la solucion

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

