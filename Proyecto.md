# Clases y diagrama de flujo

CLASE DOCTOR

Doctor: Representa a un doctor en el sistema.
•	Atributos: id, nombre, especialidad.

•	Métodos: Getters para obtener los valores de los atributos.

CLASE PACIENTE

Paciente: Representa a un paciente en el sistema.
•	Atributos: id, nombre, teléfono.

•	Métodos: Getters para obtener los valores de los atributos.

CLASE CITA

Cita: Representa una cita en el sistema.
•	Atributos: id, idDoctor, idPaciente, fechaHora, Nombre paciente, Nombre doctor, Especialidad

•	Métodos: Getters para obtener los valores de los atributos.

CLASE ADMINISTRADOR

Administrador:
•	Atributos: username, password.

•	Métodos: Getters para obtener los valores de los atributos.

METODO MAIN

El programa se ejecuta a través del método main en la clase SistemaAdministracionCitas, que llama al método mostrarMenu para iniciar el menú interactivo. El menú presenta cuatro opciones principales:
1.	Dar de alta doctor: Solicita al usuario ingresar el ID, nombre y especialidad del doctor, y lo agrega al sistema.
2.	Dar de alta paciente: Solicita al usuario ingresar el ID, nombre y teléfono del paciente, y lo agrega al sistema.
3.	Crear cita: Solicita al usuario ingresar el ID de la cita, el ID del doctor, el ID del paciente y la fecha y hora de la cita, y la agrega al sistema.
4.	Salir: Termina la ejecución del programa.

DIAGRAMA DE FLUJO

![Diagramas de flujo](https://github.com/user-attachments/assets/160c6410-0830-466d-a64f-46a9f036626e)


