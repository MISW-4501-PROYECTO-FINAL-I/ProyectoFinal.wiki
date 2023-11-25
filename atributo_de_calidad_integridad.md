# Integridad

## ASR INT001: Guardar información de registro de la empresa

### Enunciado del ASR


| ID                                | INT001                                             | Versión           | 1                   |
| -------------  | ---------------  | ---------------  | ---------------  |
| **Fuente**                       | **Estímulo**                                                | **Artefacto**     | **Ambiente**        |
| Empresa   | Guardar información de registro de la empresa   | Sistema       | Operación normal |
| **Respuesta**                     | **Medida de la Respuesta**                                   |                   |                     |
| Los datos guardados corresponden a los que se digitó en el formulario de registro  | Debe suceder el 100% de las veces  |         |          |


### Historia de Arquitectura

* [HA ABCJ-74: Crear empresa](https://proyecto-final-15.atlassian.net/browse/ABCJ-74)

### Historia de Usuario

* [HA ABCJ-97: Registrar empresa](https://proyecto-final-15.atlassian.net/browse/ABCJ-97)

### Punto de sensibilidad

El requisito establece que la correspondencia entre los datos guardados y los datos ingresados en el formulario de registro debe ser del 100% en todas las instancias. Lo que significa que cualquier desviación de este estándar se consideraría inaceptable. En otras palabras, se espera que el sistema sea extremadamente preciso en la tarea de guardar información de registro.

### Estrategia de solución

La implementación de encriptación de datos es crucial para mitigar riesgos de seguridad, incluyendo ataques como el "man-in-the-middle". La encriptación ayuda a proteger la confidencialidad y la integridad de la información durante su transmisión, haciendo que sea difícil o imposible para un atacante interceptar o manipular los datos.

Al utilizar encriptación de datos, especialmente en entornos donde se recopila o transmite información sensible, como en el caso de guardar información de registro de una empresa, se añade una capa adicional de seguridad para favorecer nuestro ASR. Esto significa que, incluso si un atacante logra interceptar la comunicación entre el cliente y el servidor ("man-in-the-middle"), los datos estarán cifrados y serán incomprensibles sin la clave de desencriptación correspondiente.

### Arquitectura de la solución

![diagramas_atributos_de_calidad-INT001](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/4fd7a240-d504-49ae-9634-1236f1e30f0f)


### Implementación de la solución

#### Front

* Se crea función de encriptación de los datos en el modulo Register.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/b352ca9a-d20b-436a-af4b-5ab79b1e53a2)

* Seguido a esto se realiza la encriptación de los datos sensibles antes de hacer el envió al back

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/40f5dadf-c6f0-457e-aa78-706735d98510)

#### Back

* Se crea componente llamado token y se le asigna  la responsabilidad de desencriptar datos utilizando el algoritmo de cifrado AES (Advanced Encryption Standard)

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/2868f15c-41a1-439d-a2f5-e830d39c96a6)

* Se crea componente llamado validation, la responsabilidad principal de esta función es validar y procesar un campo desencriptado, eliminando caracteres no deseados y lanzando una excepción específica si se encuentra algún problema durante el proceso.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/e2129f53-7fd9-4551-9167-02d9573a0c0a)



### Pruebas de la implementación 

* Diligenciamiento formulario registro empresa, en paralelo podemos ver en la consola del navegador que aún no se a enviado datos, para esta prueba hemos incluido que se imprima en consola los datos que serán enviados

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/c274b020-c062-424f-b2bc-181b95f6af6e)

* una vez enviados los datos podemos ver  en la consola los datos encriptados, los cuales corresponden al nombre y correo electrónico de la empresa

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/ac89c0c6-3a2d-4637-8016-d99d03b63c28)

* Configuración Postman con los datos generados en el paso anterior. Podemos ver como se crea el registro exitosamente

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/57b96b5e-7b08-4d46-8869-f7f894ca1222)

* Configuración Postman con los datos generados en el paso anterior cambiando la cadena encriptada. Podemos ver como se genera el respectivo error

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/33781e1d-945f-4800-a128-249f1fec6ee6)











