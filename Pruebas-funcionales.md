# Pruebas funcionales

* [Video demo](https://uniandes.sharepoint.com/:v:/s/ProyectoFinal179/Ef6p8Jvp0qtAr5bNpk_VeHMBrS9n18JOe_l4R61gjBu34g?e=A1mIUo)
* [Descarga archivo configuración](https://uniandes.sharepoint.com/:u:/r/sites/ProyectoFinal179/Documentos%20compartidos/General/Ciclo2/web.cy.js)

## Historias de usuario validadas

#### Pruebas como Candidato
* ABCJ-99 Registrar candidato 
* ABCJ-48 Realizar login como candidato
* ABCJ-50 Listar entrevistas programas candidato

#### Pruebas como Empresa
* ABCJ-97 Registrar empresa
* ABCJ-45 Realizar login como empresa
* ABCJ-35 Crear un proyecto

#### Pruebas como Empleado ABC Jobs
* ABCJ-130 Realizar login como empleado de ABC Jobs
* ABCJ-231 Registro de resultado de una prueba técnica a un candidato


## Ejecución de pruebas
### ABCJ-99 Registrar candidato
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/7867a433-104a-47c9-95f4-2f4cef0f278b)

1.	Campos  de registro de candidato

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/43c497b9-5447-4ab3-9260-ec7f9916dffe)

2.	Diligenciamiento campos registro de candidato

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/394a3e57-7aa9-45a2-a065-b3dae4c69cbf)

#### Descripción

Se realizan las pruebas E2E, ejecutándose de manera óptima y sin errores, con cada una de las siguientes iteraciones. 
1.	Se realiza la visita a la página de inicio de sesión y se espera 2 segundos para asegurar que la página se cargue.
2.	Se navega a la página de registro haciendo clic en el enlace correspondiente.
3.	Se selecciona el rol de "candidato" en el formulario.
4.	Se completan los campos del formulario con datos generados aleatorios utilizando Faker.
5.	Se marca una casilla de verificación.
6.	Se verifica que el texto "Registrarme" esté presente en la caja de registro.
7.	Se hace clic en el botón "Registrarme".


### ABCJ-48 Realizar login como candidato

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/fd20ca1c-4598-4fc0-827e-99307e44d006)

1.	Acceso del candidato

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/7308a9af-f3f9-4f53-acbc-84e1a4251c90)

2.	Diligenciamiento de campos “usuarios” y “contraseña” 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/e015b775-1be8-4925-9a01-55c6ca04608a)

3.	Validación de candidato 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/37f9b3cf-a97f-4e1f-a091-9bb1f2d94541)

4.	Validación menú : Inicio, Perfil, Entrevistas y Pruebas

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/adc8800e-893e-4f6d-9248-ab869c1aae5c)

#### Descripción

Se realizan las pruebas E2E, ejecutándose de manera óptima y sin errores, con cada una de las siguientes iteraciones. 

1.	Se inicia sesión como candidato proporcionando credenciales previamente registradas.
2.	Se verifica la navegación después del inicio de sesión, asegurándose de que se muestre las pestañas esperadas en la barra de navegación y en el menú izquierdo muestra al candidato el Inicio, Perfil, Entrevistas y Pruebas. 

### ABCJ-50 Listar entrevistas programas candidato

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/dc5a90cb-d578-493e-a7cb-53320e5335ca)

1.	Validación del candidato 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/aa68a9f4-634f-4160-87ce-2f2e30c70444)

2.	Validación y visualización de entrevistas del candidato, en el campo entrevistas

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/591a7923-1b3b-48a8-a892-47f527ff497e)

#### Descripción
Se realizan las pruebas E2E, ejecutándose de manera óptima y sin errores, con cada una de las siguientes iteraciones.

1.	Se inicia sesión como candidato.
2.	Se navega a la lista de entrevistas.
3.	Se verifica que la página de filtro y el historial de entrevistas estén presentes.

### ABCJ-97 Registrar empresa

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/725d1b3e-c3e1-4ab4-99ad-c24f3ab5bd6e)

1.	Validación de usuario

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/636d684a-c03e-46f7-9b90-358327e56a19)

2.	Campos registro de compañía 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/00c1c590-0150-4185-8069-011cae06814a)

#### Descripción 

Se realizan las pruebas E2E, ejecutándose de manera óptima y sin errores, con cada una de las siguientes iteraciones.

1.	Se visita la página de inicio de sesión.
2.	Se navega a la página de registro.
3.	Se selecciona el rol de "compañía".
4.	Se completan los campos del formulario con datos generados aleatorios.
5.	Se marca una casilla de verificación.
6.	Se verifica que el texto "Registrarme" esté presente en la caja de registro.
7.	Se hace clic en el botón "Registrarme".

