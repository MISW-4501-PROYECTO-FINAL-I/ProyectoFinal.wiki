# pruebas_de_seguridad

En este conjunto de pruebas de seguridad, exploraremos con SonarCloud el código de uno de los microservicios de ABC Jobs para la identificación y mitigación de riesgos de seguridad en el código fuente. Desde vulnerabilidades conocidas hasta prácticas de codificación inseguras se tomaran en cuenta para reducir el riesgo frente  a posibles ataques.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/793c50a1-671f-44c2-893d-686607d60c66)

En la imagen anterior podemos ver que el proyecto tiene una calificación general (A), lo cual es positivo. Sin embargo, se deben revisar temas relacionados con Seguridad, Bad Smells y Coverage. Esto lleva a que el análisis de código no pase para este micro servicio.

Vulnerabilidades (8): Estas deben ser revisadas cuidadosamente, pueden ser puntos críticos de seguridad y afectar tanto el software como la infraestructura usada.

Code Smells (2): Son indicativos de posibles problemas en el diseño o implementación del código.

Cobertura (0.0%): La cobertura del código es 0.0%, sugiere que no se están realizando pruebas unitarias o la cobertura de las pruebas es baja. Sin embargo, esto corresponde a configuraciones de los test, no se esta generando el archivo XML que requiere SonarCloud para su respectivo analisis. 


![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/c00edadd-9673-457d-85e7-dc28596be910)

En la imagen anterior podemos ver más en detalle los puntos a revisar por nuestra parte.

Luego de realizar los cambios sugeridos por SonarCloud tenemos el siguiente resultado

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/b5e617bd-cc04-477a-b88c-afd95a0324f3)

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/1a7b1b84-d8ec-4d63-b834-3bf83146f33f)

# Descripción y solución

## Code Smells

La regla S2275 se refiere a casos en los que formatear una cadena generaría una excepción.
Puede generar un problema si, por ejemplo, una cadena formateada con % no devuelve el texto esperado debido a que algunos argumentos no se utilizan correctamente.

También cubre casos en los que una cadena formateada con str.format o una "f-string" no devuelve la cadena esperada debido a argumentos no utilizados.
En el caso de los registradores, se destaca que generarán un error si el mensaje no está formateado correctamente.


1. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/5cd843a4-7b43-44ca-94a2-8514c58c4f0a)

2.
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/aebfad6e-5b14-4385-853e-6b789566a6fe)



### Solución 

En este caso hemos eliminado la función Python f-string en el retorno de los Endpoint

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/43acb8f0-ab11-485e-b720-9b678dc673cf)



## Seguridad

El uso de ENV y ARG para manejar secretos puede dar lugar a la divulgación de información sensible en un ámbito inapropiado.

Las instrucciones ARG y ENV en un archivo Dockerfile se utilizan para configurar la construcción de la imagen y el entorno del contenedor, respectivamente. Ambos pueden utilizarse durante el tiempo de construcción de la imagen, durante la ejecución de comandos en el contenedor, y ENV también se puede utilizar en tiempo de ejecución.

En la mayoría de los casos, los límites de confianza se violan cuando un secreto se expone en un repositorio de código fuente o en un entorno de implementación no controlado. Personas no autorizadas que no necesitan conocer el secreto podrían obtener acceso a él. Posteriormente, podrían utilizarlo para obtener acceso no deseado a servicios o recursos asociados.

1. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/06be6be7-6b64-4072-a285-cfa059af4792)

2. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/0a9e22ff-7cbc-4628-8a08-3df9a9f467a2)

3. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/4394b01e-dfb7-4959-9630-415f401642d7)

4. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/2f0ab427-fe95-4ee6-b1ea-eb9a99cabf59)

5. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/53bd262b-3a3d-45ce-ba5b-9f614d02ff85)


### Solución

Dentro de nuestro Cluster de Kubernetes se configura un nuevo secret para almacenar la cadena de conexión a nuestra base de datos.

1. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/6ff690d2-6630-45c1-bf06-f2de7faaaa50)

Dentro del archivo yaml se accede al secret guardado previamente para configurarlo como una variable de entorno.

2. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/af02c11f-2f46-4ff9-83bb-0e7a32d6326b)

Se eliminan los registros dentro del archivo DockerFile.

3. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/10f5b6fb-337d-4eb8-b701-478fdc23d25d)

En el proyecto se importan las librerías necesarias para la lectura de las variables de entorno del POD en ejecución.

4. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/49bb24ef-825c-4b15-ac3f-788ca63d61b0)

Se hace uso del servicio de AWS llamado Secrets Manager  para la administración de información de conexión a SonarCloud y configuraciones de los Pipelines para cada micro servicio.

5. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/81ae2733-df8d-4e1e-a075-52abd3cf570d)

Dentro de los archivos yaml para cada etapa de los Pipeline se agrega las respectivas variables de entorno.

6. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/5390b2b7-87aa-4da3-a9dd-947fd58e93b0)

Se reemplaza la función Random por Secrets de Python, esta proporciona una fuente más segura de generación de números aleatorios. Está diseñada específicamente para aplicaciones en las que la seguridad es esencial.

7. 
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/ea9a9696-de90-4a71-8506-087c1dce801f)




## Coverage

La cobertura de código mide la proporción del código fuente que es ejecutada durante la ejecución de las pruebas automatizadas. En otras palabras, indica cuántas líneas de código son evaluadas por las pruebas automatizadas en comparación con el total de líneas de código en el proyecto. Este análisis ayuda a identificar áreas del código que no están siendo probadas, lo que podría aumentar el riesgo de errores no detectados.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/f59d03fd-02fb-4da4-9e12-5792a18ba3b0)

### Solución

Dentro del archivo testespec.yaml se incluye la instrucción para la generación del archivo xml tomado por SonarCloud

1. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/b9c61721-9beb-473e-bc00-02d2b752d552)



