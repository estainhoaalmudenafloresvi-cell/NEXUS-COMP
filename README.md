# ✦ NEXUS — Expedición Eos

<p align="center">
  <img src="Docs/evidencias/NEXUS_%20Interfaz%20de%20juego%20en%20espa%C3%B1ol.png" alt="Interfaz gráfica de NEXUS" width="900">
</p>

<p align="center">
  <strong>CUATRO MUNDOS · CUATRO EXPEDICIONES · UNA MISIÓN</strong><br>
  Videojuego de acción y exploración 2D desarrollado en C#, Windows Forms y .NET 8.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-.NET%208-682D91?style=for-the-badge&logo=dotnet&logoColor=white" alt="C sharp y .NET 8">
  <img src="https://img.shields.io/badge/Windows-Forms-9B6BCB?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Forms">
  <img src="https://img.shields.io/badge/Database-SQL%20Server-CC6AAB?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server">
  <img src="https://img.shields.io/badge/Status-RC1%20%7C%20QA-CC6AAB?style=for-the-badge" alt="En desarrollo">
</p>

NEXUS es una aventura espacial en la que una exploradora debe recorrer cuatro planetas, cumplir objetivos, reunir recursos y mejorar su equipo. Este repositorio contiene la versión gráfica actual del videojuego y sus recursos, documentación y script de persistencia.

---

## 🌌 Explora los cuatro sectores

Las texturas que aparecen a continuación son los recursos gráficos incluidos en el juego. El orden corresponde a las cuatro misiones definidas en `GameEngine`.

<table>
  <tr>
    <td align="center" width="25%">
      <img src="NEXUS/Assets/Planets/planet-1.png" alt="Textura del planeta EOS" width="190"><br>
      <strong>01 · EOS</strong><br>
      <sub>Jardín de Cristal</sub><br>
      <sub>Reúne 3 Fragmentos Prismáticos.</sub>
    </td>
    <td align="center" width="25%">
      <img src="NEXUS/Assets/Planets/planet-2.png" alt="Textura del planeta Nébula" width="190"><br>
      <strong>02 · NÉBULA</strong><br>
      <sub>Archivo Sumergido</sub><br>
      <sub>Recupera 4 Núcleos de Datos.</sub>
    </td>
    <td align="center" width="25%">
      <img src="NEXUS/Assets/Planets/planet-3.png" alt="Textura del planeta Sylvara" width="190"><br>
      <strong>03 · SYLVARA</strong><br>
      <sub>Santuario de las Lunas</sub><br>
      <sub>Sincroniza 3 Altares Lunares y supera al Acechador.</sub>
    </td>
    <td align="center" width="25%">
      <img src="NEXUS/Assets/Planets/planet-4.png" alt="Textura del planeta Astralis" width="190"><br>
      <strong>04 · ASTRALIS</strong><br>
      <sub>Corazón del Vacío</sub><br>
      <sub>Desactiva 2 pilares y vence al Coloso.</sub>
    </td>
  </tr>
</table>

## ✨ ¿Qué puedes hacer en NEXUS?

- Explorar escenarios 2D con cámara, obstáculos, radar y objetivos.
- Completar cuatro expediciones con desafíos diferentes.
- Moverte, apuntar, usar habilidades e interactuar con el entorno.
- Recoger recursos y consultar los indicadores de la exploradora.
- Mejorar el cañón, el blindaje, los propulsores y el dron en la Armería.
- Guardar el progreso localmente en JSON o utilizar la persistencia SQL Server.

## 🎮 Controles

| Tecla / entrada | Acción |
|---|---|
| **W, A, S, D** o flechas | Movimiento |
| **Ratón** | Apuntar |
| **Clic izquierdo** o **Espacio** | Disparo dentro del juego |
| **Shift** o **clic derecho** | Impulso |
| **Q** | Onda prismática |
| **E** | Interactuar / activar portal |
| **H** | Usar botiquín |
| **U** o **B** | Abrir Armería |
| **M** | Activar o silenciar sonido |
| **F5** | Guardar partida local |
| **Esc** | Pausa |

## 🧩 Cómo está construido

| Componente | Responsabilidad |
|---|---|
| `MainForm.cs` | Ventanas, controles, eventos, HUD y navegación |
| `GameEngine.cs` | Reglas, movimiento, misiones, encuentros y progresión |
| `GameState` | Estado que se conserva entre guardados |
| `SqlSaveRepository.cs` | Conexión y operaciones de persistencia SQL |
| `SoundFX.cs` | Reproducción y control de audio |
| `Assets/Planets` | Texturas de los cuatro planetas |
| `Assets/Audio` | Pistas de audio de las expediciones |
| `Assets/UI` | Recursos gráficos de interfaz |

### Arquitectura en una mirada

```mermaid
flowchart TD
    A[Jugadora] --> B[MainForm · Windows Forms]
    B --> C[GameEngine]
    C --> D[GameState]
    B --> E[SqlSaveRepository]
    C --> F[Guardado local JSON]
    E --> G[(SQL Server)]
    B --> H[SoundFX]
    C --> I[Assets · planetas y efectos]
```

## 🚀 Ejecutar el proyecto

### Requisitos

- Windows 10 u 11.
- .NET 8 SDK.
- Visual Studio 2022 con la carga de trabajo **Desarrollo de escritorio de .NET**.
- SQL Server o SQL Server Express y SSMS, únicamente si se desea probar la persistencia SQL.

### Pasos

