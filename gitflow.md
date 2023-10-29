# Flujo de trabajo y Estrategia de versionamiento
En este proyecto se encuentra altamente optimizado utilizando AWS CodeCommit y siguiendo la metodología Gitflow. Aquí se detallan los aspectos clave de este proceso:

1. **Gestión del Código Fuente en CodeCommit:** 
El versionamiento del código fuente se lleva a cabo en AWS CodeCommit, lo que proporciona una plataforma segura y escalable para el almacenamiento y gestión de repositorios de Git. Esto permite un control efectivo del código y habilita las tareas de Integración Continua/Entrega Continua (CI/CD) a través de AWS CodePipeline.

2. **Flujo de Trabajo Basado en Gitflow:** 
El flujo de trabajo se adhiere al estándar Gitflow, donde se trabaja en una rama feature/<rama_desarrollo> que se crea a partir de la rama develop. Los cambios se implementan en esta rama de características, y se fusionan en develop una vez que un integrante considera que el trabajo cumple con los requisitos de la Historia de Usuario (HU), pasa exitosamente las pruebas y alcanza un nivel mínimo del 80% de cobertura de código, en particular para los microservicios. Tal como lo definimos para la estrategia de pruebas.

3. **Creación de Pull Requests a Develop:** 
Cuando el desarrollo de una historia de usuario o alguna funcionalidad complementaria se finaliza, se crea un Pull Request (PR) dirigido a la rama develop.La aprobación del PR se basa en la revisión de un integrante del equipo, previo a un despliegue, con el objetivo de no desplegar código que presenta errores o no cumple con los acuerdos mínimos de calidad. Se pueden acumular varias HU y funcionalidades antes de hacer un PR para despliegue.

4. **Creación de Pull Requests a Master:** 
Cuando el código está listo para su despliegue en la rama Develop, se crea un Pull Request (PR) dirigido a la rama master. A diferencia de un requisito estricto de aprobaciones, la aprobación del PR se basa en la revisión de un integrante del equipo, lo que permite una mayor flexibilidad y colaboración.

5. **Peer Review en los Pull Requests:** 
El proceso de Peer Review se activa cuando se solicita la aprobación de un PR. Si un PR no cumple con los criterios de aprobación o no pasa la revisión, se rechaza temporalmente para que se realicen las correcciones necesarias. Esto asegura la calidad del código antes de su integración en la rama master.

6. **Despliegue Automatizado:** 
Una vez que un PR a master es aprobado, el merge en la rama master inicia automáticamente el Pipeline de CI/CD. En este Pipeline, se automatizan las pruebas, y si alguna prueba falla o no se cumple con el requisito mínimo de cobertura de código, el despliegue de la característica no avanza.

7. **Gestión de Versiones y Corrección de Errores:** Al final de cada sprint, se crea una rama release con el número de sprint correspondiente. Dado que se llevarán a cabo tres sprints, las versiones se etiquetarán como release/1.0, release/2.0 y release/3.0. Además, para abordar correcciones de errores, se crearán ramas fix correspondientes.

Este enfoque garantiza que el código implementado cumpla con los estándares de calidad y, al mismo tiempo, automatiza el proceso de integración y despliegue, lo que contribuye a una mayor eficiencia y confiabilidad en el ciclo de desarrollo. Además, la infraestructura completa del proyecto se administra en AWS, lo que brinda un entorno confiable y escalable para respaldar este proceso.

![gitflow](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/a4c465ad-b578-499b-9683-61b824ef20e7)

# Acuerdos para el Desarrollo de Microservicios

1. **Tecnología FastAPI:** Todos los microservicios deben ser desarrollados utilizando el framework FastAPI. FastAPI proporciona una eficiente y moderna infraestructura para la creación de APIs web, lo que garantiza un alto rendimiento y facilidad de desarrollo.

2. **Estructura de Carpetas Estándar:** Los microservicios deben seguir la misma estructura de carpetas del proyecto base "MS Profiles". Esta uniformidad facilita la navegación, el mantenimiento y la colaboración entre los desarrolladores.

3. **Respuesta Predeterminada:** Los endpoints de los microservicios deben retornar un código de estado 200 (OK) por defecto. Esto asegura que las operaciones se completen exitosamente, a menos que se indique lo contrario.

4. **Patrón de Respuesta Estándar:** Las respuestas generadas por los microservicios deben seguir el patrón Result. En la definición de la respuesta, se debe incluir un objeto ResponseDto que contenga los siguientes campos:

    * **message:** Un mensaje que describa la operación realizada.
    * **data:** Los datos generados por el microservicio.
    * **errors:** Cualquier información relacionada con errores o excepciones.

5. **Documentación con Swagger:** Cada microservicio debe estar debidamente documentado utilizando Swagger versión 3.0.0. La documentación Swagger proporciona información detallada sobre los endpoints, los parámetros de entrada, los tipos de respuesta y ejemplos, lo que facilita la comprensión y el consumo de los servicios por parte de otros equipos y desarrolladores.

Estos acuerdos garantizan la consistencia, la calidad y la accesibilidad de los microservicios desarrollados, lo que contribuye a un proceso de desarrollo más eficiente y colaborativo. Además de facilitar las tareas de CI/CD en AWS, específicamente lo relacionado con el Api Gateway.
