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
El estilo de microservicios permite tener independencia entre mis componentes (MotorEmparejamiento, Pruebas, Entrevistas, PortalCandidato, PortalEmpresa), logrando responsabilidades únicas y así el cumplimiento del primer principio SOLID.

### Tácticas:
#### Táctica 1: Votación
Buscamos reducir el riesgo de errores o resultados incorrectos debido a fallas en una fuente de datos o algoritmo. Esto es esencial en un proceso de emparejamiento crítico para la selección de candidatos adecuados, representado en los componentes Validador y MotorEmparejamiento. El primero tiene la lógica de votación hacia el componente MotorEmparejamiento, este ultimo tiene la lógica de emparejamiento de candidatos con perfiles de empleo de las empresas, componente crítico para el sistema.  

#### Táctica n: xxxx
- argumentación y donde se ve reflejado
### Patrones: 
#### Patrón 1: xxx
- argumentación y donde se ve reflejado
#### Patrón n: xxx
- argumentación y donde se ve reflejado

## Vista: Despliegue


## Vista: Información