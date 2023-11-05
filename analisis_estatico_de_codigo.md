# Análisis estático de código

Integrar el análisis de uno de nuestros microservicios y de la aplicación web utilizando SonarCloud. La configuración y perfilamiento se llevaron a cabo utilizando Android Studio para la versión móvil y otros medios específicos para los microservicios y la aplicación web.

### Integración con SonarCloud

Con el fin de realizar esta actividad se implementaron los siguientes pasos: 

#### Configurar SonarCloud microservicio test

1. Se procedió a configurar el análisis estático de código para el microservicio de pruebas mediante SonarCloud.
La configuración se realizó a través de la interfaz de usuario de SonarCloud, accediendo al panel del proyecto mediante el enlace: https://sonarcloud.io/project/overview?id=abcjobs_ms-tests.
Es importante destacar que el acceso a este enlace requiere la autenticación mediante una cuenta de GitHub.


![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/454c323e-51df-45c9-a12f-13cfb8e94df8)


2. Este punto detalla la configuración realizada en el archivo testspect.yml en AWS para automatizar el análisis del proyecto en SonarCloud en cada ejecución de los pipelines. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/8c8307e2-97a1-4ba3-a470-c91a5c15f512)

3. Implementación CodeBuild en AWS

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/a08c23e4-fc18-4be8-ba9e-bf8d09494d20)

Se ejecutó  manualmente el proyecto de CodeBuild para asegurarnos  de que todo esté configurado correctamente. Se verificó  que las pruebas se ejecutarán  y que el análisis de código se realizó  como se espera esta tarea queda configurada para ejecutarse cada vez que se realice un nuevo pull request


![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/9b00f721-6298-4f3e-b285-e9d52c5a9693)

4. Finalizado el proceso ya tenemos disponibles los resultados en SonarCloud 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/132424e0-4611-451e-90f5-0f0761699df9)

En esta imagen podemos observar que el microservicio se encuentra en un estado "Passed", no hay errores críticos en el código, pero hay que tomar remediaciones en cuanto a la seguridad, ya que se han encontrado 6 vulnerabilidades. Es importante revisar las vulnerabilidades y seguridad del código.

#### Configuración de SonarCloud para la Aplicación Web:

Se llevó a cabo un proceso similar para la aplicación web, asegurándose de integrar el análisis estático de código a través de SonarCloud.
Los detalles específicos de la configuración se encuentran documentados en el panel de proyecto correspondiente en SonarCloud, accesible mediante el enlace https://sonarcloud.io/project/overview?id=abcjobs_app-web-fronted.

1. Configuración proyecto SonarCloud
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/7d11c2b5-0966-4d4b-9cd1-7a6aa959b62e)

2. Configuración testspec.yml
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/e8ec7c92-cd93-451e-a861-0e1cf52b302e)

3. Configuración CodeBuild
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/6fb1c4e0-e35f-408d-aa13-2cee4d0eb372)

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/b70828d1-eb89-4823-94c5-54d9ce4dfb2a)

4. Finalizado el proceso ya tenemos disponibles los resultados en SonarCloud 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/bdfc4c18-4744-4752-b984-864522179a43)



En el repositorio "app-web-fronted" ha fallado en el análisis de calidad del código, ya que se han encontrado 28 errores críticos. Aunque no se han encontrado vulnerabilidades críticas y no hay Bad Smells de código, sin embargo se necesita una mejora en la calidad del código. La cobertura de pruebas es mejor en comparación con el proyecto anterior, pero aún se puede mejorar. Se debe abordar los errores identificados para garantizar la calidad del código.




