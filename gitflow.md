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

Este enfoque garantiza que el código implementado cumpla con los estándares de calidad y, al mismo tiempo, automatiza el proceso de integración y despliegue, lo que contribuye a una mayor eficiencia y confiabilidad en el ciclo de desarrollo. Además, la infraestructura completa del proyecto se administra en AWS, lo que brinda un entorno confiable y escalable para respaldar este proceso.

![gitflow](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/a4c465ad-b578-499b-9683-61b824ef20e7)
