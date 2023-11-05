# [Perfilamiento App Móvil con Android Studio](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/analisis_estatico_de_codigo#perfilamiento-app-m%C3%B3vil-con-android-studio)

## General

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/5936cbb2-4d46-4b52-af83-d897e9b17f1f)

La evaluación de la aplicación en estas tres dimensiones Memoria, CPU y Energía proporciona una visión integral y detallada de su rendimiento, destacando estrategias clave para la optimización y la eficiencia operativa.

Consumo de Memoria: el consumo de memoria en el pico más alto de actividad revela una compleja distribución. Con "Others" reservando la mayoría, se requiere un análisis más detallado para entender los procesos alternos. La dedicación significativa a "Native" sugiere una carga de procesos fundamentales, mientras que la asignación a "Code" indica una demanda intensiva de procesamiento. Estos insights sirven como guía para optimizaciones específicas y mejoras estructurales en la gestión de la memoria.

Uso de la CPU: La asignación de la CPU como "Light" durante el inicio y el pico más alto indica una estrategia adecuada de asignación de recursos. La carga moderada en la CPU implica que la aplicación tiene una mejor eficiencia energética, evitando la sobrecarga de procesos y preservando la capacidad de procesamiento para tareas esenciales. 

Consumo de Energía: La gráfica del consumo de energía destaca un bajo consumo, sin embargo no podemos evidenciar el consumo de red dado que desde el perfilador de Android Studio no se registraron datos para esta operación.
En resumen, este análisis global ofrece una visión integral que guiará estrategias de desarrollo, proporcionando un marco para mejoras específicas y un enfoque proactivo hacia la optimización continua en la evolución de la aplicación.


## CPU
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/60cd341f-4bda-4a5b-b887-ac33521a0ace)

Durante la fase inicial de la App, se enfatiza la sobresaliente actividad de los hilos tipo "Render Thread", encargados de construir la interfaz de la aplicación. En ese momento específico, se registra la presencia de 61 hilos en ejecución. Un análisis más detallado revela un instante crítico en la línea temporal, marcado a los 02.31 segundos, que pertenece al pico más alto de actividad. En este punto decisivo, la aplicación está asignando el 26% de la capacidad de la CPU para el consumo de memoria, de los cuales el 65% se destina a procesos catalogados como "Others".

Esta reflexión señala una repartición significativa de recursos en el sistema, indicando que la aplicación está dedicando una proporción importante de la potencia de procesamiento a la construcción y operación de la interfaz gráfica. El alto uso de hilos tipo "Render Thread" en este contexto apunta una carga considerable en términos de renderizado y manejo de elementos visuales en la aplicación.

En términos de uso de la CPU, el hecho de que el 65% de la memoria esté siendo consumido por métodos clasificados como "Others" resalta la necesidad de una valoración más profunda. La clase "Others" puede contener una variedad de procesos y subprocesos, y es fundamental identificar y entender el origen específico de estos procesos para mejorar la eficiencia general del sistema.

Este análisis técnico recalca la importancia de vigilar y entender la distribución de recursos en instantes críticos de la ejecución de la aplicación. Suministra una base para futuras optimizaciones, centrándose en la mejora de la eficacia de la interfaz gráfica y la tipificación de los procesos subyacentes que ayudan significativamente al consumo de recursos. El detalle estacional y el desglose porcentual brindan una visión precisa de la utilidad, permitiendo ajustes precisos para una ejecución más eficiente y fácil de la aplicación.

## Memoria

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/8647657a-e803-43a7-850e-311e1b720f74)

La fase inicial de la App se determina por un análisis minucioso de la retribución de la memoria, revelando un momento crítico en el pico más alto de actividad, registrado a los 2.36 segundos de la ejecución. En este momento clave, la retribución de memoria presenta una distribución específica entre distintas categorías, recalcando una complejidad organizada y una petición de recursos heterogénea.

* Consumo de Memoria en el Pico más Alto (2.36 segundos):
* "Others" Consume significativamente la mayor parte de memoria, sumando 57.1 megabytes (MB). Este componente, exige un análisis más minucioso para comprender los procesos específicos y su impacto en la eficiencia del  sistema.
*	"Code" Contribuye con 27 MB al consumo total de memoria. La categoría "Code" este hace referencia a la  memoria utilizada para almacenar instrucciones de código ejecutable, lo que sugiere una carga considerable de procesamiento.
*	"Stack": Representa 1.5 MB de la memoria empleada. Esta categoría se socia a la a memoria dedicada  en la gestión de las funciones y variables locales indicando una demanda moderada en este aspecto específico.
*	"Graphics": Muestra un consumo de 0MB, sugiriendo que, en este punto, la aplicación no necesita  asignaciones de memoria relevantes  para el manejo gráfico, lo cual puede ser una observación relevante para el rendimiento visual de la aplicación.
*	"Native": Utiliza 38.5 MB de memoria, indicando una carga importante de métodos nativos durante la etapa inicial, lo cual puede requerir una cuidado especial para optimizar la eficiencia y minimizar la huella de memoria.
*	"Java": Contribuye con 12.3 MB al total de la memoria empleada, sobresaliendo la intervención de procesos específicos basados en Java en el consumo general de recursos.

Total, de Empleabilidad de Memoria: La suma de estas categorías revela un total de 136.3 MB de memoria en uso en el pico más alto. Este análisis descriptivo suministra una visión minuciosa de cómo la aplicación determina y utiliza recursos de memoria críticos durante instantes clave de su cumplimiento.

Este nivel de detalle no solo facilita la identificación de áreas determinadas que pueden solicitar optimización, sino también se centra en las estrategias para el ajuste fino y mejoras de rendimiento, teniendo una utilización eficiente de los recursos utilizables y una experiencia de usuario más clara y aceptable.

## Energía

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/65d7a318-2b74-43af-b7d6-198af4b7772b)

En el análisis minucioso del consumo de energía al inicio de la aplicación, se revelan aspectos decisivos que ofrecen una comprensión profunda de la asignación de recursos y su impacto en la eficacia energética de la App 
Consumo de Energía al Inicio y en el Pico más Alto (2.35 segundos)
*	CPU Asignación "Light": En el momento de inicio y durante el pico más alto, la asignación de la CPU se cataloga como "Light". Esta clasificación apunta a  una carga de trabajo respectivamente moderada para la unidad central de procesamiento, mostrando un enfoque eficiente en el gasto de energía al obviar asignaciones intensivas de recursos que podrían afectar negativamente la eficacia energética.
*	Asignación de Network "None": Se observa que la asignación de la red se clasifica como "None". Este encuentro indica que, al principio y en el punto de máximo rendimiento (2.35 segundos), la APP no está incluyendo rápidamente la red para transferencia de datos, lo que puede ser un factor notable para la eficiencia energética, especialmente en App que dependen en gran medida de la conectividad en línea.
*	Asignación de Location "None": La asignación de ubicación se identifica como "None" tanto al inicio como en el pico más alto. Este resultado implica que la aplicación utiliza los servicios de ubicación lo que ayuda positivamente a la conservación de energía al no tener consultas innecesarias al sistema.







