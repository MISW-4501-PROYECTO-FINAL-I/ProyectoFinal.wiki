# Pipeline Microservicios Api REST y Web

* [Pipelines](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines?region=us-east-1&pipelines-meta=eyJmIjp7InRleHQiOiIifSwicyI6eyJwcm9wZXJ0eSI6InVwZGF0ZWQiLCJkaXJlY3Rpb24iOi0xfSwibiI6MTAsImkiOjB9)

* [Api Gateway](https://us-east-1.console.aws.amazon.com/apigateway/main/apis/1v3km6juul/resources?api=1v3km6juul&region=us-east-1)

## Microservicios
* [Pipeline Employees](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/employees-pipeline/view?region=us-east-1)
* [Pipeline Scores](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/scores-pipeline/view?region=us-east-1)
* [Pipeline Tests](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/tests-pipeline/view?region=us-east-1)
* [Pipeline Matchmaking Engine](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/matchmaking-engine-pipeline/view?region=us-east-1)
* [Pipeline Validators](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/validators-pipeline/view?region=us-east-1)
* [Pipeline Performance Evaluations](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/performance-evaluations-pipeline/view?region=us-east-1)
* [Pipeline Search Engine](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/search-engine-pipeline/view?region=us-east-1)
* [Pipeline Users](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/users-pipeline/view?region=us-east-1)
* [Pipeline Interviews](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/interviews-pipeline/view?region=us-east-1)
* [Pipeline Candidates](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/candidates-pipeline/view?region=us-east-1)
* [Pipeline Profiles](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/profiles-pipeline/view?region=us-east-1)
* [Pipeline Companies](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/companies-pipeline/view?region=us-east-1)
* [Pipeline Web](https://us-east-1.console.aws.amazon.com/amplify/home?region=us-east-1#/d3oxrj24xavama)

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/5956acb1-cb68-439e-a72a-a6d5fabbaedc)

## Aplicación Web
![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/45e7ab1b-5ec5-4c5b-beaa-2ac5b89f0d95)

# Documentación de Microservicios en AWS CodePipeline

## Descripción General

Este documento proporciona una guía completa sobre cómo implementamos y gestionamos los microservicios del proyecto en AWS CodePipeline. CodePipeline es una herramienta de automatización de extremo a extremo que nos permite a los equipos de desarrollo implementar de manera eficiente aplicaciones en la nube.

## Proceso de Despliegue

El proceso de despliegue de microservicios se divide en cuatro etapas principales:

### Etapa Source

En esta etapa, el código fuente de la aplicación se extrae de un repositorio de CodeCommit, desde la rama master. Es el punto de partida de todo el proceso de despliegue.

* Repositorios

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/8e48a7e2-3ea2-4cd5-b196-1d6aceccf06c)

* Contenido

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/9a2140c6-1a8b-429a-9b84-e10481718f72)

### Etapa Test

La etapa Test se enfoca en garantizar la calidad del código a través de pruebas unitarias y de cobertura. Utilizamos las siguientes bibliotecas y versiones:

- pytest==7.4.2
- coverage==7.3.2

Los comandos ejecutados son:

1. `coverage run -m pytest`: Este comando ejecuta pruebas unitarias utilizando pytest y registra información de cobertura.
2. `coverage report -m --fail-under=80`: Este comando genera un informe de cobertura y verifica que el código cumpla con un umbral mínimo del 80%. Si no se cumple, el despliegue se detiene.

La configuración de esta etapa se encuentra en el archivo `testspec.yml`.

* Archivo de configuración

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/f03f95c0-3553-4e4a-9304-6133aede54d4)

* Logs de ejecución

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/6ddeae78-8f42-45db-b860-d94ad1a1be70)

### Etapa Build

La etapa Build se encarga de la creación de la imagen de la aplicación y su almacenamiento en el registro de imágenes de contenedor Elastic Container Register (ECR) de AWS. Cada versión de la imagen se etiqueta como "latest," y la versión anterior se guarda sin etiqueta.

La configuración de esta etapa se encuentra en el archivo `buildspec.yml`.

* Archivo de configuración

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/a467c336-b7da-4869-adfc-521bc929b0ad)

* Logs de ejecución

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/1fb924f8-da93-4fdd-9b5c-f5ea387e826e)


### Etapa Deploy

En la etapa Deploy, la aplicación se despliega en el servicio de orquestación de contenedores Kubernetes de AWS (EKS). Utilizamos la imagen más reciente etiquetada como "latest" generada en la etapa Build.

Los archivos de configuración para esta etapa son `deployment.yml` y `k8s-service.yml`.

* Archivo de configuración

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/f7ef433c-9711-4dd6-ac9a-8dfc997750e5)

* Logs de ejecución

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/5858dfcb-ba72-48b2-a882-1859b8af43ba)

### Configuración Manual en AWS API Gateway

La última etapa implica la configuración manual de los servicios en el AWS API Gateway. En esta fase, se importa un Swagger con la documentación de los servicios que expone el microservicio. También se configura la gestión de políticas CORS (Cross-Origin Resource Sharing) y se definen manualmente los parámetros necesarios para los servicios.

Para facilitar esta etapa, hemos documentado previamente un conjunto de acuerdos para el desarrollo de microservicios.

![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/d6f83a59-3de5-4dd4-b680-4e8569229690)

## Beneficios

Este proceso ofrece un marco organizado y automatizado para desarrollar, probar y desplegar microservicios en un entorno AWS. Asegura la calidad del código, la documentación adecuada y la gestión eficiente del despliegue. El uso de AWS CodePipeline garantiza una implementación segura y confiable de tus microservicios en la nube.

## Etapas de ejecución Pipeline del microservicio Companies
![imagen](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/f34578aa-a638-4f89-9865-86dc5bb8431f)





