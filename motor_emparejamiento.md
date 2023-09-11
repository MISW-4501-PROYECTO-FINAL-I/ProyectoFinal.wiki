# Detalle Motor Emparejamiento
**Patrones de Arquitectura detallados componente Motor de Emparejamiento**<br>
La solicitud que llega al componente Motor de Emparejamiento es recibido por el sub componente receptor_solicitud el cual hace la consulta al componente Perfiles. La respuesta del componente Perfiles es recibida por el subcomponente Receptor_Respuesta el cual pasa esta información al sub componente de Analítica, el cual procesa la información y el resultado lo pasa al subcomponente Envio_Respuesta que se encarga de enviarlo al componente Validador. <br>
En este proceso se utilizó el principio GRASP, creador, en la clase Motor_Emparejamiento el cual es la clase responsable de crear las instancias de las otras clases que le pertenecen. Se utilizó el principio SOLID, de responsabilidad única, en Receptor_Solicitud, Receptor_Respuesta, Analitica y Envio_Respuesta. Por último, se piensa utilizar inyección de dependencias con la clase Analitica para desacoplarla de receptor_respuesta.

[Ver imagen](https://uniandes.sharepoint.com/:i:/r/sites/ProyectoFinal179/Documentos%20compartidos/General/Semana%205/componente_motor_emparejamiento.jpg?csf=1&web=1&e=KDX5Dg)

![componente_motor_emparejamiento](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/5db29394-5b27-440c-a923-93c67dbdc724)

# Detalle Validador
**Patrones de Arquitectura detallados componente Validador** <br>
Empezamos por el principio GRASP, el creador, el cual es la clase responsable de crear las instancias de las otras clases. En este caso del receptor, validador_respuesta y validador respuesta. El segundo principio utilizado es el principio SOLID, de responsabilidad única, utilizado en las clases que pertenecen al componente de nivel superior. Por último, el principio SOLID, Abierto/Cerrado que busca la extensibilidad de la clase Comprobador_Respuesta sin que se cambie la clase. Es decir, poder añadir nuevas funcionalidades sin que se modifique el código anterior.

[Ver imagen](https://uniandes.sharepoint.com/:i:/r/sites/ProyectoFinal179/Documentos%20compartidos/General/Semana%205/componente_validador.jpg?csf=1&web=1&e=dl8QGN)

![componente_validador](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/98792247/ac5c04c9-417d-4356-a975-edea6353d8fb)




