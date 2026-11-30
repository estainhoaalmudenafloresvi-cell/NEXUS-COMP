# SOFTWARE ENGINEERING BOOTCAMP 2026 — NEXUS

## MISIÓN 01 — Engineering Review

### Lógica de programación

Esta parte corresponde al método `Update()` de `GameEngine.cs`. Es el encargado de actualizar lo que va pasando en el juego. Primero revisa si la partida está pausada, terminada o si el personaje perdió. También controla los tiempos, la energía y las acciones que puede realizar el jugador. Esto permite controlar lo que sucede durante la partida.

### Arreglos y colecciones

En `GameEngine.cs` se usan arreglos y listas para guardar y organizar diferentes datos del juego. Por ejemplo, el arreglo `bool[]` sirve para saber cuáles misiones ya están completadas. También se utilizan listas `List<T>` para guardar elementos como enemigos, disparos, objetos, obstáculos y partículas. Esto ayuda a agregar, quitar y controlar esos elementos mientras se juega.

### Programación orientada a objetos

NEXUS está organizado en diferentes clases. Por ejemplo, `GameEngine` controla lo que sucede durante el juego, mientras que `GameState` guarda la información de la partida, como el nombre del jugador, la vida, la energía, el nivel, la misión, los créditos y el inventario. Así se separan los datos de las funciones del juego.

### Windows Forms y eventos

En `MainForm.cs` se encuentra la ventana principal del juego, desarrollada con Windows Forms. La clase `MainForm` hereda de `Form`, que permite crear ventanas. También se agregan botones y otros controles para que el jugador pueda interactuar. Los eventos, como `Click`, indican qué acción se realiza cuando se presiona un botón.

### Integración con SQL Server

En `SqlSaveRepository.cs` está la parte que conecta el juego con SQL Server. Se utiliza `SqlConnection` para conectarse a la base de datos y `SqlCommand` para ejecutar instrucciones SQL. El repositorio permite guardar la partida y recuperar después la información almacenada.

### Evidencias de la misión 01

Las evidencias de código corresponden a los archivos `GameEngine.cs`, `GameState.cs`, `MainForm.cs` y `SqlSaveRepository.cs`. Se incluyen como respaldo en el documento de trabajo entregado para la revisión.

---

## MISIÓN 02 — Database Assessment

### Relaciones encontradas en NEXUS

La base de datos de NEXUS utiliza relaciones entre sus tablas para mantener organizada la información:

- **Perfiles y Partidas:** cada partida está relacionada con un perfil.
- **Misiones y Partidas:** cada partida tiene asociada una misión actual.
- **Partidas y MejorasPartida:** las mejoras pertenecen a una partida.
- **Misiones y ProgresoMisiones:** se registra si una misión fue completada.
- **Partidas y ProgresoMisiones:** el progreso de las misiones corresponde a una partida específica.

Estas relaciones permiten guardar y consultar el avance del jugador.

### Matriz de evaluación CRUD

| Tabla | Create | Read | Update | Delete |
|---|---|---|---|---|
| Perfiles | Sí | Sí | Pendiente | Sí |
| Misiones | No aplica | Sí | No necesario | No necesario |
| Partidas | Sí | Sí | Pendiente | Sí |
| ProgresoMisiones | Sí | Sí | Pendiente | Sí, en cascada |
| MejorasPartida | Sí | Sí | Pendiente | Sí, en cascada |

### Consultas y comprobación de registros

Se ejecutaron consultas `SELECT` sobre las cinco tablas de NEXUS: `Perfiles`, `Misiones`, `Partidas`, `ProgresoMisiones` y `MejorasPartida`. Todas devolvieron registros, lo que confirma que contienen información almacenada en la base de datos.

### Prueba de guardado y recuperación de partidas

Se realizó una prueba dentro del videojuego NEXUS. Primero se inició una partida nueva y se guardó el progreso. Después se verificó en SQL Server que el registro apareciera en la tabla `Partidas`. Finalmente, se cerró y volvió a abrir el juego, seleccionando la opción «Continuar partida guardada». La partida se recuperó correctamente y conservó su progreso.

### Resultados de las pruebas

- **CREATE:** Se comprobó que NEXUS guarda correctamente las partidas en SQL Server.
- **READ:** Se comprobó que el juego recupera correctamente una partida guardada.
- **UPDATE:** Queda pendiente porque no se encontraron métodos para modificar los registros existentes.
- **DELETE:** Existe el método `EliminarPartida()` en el repositorio SQL, pero no está integrado en el menú del videojuego, por lo que no se pudo probar desde la interfaz.

### Conclusión

