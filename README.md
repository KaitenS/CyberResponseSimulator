<!-- Linea Separadora Delgada -->
<h1>
</h1>

<!-- Logo Oficial de CyberResponse Simulator -->
<p align="center">
  <img src="./Assets/CyberResponseSimulatorLogo.png" width="500">
</p>

<!-- Linea Separadora Gruesa -->
---

## 📌 Descripción

**[CyberResponse Simulator]** es un simulador educativo desarrollado con el objetivo de enseñar los fundamentos de la respuesta ante incidentes de ciberseguridad mediante escenarios interactivos basados en situaciones reales.

El proyecto está dirigido principalmente a estudiantes, personas interesadas en la ciberseguridad y organizaciones que buscan capacitar a nuevos analistas, y busca resolver el problema de la falta de experiencia práctica en la toma de decisiones durante un incidente de seguridad, ofreciendo un entorno seguro donde los usuarios pueden identificar amenazas, analizar información y aplicar procedimientos de respuesta sin poner en riesgo una infraestructura real.

### 🎯 Objetivos principales

- Simular incidentes comunes de ciberseguridad en un entorno interactivo.
- Enseñar el proceso de identificación, análisis y respuesta ante amenazas.
- Desarrollar la capacidad de tomar decisiones bajo presión.
- Facilitar el aprendizaje mediante una experiencia práctica y entretenida.

---

## 🛠️ Tecnologías utilizadas

### Motor de desarrollo

- Godot Engine 4

### Lenguajes

- GDScript

### Modelado y diseño

- Blender

### Control de versiones

- Git
- GitHub

### Herramientas

- Visual Studio Code
- Libresprite

---

## 🚀 Instalación y ejecución

### Opción 1: jugar con la versión para Windows

No necesitas instalar Godot ni Blender para jugar con una versión exportada.

1. [Descarga CyberResponse Simulator v0.1.0 para Windows de 64 bits](https://github.com/KaitenS/CyberResponseSimulator/releases/download/v0.1.0/CyberResponseSimulator_v0.1.0_Windows_x64.zip) y extrae todo el archivo ZIP en una carpeta.
2. Abre **`CyberResponseSimulator.exe`**.
3. Si el paquete incluye **`CyberResponseSimulator.pck`**, mantenlo en la misma carpeta que el ejecutable. Conserva también los demás archivos incluidos.
4. En el menú principal, selecciona **Iniciar simulación** y sigue el tutorial.

**Versión de demostración:** consulta las notas y descargas en [Releases](https://github.com/KaitenS/CyberResponseSimulator/releases/tag/v0.1.0). **Code → Download ZIP** descarga el código fuente, no un ejecutable listo para jugar.

Si encuentras un archivo terminado en `.console.exe`, es un ejecutable auxiliar para diagnóstico; el juego se abre con el `.exe` principal.

### Opción 2: abrir el proyecto en Godot

#### Requisitos previos

- **Godot Engine 4.6.3, edición Standard**, utilizada en las pruebas del proyecto. No se requiere la edición .NET.
- **Blender instalado** antes de importar el proyecto, porque se incluyen modelos `.blend`.
- Teclado y ratón.
- **Git**, únicamente si eliges clonar el repositorio.

No se han establecido requisitos mínimos de hardware mediante pruebas en distintos equipos.

#### Descargar e importar

1. Clona el repositorio:

   ```bash
   git clone https://github.com/KaitenS/CyberResponseSimulator.git
   ```

   También puedes seleccionar **Code → Download ZIP** en GitHub y extraer el contenido.

2. Abre Godot y pulsa **Importar**.
3. Selecciona el archivo **`CyberResponseSimulator/project.godot`**, dentro de la carpeta descargada. Esa subcarpeta contiene el proyecto del juego.
4. Abre el proyecto y espera a que termine la importación de imágenes, sonidos y modelos.
5. Si Godot no detecta Blender, configura la ruta de su ejecutable en **Editor → Ajustes del editor → Filesystem → Import → Blender → Blender Path**. Consulta la [documentación de importación de Blender](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/available_formats.html#importing-blend-files-directly-within-godot).
6. Pulsa **F5** para ejecutar el proyecto completo y selecciona **Iniciar simulación** en el menú. **F6** ejecuta únicamente la escena abierta y puede omitir el inicio normal.

No es necesario configurar un servidor, una base de datos ni claves de API.

### Controles básicos

| Control | Acción |
|---|---|
| W, A, S, D | Mover al personaje |
| Ratón | Mirar alrededor |
| E | Interactuar con computadores, puertas y racks; mantener cuando se solicite |
| Clic izquierdo | Utilizar las opciones de CyberDesk |
| Q | Abrir o cerrar el Manual del Analista |
| Esc | Salir de CyberDesk; abrir la pausa al estar en la oficina |

---

## 👥 Equipo de desarrollo

| Integrante | Rol Scrum | Rol dentro del Proyecto |
|------------|------------|-------------------------|
| Benjamin Salinas | Product Owner | Líder del proyecto, Programador, Modelado 3D, Desarrollo del Gameplay y coordinación del equipo |
| Alexander Carrasco | Scrum Master | Programador, Modelado 3D, Diseño de escenarios, coordinación de Sprints y apoyo en la organización del proyecto |
| Alejandro Álvarez | Developer | Programador, Modelado 3D, Testing, documentación y desarrollo de funcionalidades |

# 📋 Metodología de trabajo

El desarrollo del proyecto sigue una metodología **Scrum**, organizando el trabajo mediante iteraciones cortas (Sprints) para entregar avances funcionales de manera continua.

Para la gestión del proyecto se utilizan las siguientes prácticas:

- Planificación de tareas por Sprint.
- División del trabajo según especialidad de cada integrante.
- Control de versiones mediante Git y GitHub.
- Reuniones periódicas para revisar avances y resolver problemas.
- Desarrollo incremental del MVP.

---

# 🏗️ Arquitectura de la solución

CyberResponse Simulator utiliza una arquitectura modular basada en escenas de Godot Engine.

```text
                   Usuario
                      │
                      ▼
               Interfaz (UI/HUD)
                      │
                      ▼
             Gestor del Juego (Game Manager)
          ┌───────────┼───────────┐
          ▼           ▼           ▼
     Sistema de   Sistema de   Sistema de
     Incidentes    Objetivos     Puntuación
          │           │           │
          └───────────┼───────────┘
                      ▼
             Escenario de Oficina
                      │
                      ▼
              Recursos del Proyecto
       (Modelos, Audio, Scripts, UI)
```

### Componentes principales

- **Interfaz (UI):** Presenta la información al jugador y recibe sus acciones.
- **Game Manager:** Controla el flujo general del simulador.
- **Sistema de Incidentes:** Gestiona los eventos de phishing, malware y DDoS.
- **Sistema de Objetivos:** Lleva el seguimiento de las tareas del jugador.
- **Sistema de Puntuación:** Evalúa el desempeño según las decisiones tomadas.
- **Escenario:** Representa la oficina virtual donde se desarrolla la simulación.
