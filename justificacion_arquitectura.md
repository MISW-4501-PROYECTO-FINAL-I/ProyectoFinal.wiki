# Justificación Arquitectura
A continuación hacemos un desglose de cada vista que planteamos con su respectiva justificación, teniendo en cuenta:
- Estilo
- Tácticas
- Patrones 

## Vista: Funcional
### Modelo: Funcionnal
- Diagrama de componentes: <url del diagrama> 

Decidimos plantear el diagrama de componentes de la vista funcional, para entender la estructura funcional del sistema, identificar los roles y responsabilidades de los componentes y comprender cómo se comunican entre sí. El modelo nos da la posibilidad de pensar en la mejor manera de resolver escenarios de disponibilidad, escalabilidad y modificabilidad, que son los ASR seleccionados.

### Estilo: Microservicios
El estilo de microservicios permite tener independencia entre mis componentes (MotorEmparejamiento, Pruebas, Entrevistas, CandidatoS, Empresas), logrando responsabilidades únicas y así el cumplimiento del primer principio SOLID.

### Tácticas:
#### Táctica 1: Votación
Buscamos reducir el riesgo de errores o resultados incorrectos debido a fallas en una fuente de datos o algoritmo. Esto es esencial en un proceso de emparejamiento crítico para la selección de candidatos adecuados, representado en los componentes Validador y MotorEmparejamiento. El primero tiene la lógica de votación hacia el componente MotorEmparejamiento, este ultimo tiene la lógica de emparejamiento de candidatos con perfiles de empleo de las empresas, componente crítico para el sistema.  

#### Táctica 2: Detectar los ataques
Verificar la integridad de los mensajes que se envían a cada microservicio, el uso del HASH de sha256, en las propiedades del mensaje, para identificar que no ha cambiado y que se trata del mismo mensaje sin alteraciones y así determinar que los datos que se envían permitirán o no guardarse o actualizarse en la base de datos. En el diagrama tenemos los componentes Pruebas, Empresas, Entrevistas y Desempeño, cada uno de los cuales internamente implementan los componentes Token y Validacion, encargados de verificar la integridad de los mensajes recibidos.

#### Táctica 3: Resistir al ataque
El uso del componente Autenticador me permite verificar que el actor(persona o sistema) es quien dice ser, donde se envía una palabra clave para que el la reenvié a la API Gateway de nuevo y este valide la solicitud, el uso del componente de Autorizacion dentro de mi API Gateway me permite dar accesos a los usuarios autenticados y obtener el token de seguridad de cada microservicio que solicite la petición.

#### Táctica 4: Módulo dividido
La división de las funcionalidades en varios módulos cohesivos reduce el costo promedio de los cambios futuros y facilita el entendimiento del problema, por ejemplo, separar en módulos las funcionalidades de adicionar o cambiar nuevos algoritmos de analítica de emparejamiento de candidatos vs motor de búsqueda de candidatos. Esta división en módulos cohesivos lo vemos reflejado en MotorEmparejamiento y MotorBusqueda.

#### Táctica 5: Restringir dependencias
Queremos garantizar que la información que se desea modificar sea gestionada solo por los usuarios del sistema autorizados, antes siquiera de ejecutar la lógica de negocio que procesa la solicitud del usuario. Esto lo vemos reflejado en los compontes Pruebas, Empresas, Entrevistas y EvaluacionCandidatos, estos internamente tienen los componentes Token (Generar token, Validar token) y Validacion (validar hash que genera autorizador).

### Patrones: 
#### Patrón 1: API Gateway
Nos permite aislar la conexión directa del cliente a los microservicios de la aplicación, logrando tener un control de orquestación y asegurando políticas de seguridad de los componentes antes de enviar toda la transacción. En el diagrama el componente API Gateway cumple esta función, junto con los componentes internos Orquestador, Validador, Autenticador y Autorizador.

#### Patrón 2: Intermediario o Broker

Utilizaremos el patrón intermediario o Broker para la comunicación asincronica con el componente de Pruebas. Esto desacoplara el componente Pruebas y le permitirá escalar con más facilidad, al tiempo que  mejora la disponibilidad del sistema y reduce la complejidad del desarrollo. El Broker es el responsable de coordinar la comunicación (reenviar solicitudes & transmitir resultados o excepciones) entre el componente Pruebas y los componentes que se quieran comunicar con el.

#### Patrón n: xxx
- argumentación y donde se ve reflejado


## Vista: Despliegue

### Modelo despliegue

### Estilo: N-Niveles, Componente Conector y Asignación

### Tácticas
**Incremento de recursos:** 
Buscamos incrementar la capacidad de procesamiento de la infraestructura cuando se requiera mediante el uso de hilos que nos permitan trabajar en paralelo, esta táctica es importante para favorecer el procesamiento de pruebas de aspirantes.

**Reducir el tamaño de los módulos:** 
Buscamos hacer componentes más pequeños con el fin de la modificar los componentes ya existentes, esto favorece el agregar o modificar pruebas y nuevos algoritmos.
 


### Patrones

**Alta cohesión:** 
Buscamos que cada componente tenga una única responsabilidad para que un cambio en su lógica no afecte los demás componentes.

**Bajo acoplamiento:**  
Mediante el uso del bróker buscamos tener comunicación asíncrona dentro del proceso esto ayuda a un bajo acoplamiento.

**Única responsabilidad:** 
Cada componente se encarga de una sola parte de la funcionalidad del software.

**Fachada:** 
Nos permite mediante un Api Gateway administrar el acceso a los microservicios del negocio.


#### Patrón 1: Escalabilidad Horizontal

#### Patrón 2: Redundancia Activa

#### Patrón 3: Replicación

#### Patrón 4: Subcriptor-Publicador
Para el microservicio Pruebas se escogió el patrón Publicador/Suscriptor, es un tipo de comunicación asíncrono y escalable que separa los microservicios que producen mensajes de los servicios que los procesan. En este caso El microservicio Pruebas va a recibir mensajes que procesara y luego publicara su respuesta. Los mensajes que recibe incluyen la respuesta a una pregunta de un examen en ejecución, la solicitud de comenzar una prueba y otras. Los mensajes que publica incluyen la respuesta de cierto nivel de complejidad seleccionada, el resultado de un examen entre otras. 

#### Estilo por Capas: (Front, backend, Datos)


## Vista: Información

#### Patrón 1: Cohesión

#### Patrón 2: Acoplamiento

#### Patrón 3: Consistencia

#### Patrón 4: Única Responsabilidad

#### Patrón 5: Simplicidad
