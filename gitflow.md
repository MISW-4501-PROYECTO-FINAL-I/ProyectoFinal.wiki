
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