La base de datos de NEXUS permite almacenar y recuperar correctamente el progreso de las partidas. Sin embargo, todavía se deben mejorar las operaciones de actualización de registros e integrar las funciones de eliminación en la interfaz del videojuego. También es importante realizar pruebas adicionales para garantizar la integridad de los datos.

### Evidencias de la misión 02

Las evidencias de esta misión corresponden a las relaciones entre las tablas, las consultas ejecutadas en SQL Server y las pruebas de guardado y recuperación realizadas en NEXUS.

---

## MISIÓN 03 — Infrastructure Request

### 1. ¿Qué componentes del producto necesitan instalarse en un servidor?

NEXUS es un videojuego que desarrollé en C# utilizando Windows Forms y .NET 8.

Actualmente, el juego funciona desde mi computadora y se conecta a una base de datos SQL Server llamada NEXUS, donde se guardan los perfiles, las partidas, el progreso de las misiones y las mejoras.

Para llevar el proyecto a un servidor, lo principal sería instalar SQL Server y la base de datos NEXUS. El videojuego seguiría ejecutándose desde las computadoras de los usuarios.

### 2. ¿Qué sistema operativo y software se necesitan?

Para el servidor propongo utilizar:

- Windows Server 2022.
- Microsoft SQL Server.
- SQL Server Management Studio para administrar la base de datos.
- .NET 8 para ejecutar la aplicación en los equipos con Windows.
- Proxmox para crear y administrar la máquina virtual.

### 3. ¿Cuántos recursos se requieren?

Para comenzar, considero que se podrían utilizar estos recursos:

- **2 vCPU.**
- **4 GB de RAM.**
- **60 GB de almacenamiento.**

Esta cantidad sería una propuesta inicial para un proyecto académico pequeño y para realizar pruebas con la base de datos.

### 4. ¿Qué motor de base de datos y versión se utilizan?

NEXUS utiliza Microsoft SQL Server como motor de base de datos. La base de datos se llama NEXUS y cuenta con cinco tablas principales: `Perfiles`, `Misiones`, `Partidas`, `ProgresoMisiones` y `MejorasPartida`.

Estas tablas permiten guardar la información de los jugadores y el avance que tienen dentro del videojuego.

La versión exacta de SQL Server queda pendiente de confirmar en la instalación que estoy utilizando.

### 5. ¿Cómo se conectarán los usuarios o las aplicaciones al servidor?

Los usuarios abrirán el videojuego desde sus computadoras con Windows. Desde la aplicación, NEXUS se conectará a SQL Server mediante la conexión configurada en el archivo `SqlSaveRepository.cs`.

La comunicación con el servidor se realizaría mediante una red local o privada, para poder guardar y recuperar las partidas.

### 6. ¿Qué justifica los recursos solicitados?

Propongo estos recursos porque NEXUS es un proyecto académico que no necesita una infraestructura demasiado grande.

La base de datos almacena información de los perfiles, partidas, misiones y mejoras. Por eso, considero que 2 vCPU, 4 GB de RAM y 60 GB de almacenamiento serían un buen punto de partida para alojar SQL Server y realizar pruebas.

Si en el futuro aumenta la cantidad de usuarios o de información almacenada, los recursos podrían ampliarse.

### Conclusión

La propuesta busca que NEXUS pueda utilizar una base de datos alojada en un servidor virtualizado mediante Proxmox, en lugar de depender solamente de la instalación local.

Actualmente, el videojuego ya permite guardar y recuperar partidas mediante SQL Server. Lo que faltaría sería configurar el servidor virtual, establecer la conexión de red y comprobar que todo funcione correctamente en esa infraestructura.

La asignación de estos recursos queda sujeta a la revisión y autorización del docente.


---

## Anexo — Evidencias visuales

Las siguientes capturas fueron extraídas del documento **SOFTWARE ENGINEERING BOOTCAMP 2026.docx** y se incorporan al repositorio como respaldo visual de las misiones. Se conserva el orden en que aparecen en el documento original.

- [Evidencia 01](nexus_evidencias/evidencia-01.png)
- [Evidencia 02](nexus_evidencias/evidencia-02.png)
- [Evidencia 03](nexus_evidencias/evidencia-03.png)
- [Evidencia 04](nexus_evidencias/evidencia-04.png)
- [Evidencia 05](nexus_evidencias/evidencia-05.png)
- [Evidencia 06](nexus_evidencias/evidencia-06.png)
- [Evidencia 07](nexus_evidencias/evidencia-07.png)
- [Evidencia 08](nexus_evidencias/evidencia-08.png)
- [Evidencia 09](nexus_evidencias/evidencia-09.png)
- [Evidencia 10](nexus_evidencias/evidencia-10.png)
- [Evidencia 11](nexus_evidencias/evidencia-11.png)
- [Evidencia 12](nexus_evidencias/evidencia-12.png)
