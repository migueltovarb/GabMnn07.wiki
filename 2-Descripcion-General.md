# 2. Descripción General

## 2.1 Perspectiva del producto
El sistema se concibe como una **página web de tipo cliente-servidor**.  
Los usuarios acceden desde un navegador web, mientras que el servidor gestiona la base de datos y las operaciones internas.  
## Diagrama de Contexto 

```mermaid
graph LR
A[Visitante] -->|Solicita Ingreso| B(Sistema Gestión Edificio)
C[Funcionario de Seguridad] -->|Valida Ingreso| B
B -->|Registro de evento| D[(Base de Datos)]
B -->|Notificación de resultado| A
B -->|Informe de actividad| C
```



## 2.2 Funciones del producto

El sistema de gestión de ingreso a un edificio es una **página web** que permite administrar y controlar el acceso de visitantes a través de módulos específicos según el rol del usuario.  
Cada módulo representa las funciones principales descritas en el diagrama de clases y garantiza una gestión organizada de la información.

---

### Función 1: Gestión de usuarios
- Permite a los **administradores** y **recepcionistas** iniciar sesión, cerrar sesión y actualizar su información personal.  
- El **administrador** tiene acceso a la gestión completa del sistema, incluyendo la creación, edición o eliminación de usuarios.  
- Estas funciones corresponden a los métodos `iniciarSesion()`, `cerrarSesion()` y `actualizarDatos()` de la clase **Usuario**.

---

### Función 2: Registro y control de visitantes
- El **recepcionista** puede registrar los datos del visitante, incluyendo nombre, documento, motivo de visita, hora de entrada y salida.  
- Permite actualizar el estado del visitante al momento de retirarse.  
- Esta función está representada en las clases **Recepcionista** y **Visitante**, mediante los métodos `registrarIngreso()`, `registrarSalida()` y `actualizarEstado()`.

---

### Función 3: Gestión de registros de visita
- Cada visita queda almacenada en la base de datos como un **Registro de Visita**, con su fecha, hora de entrada, hora de salida y estado.  
- El sistema permite **crear**, **finalizar** y **consultar** registros históricos de visitas.  
- Estas funciones pertenecen a la clase **RegistroVisita**, con los métodos `crearRegistro()`, `finalizarVisita()` y `consultarRegistro()`.

---

###  Función 4: Generación de reportes y consultas
- Los **administradores** pueden generar reportes generales del sistema, incluyendo el número de visitas, los usuarios activos y los horarios más concurridos.  
- Los **recepcionistas** pueden consultar información de visitantes y su historial de visitas.  
- Estas funciones están asociadas a los métodos `generarReporte()` y `consultarVisitante()` en las clases **Administrador** y **Recepcionista**.

---

###  Función 5: Almacenamiento de información
- Toda la información registrada (usuarios, visitantes y registros de visitas) se guarda en una **base de datos SQL**.  
- El sistema puede guardar, consultar o eliminar datos mediante los métodos `guardar()`, `consultar()` y `eliminar()` de la clase **BaseDatos**.  
- Esta función garantiza la integridad de la información y el correcto funcionamiento del sistema.

## Diagrama de Clases UML

```mermaid
classDiagram

class Usuario {
    +idUsuario
    +nombre
    +correo
    +contrasena
    +rol
    +iniciarSesion()
    +cerrarSesion()
    +actualizarDatos()
}

class Administrador {
    +idAdmin
    +permisos
    +generarReporte()
    +gestionarUsuarios()
    +verRegistros()
}

class Recepcionista {
    +idRecepcionista
    +turno
    +registrarIngreso()
    +registrarSalida()
    +consultarVisitante()
}

class Visitante {
    +idVisitante
    +nombre
    +documento
    +motivoVisita
    +horaEntrada
    +horaSalida
    +registrarDatos()
    +actualizarEstado()
}

class RegistroVisita {
    +idRegistro
    +fecha
    +horaEntrada
    +horaSalida
    +estado
    +motivoVisita
    +crearRegistro()
    +finalizarVisita()
    +consultarRegistro()
}

Usuario <|-- Administrador
Usuario <|-- Recepcionista
Visitante "1" --> "0..*" RegistroVisita : genera
Recepcionista "1" --> "0..*" RegistroVisita : registra
```


## 2.3 Tipos de usuarios
- **Administrador:** gestiona usuarios, visitantes y reportes.  
- **Recepcionista:** registra ingresos y salidas.  
- **Visitante:** se registra al ingresar al edificio.

## 2.4 Entorno operativo
El sistema opera bajo las siguientes condiciones mínimas:
- Sistema operativo: Windows 10 o superior.  
- Memoria RAM: 4 GB.  
- Procesador: Intel Core i5 (2ª generación o superior).  
- Espacio en disco: 1 GB disponible.  
- Navegador: Google Chrome o Mozilla Firefox.

## 2.5 Restricciones
El desarrollo se realiza utilizando **Python** con el framework **Django** y base de datos **SQL**.  
Se requiere conexión a Internet para su funcionamiento.

## 2.6 Guía de uso del sistema
El usuario deberá iniciar sesión mediante un navegador web.  
En el menú principal podrá registrar visitantes, consultar registros anteriores y generar reportes.  
El **manual de usuario** se entregará junto con el sistema como documento adicional.

## 2.7 Supuestos y Dependencias del Sistema

- Se asume que el usuario cuenta con un computador con acceso a Internet.
- El sistema se ejecuta en navegadores modernos compatibles con HTML5.
- Los recepcionistas y administradores reciben capacitación básica para su uso.
- El usuario posee credenciales válidas para ingresar al sistema.
- Se asume que el edificio cuenta con una persona en recepción que registra los ingresos.
- La disponibilidad del sistema depende del servidor web donde esté alojado.
- Para el desarrollo se requiere:
  - Python 3.10 o superior
  - Django como framework backend
  - Base de datos SQL
- El sistema depende del correcto funcionamiento del servidor web, red local o servicio hosting.




