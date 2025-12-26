# Architecture & Design

[English](#english) | [Español](#español)

---

<a name="english"></a>
## 🇬🇧 English

Neuro-Probe follows a modular, extensible architecture designed for reliability and ease of contribution.

### Core Modules

1. **Launcher (`neuro-probe.py`)**
   - Unified entry point
   - Detects environment
   - Routes to CLI or GUI

2. **Core Logic (`probe.py`)**
   - Orchestrates the analysis flow
   - Loads configuration
   - Manages threads

3. **GUI (`gui.py`)**
   - Tkinter-based interface
   - Threaded execution prevents UI freezing
   - Real-time log consumption

### Component Structure

#### Emulators (`emulators/`)
Abstracts emulator interaction.
- **Base Class:** Defines interface (`run`, `stop`, `get_serial`)
- **Implementations:** `QEMUEmulator`, `VirtualBoxEmulator`
- **Output:** Writes to temporary serial logs

#### Analyzers (`analyzers/`)
Processes raw data.
- **SerialAnalyzer:** Parses raw serial logs for markers
- **Comparator:** Compares parsed data to find divergences

#### Reporters (`reporters/`)
Generates user-facing output.
- **TerminalReporter:** ANSI-colored console output
- **JSONReporter:** Structured data export
- **HTMLReporter:** Simple web report

### Execution Flow

1. **Config Load:** Read `config.json`
2. **Image Check:** Validate kernel image
3. **Emulator Setup:** Prepare VMs/Commands
4. **Parallel Execution:** Run emulators in threads
5. **Serial Capture:** Read serial ports/files
6. **Analysis:** Parse logs -> Extract Markers
7. **Comparison:** Check for divergences
8. **Reporting:** Generate JSON/HTML/Terminal output

---

<a name="español"></a>
## 🇪🇸 Español

Neuro-Probe sigue una arquitectura modular y extensible diseñada para fiabilidad y facilidad de contribución.

### Módulos Principales

1. **Launcher (`neuro-probe.py`)**
   - Punto de entrada unificado
   - Detecta entorno
   - Enruta a CLI o GUI

2. **Lógica Core (`probe.py`)**
   - Orquesta el flujo de análisis
   - Carga configuración
   - Gestiona hilos

3. **GUI (`gui.py`)**
   - Interfaz basada en Tkinter
   - Ejecución en hilos evita congelamiento de UI
   - Consumo de logs en tiempo real

### Estructura de Componentes

#### Emulators (`emulators/`)
Abstrae la interacción con emuladores.
- **Clase Base:** Define interfaz (`run`, `stop`, `get_serial`)
- **Implementaciones:** `QEMUEmulator`, `VirtualBoxEmulator`
- **Salida:** Escribe a logs seriales temporales

#### Analyzers (`analyzers/`)
Procesa datos crudos.
- **SerialAnalyzer:** Parsea logs seriales buscando marcadores
- **Comparator:** Compara datos parseados para hallar divergencias

#### Reporters (`reporters/`)
Genera salida para el usuario.
- **TerminalReporter:** Salida de consola con colores ANSI
- **JSONReporter:** Exportación de datos estructurados
- **HTMLReporter:** Reporte web simple

### Flujo de Ejecución

1. **Carga Config:** Lee `config.json`
2. **Check Imagen:** Valida imagen del kernel
3. **Setup Emulador:** Prepara VMs/Comandos
4. **Ejecución Paralela:** Corre emuladores en hilos
5. **Captura Serial:** Lee puertos/archivos seriales
6. **Análisis:** Parsea logs -> Extrae Marcadores
7. **Comparación:** Busca divergencias
8. **Reporte:** Genera salida JSON/HTML/Terminal

---

**[← Back to Home](Home)**
