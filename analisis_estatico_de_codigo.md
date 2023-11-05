# Análisis estático de código

De acuerdo con el plan de pruebas establecido para la semana 4, se implementó la configuración necesaria para integrar el análisis de uno de nuestros microservicios, así como de la app web, en el caso de la versión móvil usamos Android Studio para el perfilamiento:

### Integración con SonarCloud

Con el fin de realizar esta actividad se implementaron los siguientes pasos: 

#### Configurar SonarCloud microservicio test

1. Para ver los detalles del dashboard del proyecto ingresar al siguiente enlace https://sonarcloud.io/project/overview?id=abcjobs_ms-tests, importante iniciar sesión con una cuenta de github.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/454c323e-51df-45c9-a12f-13cfb8e94df8)


2. Seguido a esto se configuró esta información en el archivo testspect.yml en aws para que en cada ejecución de los pipeline se realice este análisis 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/8c8307e2-97a1-4ba3-a470-c91a5c15f512)

3. Implementación CodeBuild en AWS

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/a08c23e4-fc18-4be8-ba9e-bf8d09494d20)

al lanzar un nuevo pull request podemos ver como se ejecuta dentro del pipeline  analisis del codigo usando sonar scanner

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/9b00f721-6298-4f3e-b285-e9d52c5a9693)

Finalizado el proceso ya tenemos disponibles los resultados en SonarCloud 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/132424e0-4611-451e-90f5-0f0761699df9)

En esta imagen podemos observar que el microservicio se encuentra en un estado "Passed", no hay errores críticos en el código, pero hay que tomar remediaciones en cuanto a la seguridad, ya que se han encontrado 6 vulnerabilidades. Es importante revisar las vulnerabilidades y seguridad del código.





### Perfilamiento App Móvil con Android Studio 