### ABCJ-45 Realizar login como empresa

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/0b34ff28-e8b5-43f2-8934-00fec615538c)

1.	 Validación de acceso 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/4ebe6e56-633c-4338-9df6-e092aca721b5)

2.	Diligenciamiento de campos 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/6d72378d-f291-4cd7-a231-a9145a2c87b3)

3.	 Validación y visualización de compañía y menús: Inicio, Perfil, Proyectos, Entrevistas, Buscar candidatos y Calificar candidatos.

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/5a37486d-89d5-45b5-b630-8b23a88effea)

#### Descripción

Se realizan las pruebas E2E, ejecutándose de manera óptima y sin errores, con cada una de las siguientes iteraciones.
1.	Se inicia sesión como compañía proporcionando credenciales previamente registradas.
2.	Se verifica la navegación después del inicio de sesión, asegurándose de que se muestren las pestañas esperadas en la barra de navegación.

### ABCJ-35 Crear un proyecto

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/dbefa998-d6a4-4999-94f8-b8f09946a31a)
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/6792c94d-2762-472b-b380-1e84b16910d2)

1.	Validación de usuario 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/36ca1a6a-b09d-4e33-bb5b-ee47a2990b6b)

2.	Visualización de los campos del menú “nuevo proyecto” tales como: Nuevo proyecto, nombre de los proyectos, fecha de inicio, estado, ver y eliminar. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/48272e5d-1faf-4e53-a088-3a794608afff)

3.	Crear nuevo proyecto: se diligencian los campos de Nombre del proyecto, descripción y fecha de inicio y clic en crear proyecto 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/06910f6d-a484-403a-bb7b-7f8505b85a8b)

4.	Proyecto creado con éxito 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/ce7c431d-6b5f-4075-bbd1-9dfae40aa9ea)

#### Descripción 

Se realizan las pruebas E2E, ejecutándose de manera óptima y sin errores, con cada una de las siguientes iteraciones.

1.	Se inicia sesión como compañía.
2.	Se navega a la sección de proyectos y se inicia la creación de un nuevo proyecto.
3.	Se completa el formulario del nuevo proyecto con datos generados aleatorios.
4.	Se verifica que las pestañas específicas de la página del proyecto estén presentes después de la creación.

### ABCJ-130 Realizar login como empleado de ABC Jobs

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/dd9a3362-fa98-4571-b26a-bf77bbe4c405)

1.	Validación de empleado

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/a29dfe23-d781-4049-ba4b-b8eed663b239)

2.	Acceso a empleado: verificación de los campos: Inicio, Perfil, Entrevistas y Pruebas  

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/a2d056c8-fd7f-45d6-a5e1-da83b1d255b6)

#### Descripción

1.	Se inicia sesión como empleado proporcionando credenciales previamente registradas.
2.	Se verifica que el mensaje "Ingrese sus credenciales para acceder a nuestro portal" esté presente en la caja de la tarjeta.
3.	Se hace clic en el botón "Iniciar sesión".
4.	Se espera y se verifica la presencia de las pestañas en la barra de navegación: 'Inicio', 'Perfil', 'Proyectos', 'Entrevistas', 'Pruebas'.

### BCJ-231 Registro de resultado de una prueba técnica a un candidato

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/60e407ad-54a3-4593-9a45-e62321f12f4e)
![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/bd60ef06-b4fe-4546-92fe-33292c97d957)

1.	Validación de usuario 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/0b89f4e8-4cbd-412d-9720-5d799feb878d)

2.	Visualización de los campos sección pruebas: Id, compañía, Nombre de la prueba, Fecha de presentación, Calificación, Tipo de prueba y botón de ver. 

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/4b2e73fe-7ca2-4470-bff9-7a8903656ac3)

3.	Validación y calificación de la prueba

![image](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/assets/35924986/b090c149-0b51-4c29-820f-ec9e09f54880)

#### Descripción 

Se realizan las pruebas E2E, ejecutándose de manera óptima y sin errores, con cada una de las siguientes iteraciones.

1.	Se inicia sesión como empleado.
2.	Se navega a la lista de exámenes.
3.	Se selecciona aleatoriamente un examen haciendo clic en el botón "Calificar".
4.	Se verifica que la página de calificación del examen se carga correctamente.
5.	Se genera un número aleatorio para la calificación del examen.
6.	Se ingresa la calificación en el formulario.
7.	Se hace clic en el botón "Guardar".
8.	Se verifica que la página de la lista de exámenes se carga después de guardar la calificación.














