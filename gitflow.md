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

7. **Gestión de Versiones y Corrección de Errores:** Al final de cada sprint, se crea una rama release con el número de sprint correspondiente. Dado que se llevarán a cabo tres sprints, las versiones se etiquetarán como **release/1.0.0**, **release/2.0.0** y **release/3.0.0**. Además, para abordar correcciones de errores, se crearán ramas fix correspondientes.

Este enfoque garantiza que el código implementado cumpla con los estándares de calidad y, al mismo tiempo, automatiza el proceso de integración y despliegue, lo que contribuye a una mayor eficiencia y confiabilidad en el ciclo de desarrollo. Además, la infraestructura completa del proyecto se administra en AWS, lo que brinda un entorno confiable y escalable para respaldar este proceso.

![gitflow](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/a4c465ad-b578-499b-9683-61b824ef20e7)

# Acuerdos para el Desarrollo de Microservicios

1. **Tecnología FastAPI:** Todos los microservicios deben ser desarrollados utilizando el framework FastAPI. FastAPI proporciona una eficiente y moderna infraestructura para la creación de APIs web, lo que garantiza un alto rendimiento y facilidad de desarrollo.

2. **Estructura de Carpetas Estándar:** Los microservicios deben seguir la misma estructura de carpetas del proyecto base construido como plantilla, el cual se encuentra en la rama `microservice_template` del repositorio `profiles`. Esta uniformidad facilita la navegación, el mantenimiento y la colaboración entre los desarrolladores.

```
microservice_template/
├── src/
│   ├── __init__.py
│   ├── application.py
│   ├── database.py
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── router_resource.py
│   │   ├── another_router.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── model_name.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── schema_name.py
├── tests/
│   ├── __init__.py
│   ├── test_resource.py
│   ├── test_other_resource.py
├── buildspec.yml
├── deployment.yml
├── k8s-service.yml
├── testspec.yml
├── Dockerfile
├── requirements.txt
├── README.md
├── .gitignore
├── .env
```
En donde:

* `microservice_template/`: directorio raíz del microservicio.
* `src/`: directorio con el código de la aplicación FastAPI.
* `application.py`: archivo principal o punto de entrada de la aplicación FastAPI.
* `databases/`: archivo que contiene la configuración y la gestión de bases de datos.
* `routers/`: Este directorio alberga los enrutadores de FastAPI que definen las rutas y manejadores de endpoints.
* `models/`: directorio donde se definen los modelos de datos utilizados por el microservicio.
* `buildspec.yml`: archivo que contiene las instrucciones que permiten ejecutar el proceso de compilación del microservicio: generar imagen Docker y publicarla en el servicio de `AWS ECR`, a partir de código fuente que se encuentra en `AWS CodeCommit`.
* `deployment.yml`: archivo que contiene las instrucciones que permiten ejecutar el proceso de despliegue del microservicio en `AWS CodeBuild`: obtener la imagen Docker del servicio `AWS ECR` y publicarla en el culster de Kuberntes mediante el servicio `AWS EKS`
* `k8s-service.yml`: archivo que contiene la definición del servicio de Kubernetes. 
* `testspec.yml`: archivo que contiene las instrucciones que permiten ejecutar las pruebas unitarias del microservicio.
* `Dockerfile`: archivo que contiene las instrucciones para generar la imagen del microservicio.
* `requirements.txt`: archivo que enumera las dependencias de Python necesarias para el proyecto.
* `.env`: archivo que contiene las variables de entorno, como las credenciales de la base de datos o la configuración de la aplicación.

3. **Respuesta Predeterminada:** Los endpoints de los microservicios deben retornar un código de estado `200` (OK) por defecto. Esto asegura que las operaciones se completen exitosamente, a menos que se indique lo contrario.

4. **Patrón de Respuesta Estándar:** Las respuestas generadas por los microservicios deben seguir el patrón _Result_. En la definición de la respuesta, se debe incluir un objeto `ResponseDto` que contenga la siguiente estructura:

```
{
    "message": "SUCCESS",
    "data": [],
    "errors": ""
}
```
En donde:

* `message`: un mensaje que describa la operación realizada.
* `data`: los datos generados por el microservicio.
* `errors`: cualquier información relacionada con errores o excepciones.

5. **Documentación con Swagger:** Cada microservicio debe estar debidamente documentado utilizando `Swagger` versión 3.0.0. La documentación `Swagger` proporciona información detallada sobre los endpoints, los parámetros de entrada, los tipos de respuesta y ejemplos, lo que facilita la comprensión y el consumo de los servicios por parte de otros equipos y desarrolladores.

Estos acuerdos garantizan la consistencia, la calidad y la accesibilidad de los microservicios desarrollados, lo que contribuye a un proceso de desarrollo más eficiente y colaborativo. Además de facilitar las tareas de CI/CD en AWS, específicamente lo relacionado con el Api Gateway.

# Acuerdos para el Desarrollo Web y Móvil
Se va a utilizar **Semantic Versioning (SemVer)** como estrategía de versionamiento de las aplicaciones (web y móvil). SemVer es una estrategia de versionamiento muy común y ampliamente aceptada en la industria. SemVer se basa en un formato de tres números, como `X.Y.Z`, donde:

* `X`: número de versión principal (Mayor). Incrementa cuando se realizan cambios incompatibles con versiones anteriores.
* `Y`: número de versión secundaria (Menor). Incrementa cuando se agregan funcionalidades de manera retrocompatible.
* `Z`: número de versión de revisión (Parche). Incrementa cuando se realizan correcciones de errores retrocompatibles.

En la aplicación móvil, el número de la versión se encontrará visible en el _footer_ del menú principal, al cual se puede acceder pulsando el botón del menú ubicado en la parte superior izquierda, o deslizando de izquierda a derecha.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/39a38010-9bc5-45a0-bbd9-ef33e707ce3c)


En la aplicación web, el número de la versión se encontrará visible en el _footer_ 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/28535ab0-a1f7-4926-b797-5cfde59f6def)