1. Clona o descarga el repositorio.
2. Abre `NEXUS.sln` en Visual Studio.
3. Selecciona `NEXUS` como proyecto de inicio.
4. Ejecuta con **F5**.

También se incluye `COMPILAR_Y_EJECUTAR.bat` para compilar desde Windows con el SDK instalado.

## 💾 Guardado y base de datos

NEXUS tiene dos mecanismos de persistencia independientes:

**Guardado local JSON**
- Se almacena en la carpeta de datos locales del usuario, dentro de `NEXUS/expedicion.json`.
- Se puede guardar con F5 o desde la pausa.
- El juego también realiza autoguardado periódico.

**SQL Server**
1. Abre `NEXUS/SQL/CrearBaseNEXUS.sql` en SQL Server Management Studio.
2. Ejecuta el script.
3. Si tu instancia es distinta de la configuración predeterminada, configura la variable de entorno `NEXUS_SQL_CONNECTION`.
4. Inicia el juego y utiliza las opciones de Archivo / Base de Datos SQL.

El script crea cinco tablas: `Perfiles`, `Misiones`, `Partidas`, `ProgresoMisiones` y `MejorasPartida`. El inventario se serializa en el campo `InventarioJson` de `Partidas`; no existe una tabla independiente de inventario en el esquema actual.

> **Nota:** el guardado local JSON no demuestra por sí solo que la conexión SQL funcione. Para verificar SQL se debe ejecutar el script y probar las opciones SQL contra una instancia configurada.

## 📚 Documentación del proyecto

| Documento | Contenido |
|---|---|
| [Diseño del juego](Docs/diseno-del-juego.md) | Visión, ciclo de juego, reglas y expediciones |
| [Arquitectura actual](Docs/arquitectura-actual.md) | Clases y funcionamiento del código actual |
| [Arquitectura propuesta](Docs/arquitectura-propuesta.md) | Organización de interfaz, lógica y datos |
| [Modelo de datos](Docs/modelo-de-datos-propuesto.md) | Tablas y persistencia SQL |
| [Análisis técnico](Docs/analisis-tecnico.md) | Alternativas y decisiones tecnológicas |
| [Identidad visual](Docs/identidad-visual.md) | Paleta, recursos y estilo de NEXUS |
| [Bocetos de pantallas](Docs/evidencias/bocetos-pantallas.md) | Esquemas de interfaz |
| [Diagramas](Docs/evidencias/diagramas.md) | Arquitectura y procesos |
| [Guía de evidencias](Docs/evidencias/README.md) | Capturas reales que faltan adjuntar |

## 🛠️ Validación automática

El repositorio incluye GitHub Actions en `.github/workflows/validar-nexus.yml` para restaurar y compilar la solución en un entorno Windows con .NET 8. La compilación automática no sustituye las pruebas manuales del juego ni la comprobación de SQL Server.

## 📁 Estructura principal

```text
NEXUS-COMP/
├── .github/workflows/
├── NEXUS/
│   ├── Assets/
│   │   ├── Audio/
│   │   ├── Planets/
│   │   └── UI/
│   ├── SQL/
│   ├── GameEngine.cs
│   ├── MainForm.cs
│   ├── SqlSaveRepository.cs
│   └── SoundFX.cs
├── Docs/
│   ├── evidencias/
│   └── ...
├── NEXUS.sln
└── README.md
```

## 🧪 Preparación para pruebas externas (RC1)

Esta versión candidata se prepara para pruebas de calidad realizadas por otra persona. Antes de evaluar la persistencia SQL, cada equipo debe disponer de una instancia de SQL Server configurada.

### Ejecución rápida con el código fuente
1. Instala Visual Studio 2022 y .NET 8 SDK.
2. Clona este repositorio y abre `NEXUS.sln`.
3. Restaura los paquetes si Visual Studio lo solicita.
4. Ejecuta el proyecto `NEXUS` con F5.

### Compilar desde la terminal
Desde la carpeta raíz del repositorio, ejecuta:
```powershell
dotnet restore NEXUS.sln
dotnet build NEXUS.sln -c Release
```
También puedes ejecutar `COMPILAR_Y_EJECUTAR.bat` desde Windows.

### Pruebas sugeridas para QA
- Iniciar una expedición y recorrer los controles indicados en la tabla.
- Guardar con F5, cerrar el juego y comprobar la opción de continuar.
- Probar el guardado local JSON sin configurar SQL Server.
- Para probar SQL, ejecutar el script de base de datos, configurar `NEXUS_SQL_CONNECTION` y utilizar el apartado Archivo / Base de Datos SQL.
- Comprobar las cuatro expediciones y las opciones de la Armería.

### Datos de prueba
Se puede iniciar una partida con un nombre de exploradora de prueba, por ejemplo `NovaQA`. No se publican credenciales ni contraseñas. Para SQL, cada evaluador debe configurar su propia instancia y cadena de conexión.

### Limitaciones conocidas
- La persistencia SQL depende de la instalación y configuración de SQL Server en el equipo evaluador.
- El audio utiliza un reproductor que no mezcla simultáneamente música ambiente y efectos.
- La integración de algunas operaciones de administración de partidas y actualización SQL debe verificarse durante esta etapa de QA.
- La compilación automática no sustituye las pruebas manuales del juego ni la verificación de guardado y recuperación.

## 📌 Estado del proyecto

NEXUS cuenta con la versión gráfica, cuatro expediciones, controles de juego y mecanismos de guardado local y persistencia SQL. Esta publicación es una versión candidata para pruebas externas; los puntos pendientes se registran en GitHub Issues y no deben considerarse aprobados hasta completar su verificación.
