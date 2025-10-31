# 2. Descripción General

## 2.1 Perspectiva del producto
El sistema se concibe como una **página web de tipo cliente-servidor**.  
Los usuarios acceden desde un navegador web, mientras que el servidor gestiona la base de datos y las operaciones internas.  
**Diagrama de contexto:** 

<p align="center" style="background-color:#0d1117; padding:15px; border-radius:10px;">
  <img width="812" height="582" alt="Diagrama de Contexto - Sistema de Gestión de Ingreso a un Edificio" src="https://github.com/user-attachments/assets/3d922079-c9b4-4a4f-8703-f3b9b1ebbd0a" />
</p>


## 2.2 Funciones del producto
El sistema ofrece las siguientes funciones principales:
- Registro de visitantes y usuarios del sistema.  
- Consulta de entradas y salidas en tiempo real.  
- Generación de reportes de ingreso.  
- Administración de roles y permisos.  
- Exportación de reportes en formatos PDF y Excel.  
- Notificaciones automáticas sobre visitas fuera de horario.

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

## 2.7 Supuestos o dependencias
Se asume que los usuarios cuentan con un computador o dispositivo con acceso a Internet, navegador actualizado y conocimientos básicos de manejo de páginas web.  
El sistema depende del correcto funcionamiento del servidor y de la conexión a Internet.




**Diagrama de clase:** 

<img width="661" height="516" alt="diagrama de clase drawio" src="https://github.com/user-attachments/assets/cfec6818-f1ce-4686-8ddb-de3b50465926" />

