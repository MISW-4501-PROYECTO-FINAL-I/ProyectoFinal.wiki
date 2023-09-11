# Entregable Semana 5

Para la semana 5 nos enfocamos en corregir la documentación del proyecto, acorde a la retroalimentación recibida en la semana 4. Agregamos detalle sobre los modelos de información, funcional y despliegue, además, detallamos la estructura interna de los componentes MotorEmparejamiento y Validador. 

# Evidencias
- [Vista de información](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/vista_de_informacion)
- [Vista funcional](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/vista_funcional)
- [Vista de despliegue](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/vista_de_despliegue)
- [Motor Emparejamiento](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/motor_emparejamiento)
- [Justificación Arquitectura](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura)
- [Diseño de experimento](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/experimento_arquitectura_1)
- [Refinamiento estrategia de pruebas](https://uniandes.sharepoint.com/:w:/r/sites/ProyectoFinal179/_layouts/15/Doc.aspx?sourcedoc=%7B1EA07101-DD81-42A8-B4A0-F1B6B871EF2C%7D&file=estrategia-pruebas.docx&action=default&mobileredirect=true)
- [Plan de trabajo y tablero](https://github.com/orgs/MISW-4501-PROYECTO-FINAL-I/projects/1)
- [Showcase](https://uniandes.voicethread.com/share/24225482/)

# Rectificación
Teniendo en cuenta la Rúbrica de Calificación de la semana 4, hicimos los siguientes cambios: 
- Se mejora la consistencia entre las vistas presentadas, especialmente entre el modelo de componentes y el modelo de despliegue.
- Se quitan los componentes funcionales Orquestador, Autenticador y Autorizador del componente Api Gateway. 
- Se remueve el componente Orquestador, su funcion la cumple el componente Api Gateway.
- Agregamos el componente Usuarios que contiene a los componentes Autenticador y Autorizador
- El componente Api Gateway es el encargado del descubrimiento de los microservicios, previamente se validan los permisos conectandose a los componentes Autenticador y Autorizador.
- El MotorEmparejamiento no implementa al componente Validador, están separados.
- Se actualizan los conectores involucrados y sus actores. 
