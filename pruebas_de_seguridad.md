# pruebas_de_seguridad

En este conjunto de pruebas de seguridad, exploraremos con SonarCloud el código de uno de los microservicios de ABC Jobs para la identificación y mitigación de riesgos de seguridad en el código fuente. Desde vulnerabilidades conocidas hasta prácticas de codificación inseguras se tomaran en cuenta para reducir el riesgo frente  a posibles ataques.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/793c50a1-671f-44c2-893d-686607d60c66)

En la imagen anterior podemos ver que el proyecto tiene una calificación general (A), lo cual es positivo. Sin embargo, se deben revisar temas relacionados con Seguridad, Bad Smells y Coverage. Esto lleva a que el análisis de código no pase para este micro servicio.

Vulnerabilidades (8): Estas deben ser revisadas cuidadosamente, pueden ser puntos críticos de seguridad y afectar tanto el software como la infraestructura usada.

Code Smells (2): Son indicativos de posibles problemas en el diseño o implementación del código.

Cobertura (0.0%): La cobertura del código es 0.0%, sugiere que no se están realizando pruebas unitarias o la cobertura de las pruebas es baja. Sin embargo, esto corresponde a configuraciones de los test, no se esta generando el archivo XML que requiere SonarCloud para su respectivo analisis. 


![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/c00edadd-9673-457d-85e7-dc28596be910)

En la imagen anterior podemos ver más en detalle los puntos a revisar por nuestra parte.

## Code Smells

1. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/5cd843a4-7b43-44ca-94a2-8514c58c4f0a)

2.
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/aebfad6e-5b14-4385-853e-6b789566a6fe)

Regla S2275: 

La regla S2275 se refiere a casos en los que formatear una cadena generaría una excepción.
Puede generar un problema si, por ejemplo, una cadena formateada con % no devuelve el texto esperado debido a que algunos argumentos no se utilizan correctamente.

También cubre casos en los que una cadena formateada con str.format o una "f-string" no devuelve la cadena esperada debido a argumentos no utilizados.
En el caso de los registradores, se destaca que generarán un error si el mensaje no está formateado correctamente.

### Solución 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/43acb8f0-ab11-485e-b720-9b678dc673cf)

En este caso hemos eliminado la función Python f-string en el retorno del endpoint


## Seguridad

1. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/06be6be7-6b64-4072-a285-cfa059af4792)
2. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/4394b01e-dfb7-4959-9630-415f401642d7)

### Solución

1. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/6ff690d2-6630-45c1-bf06-f2de7faaaa50)

Dentro de nuestro Cluste de Kubernetes se configura un nuevo secret para almacenar la cadena de conexión a nuestra base de datos.

2. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/af02c11f-2f46-4ff9-83bb-0e7a32d6326b)
Dentro del archivo yaml se accede al secret guardado previamente para configurarlo como una variable de entorno

3. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/10f5b6fb-337d-4eb8-b701-478fdc23d25d)
Se eliminan los registros dentro del archivo DockerFile

4. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/49bb24ef-825c-4b15-ac3f-788ca63d61b0)

En el proyecto se importan las librerías necesarias para la lectura de las variables de entorno del POD en ejecución



![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/0a9e22ff-7cbc-4628-8a08-3df9a9f467a2)

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/9ca3ac1d-1c90-46c0-9f26-7558eb6cdb70)

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/2f0ab427-fe95-4ee6-b1ea-eb9a99cabf59)

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/53bd262b-3a3d-45ce-ba5b-9f614d02ff85)



![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/f59d03fd-02fb-4da4-9e12-5792a18ba3b0)

