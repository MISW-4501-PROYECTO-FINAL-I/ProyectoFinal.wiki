El proceso de "Flujo de trabajo y estrategia de versionamiento" en este proyecto se encuentra altamente optimizado utilizando AWS CodeCommit y siguiendo la metodología Gitflow. Aquí se detallan los aspectos clave de este proceso:

1. Gestión del Código Fuente en CodeCommit: El versionamiento del código fuente se lleva a cabo en AWS CodeCommit, lo que proporciona una plataforma segura y escalable para el almacenamiento y gestión de repositorios de Git. Esto permite un control efectivo del código y habilita las tareas de Integración Continua/Entrega Continua (CI/CD) a través de AWS CodePipeline.

2. Flujo de Trabajo Basado en Gitflow: El flujo de trabajo se adhiere al estándar Gitflow, donde se trabaja en una rama feature/<rama_desarrollo> que se crea a partir de la rama develop. Los cambios se implementan en esta rama de características, y se fusionan en develop una vez que un integrante considera que el trabajo cumple con los requisitos de la Historia de Usuario (HU), pasa exitosamente las pruebas y alcanza un nivel mínimo del 90% de cobertura de código, en particular para los microservicios.

3. Creación de Pull Requests a Master: Cuando el código está listo para su despliegue, se crea un Pull Request (PR) dirigido a la rama master. A diferencia de un requisito estricto de aprobaciones, la aprobación del PR se basa en la revisión de un integrante del equipo, lo que permite una mayor flexibilidad y colaboración.

4. Peer Review en los Pull Requests: El proceso de Peer Review se activa cuando se solicita la aprobación de un PR. Si un PR no cumple con los criterios de aprobación o no pasa la revisión, se rechaza temporalmente para que se realicen las correcciones necesarias. Esto asegura la calidad del código antes de su integración en la rama master.

5. Despliegue Automatizado: Una vez que un PR a master es aprobado, el merge en la rama master inicia automáticamente el Pipeline de CI/CD. En este Pipeline, se automatizan las pruebas, y si alguna prueba falla o no se cumple con el requisito mínimo de cobertura de código, el despliegue de la característica no avanza.

Este enfoque garantiza que el código implementado cumpla con los estándares de calidad y, al mismo tiempo, automatiza el proceso de integración y despliegue, lo que contribuye a una mayor eficiencia y confiabilidad en el ciclo de desarrollo. Además, la infraestructura completa del proyecto se administra en AWS, lo que brinda un entorno confiable y escalable para respaldar este proceso.



![Imagen de WhatsApp 2023-10-23 a las 00 13 42_3815588e](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/eb9ec953-3051-4843-ae55-d867a9739a82)

* El versionamiento del codigo fuente se realiza sobre CodeCommit de AWS para facilitar las tareas de CI/CD con CodePipeline. La infraestructura completa del proyecto la gestionamos sobre los servicios de AWS.
* El flujo de trabajo se realiza sobre una rama feature/<rama_desarrollo> creada a partir de develop. Luego se hace un merge sobre develop cuando el integrante considera que cumple con lo que pide la HU y, ademas, pasa los test y un minimo de cobertura de codigo
* La cobertura de codigo esta definido en un 90% para los microservicios. 
* Se crea un PullRequest a la rama master cuando se considera que el codigo esta listo para ser desplegado. 
* El pull request lo acepta un integrante del equipo, actualmente no tenemos una regla de un minimo de aprobaciones. 
* El Peer Review se realiza cuando se solicita una aprobacion de un pull request, sino pasa la aprobacion se rechaza para que se haga el cambio. 
* Al aprobar un pull request a master, el merge sobre master inicia el Pipeline para el despliegue automatizado. 
* En el Pipeline se automatiza los test, si falla o no se cumple con la covertura de codigo no se hace ningun despliege de la feature.

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/eb6ca941-ce04-46a3-b214-319ff1ca1fc2)