# Pruebas funcionales

[Descarga archivo configuración](https://uniandes.sharepoint.com/:u:/r/sites/ProyectoFinal179/Documentos%20compartidos/General/Ciclo2/web.cy.js)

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

Se realizan las pruebas E2E, ejecutándose de manera optima y sin errores, con cada una de las siguientes iteraciones. 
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

1.	Se inicia sesión como candidato proporcionando credenciales previamente registradas.
2.	Se verifica la navegación después del inicio de sesión, asegurándose de que se muestre las pestañas esperadas en la barra de navegación y en el menú izquierdo muestra al candidato el Inicio, Perfil, Entrevistas y Pruebas. 


