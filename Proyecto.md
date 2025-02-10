# Clases y diagrama de flujo

Clase Doctor

Doctor: Representa a un doctor en el sistema.
•	Atributos: id, nombre, especialidad.

•	Métodos: Getters para obtener los valores de los atributos.

Clase Paciente

Paciente: Representa a un paciente en el sistema.
•	Atributos: id, nombre, teléfono.

•	Métodos: Getters para obtener los valores de los atributos.

Clace cita

Cita: Representa una cita en el sistema.
•	Atributos: id, idDoctor, idPaciente, fechaHora.

•	Métodos: Getters para obtener los valores de los atributos.

Clase Administradore

Administrador:
•	Atributos: username, password.

•	Métodos: Getters para obtener los valores de los atributos.

Metodo main

El programa se ejecuta a través del método main en la clase SistemaAdministracionCitas, que llama al método mostrarMenu para iniciar el menú interactivo. El menú presenta cuatro opciones principales:
1.	Dar de alta doctor: Solicita al usuario ingresar el ID, nombre y especialidad del doctor, y lo agrega al sistema.
2.	Dar de alta paciente: Solicita al usuario ingresar el ID, nombre y teléfono del paciente, y lo agrega al sistema.
3.	Crear cita: Solicita al usuario ingresar el ID de la cita, el ID del doctor, el ID del paciente y la fecha y hora de la cita, y la agrega al sistema.
4.	Salir: Termina la ejecución del programa.

Diagrama de flujo

![]([![Diagramas-de-flujo.jpg](https://i.postimg.cc/6Q9b07BX/Diagramas-de-flujo.jpg)](https://postimg.cc/4YS14xKL))


