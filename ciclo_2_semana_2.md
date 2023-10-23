# Semana 2

Criterios de revisión

A continuación encuentra los criterios que serán evaluados en la entrega:

#    Evidencias de avance DevOps

##    Commits / PullRequest
Se muestra evidencias del microservicio Candidates. Para los otros microservicios se sigue la misma estrategia.

* Historico Pull Request

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/1b6d7f53-038b-4a6d-a3bf-90a70e8d5c49)

* Detalle de aprovacion de un Pull Request

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/188bff74-e06d-40ed-9d9d-b21c445fcedc)

##    Flujo de trabajo y estrategia de versionamiento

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

##    Ejecución de pruebas 
* En ambiente local del desarrollador
#### Microservicio Empresas (Companies)
![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/f05483f8-45cd-42ce-9d81-97351cbf2523)

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/34d99f37-64b2-4e69-ab80-99554132c292)

#### Pruebas App móvil
![coverage mobile](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/4a0329ac-8c77-430b-837d-79604514a3ee)

#### Pruebas App Web
![coverage web](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/98473ba5-fdfe-4934-9f7b-28fd7acab0f6)

* En la etapa Test del Pipeline

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/2dd95965-f0b2-4a28-a9e8-053232059bca)

## Peer Review
Cuando un codigo que se quiere hacer merge no cumple con lo requerido el revisor rechaza el pull request, deja un comentario con el cambio que se debe realizar.

* [Link evidencias](https://us-east-1.console.aws.amazon.com/codesuite/codecommit/repositories/candidate/pull-requests/35/activity?region=us-east-1)

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/7bb027e0-37d7-4b52-89df-0e8d6879cdda)

## Flujo completo Pipeline

* [Enlace al video](https://uniandes.sharepoint.com/:f:/s/ProyectoFinal179/EjBlln57s29PteT48bRk1UQBkAHZDmFm-26h2g5wxAdWlg?e=3MTlQz) 

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/f322a8be-15d5-4fa2-b080-83e6ff91a6d8)


#    Evidencias de cierre sprint

![sprint1_closed](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/8d1ce67c-2858-41c9-8820-8df1caa922cc)


##    Burndown chart

![burndown_chart](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/907bd72c-e0ea-4917-9c94-d0e1f21d674d)

##    Velocity chart

![Velocity_chart](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/f850b27f-3175-4dc5-ba06-a8c198192501)

##    Value chart

![value_chart](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/e66d4d31-39a7-4d70-91c4-2513b33270cd)

##    Releaseburndown chart 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/d8b0fc18-22df-4a30-b34f-f23723adb432)

##    Codecoverage chart 

![Codecoverage chart](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/f46e623b-321f-41df-befa-5d46ad801cd4)

##    Retrospectiva

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/99267339/67359067-cbe8-44cb-8135-9ffb1e82f7f4)

#    Historias de usuario detalladas del Sprint 2

[Backlog HU](https://proyecto-final-15.atlassian.net/jira/software/projects/ABCJ/boards/1/backlog?epics=visible)

#    Tablero del Proyecto 

* [Tablero Sprint 2](https://proyecto-final-15.atlassian.net/jira/software/projects/ABCJ/boards/1)
* [Tablero Tareas GitHub](https://github.com/orgs/MISW-4501-PROYECTO-FINAL-I/projects/1)

#    Video con evidencias incluido funcionalidad

[Video](https://voicethread.com/share/25147155/)
