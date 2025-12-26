# GUI Guide

[English](#english) | [Español](#español)

---

<a name="english"></a>
## 🇬🇧 English

The Graphical User Interface (GUI) provides a visual way to analyze your kernel.

### Interface Overview

1. **Toolbar:** Contains global actions (RUN, Export, Clear)
2. **Configuration Panel (Left):** Setup your analysis
3. **Status Panel (Bottom Left):** Progress and state
4. **Results Area (Right):** Tabs with analysis data

### Step-by-Step Usage

1. **Launch:** Run `python gui.py`
2. **Select Image:** Click "Browse" button and pick your `.img` or `.iso` file.
3. **Select Emulators:** Check the boxes for emulators you want to run.
   - Note: You must have the emulators installed!
4. **Set Timeout:** Use the spinner to set max run time (e.g., 5 seconds).
5. **Run:** Click the green "RUN" button.
6. **Wait:** Watch the status bar and console logs.
7. **Analyze:** Switch between tabs to see results.

### Tabs Explained

- **Console:** Shows the real-time system logs from Neuro-Probe itself. Good for debugging the tool.
- **Comparison:** Shows the raw serial output from each emulator side-by-side.
- **Divergences:** The most important tab. It highlights exactly where emulators behaved differently. Red text = Divergence.

### Exporting Results

- **Export JSON:** Saves a machine-readable data file.
- **Export HTML:** Saves a visual report you can open in Chrome/Firefox.

---

<a name="español"></a>
## 🇪🇸 Español

La Interfaz Gráfica de Usuario (GUI) proporciona una forma visual de analizar tu kernel.

### Resumen de la Interfaz

1. **Barra de herramientas:** Contiene acciones globales (RUN, Export, Clear)
2. **Panel de Configuración (Izquierda):** Configura tu análisis
3. **Panel de Estado (Abajo Izquierda):** Progreso y estado
4. **Área de Resultados (Derecha):** Pestañas con datos de análisis

### Uso Paso a Paso

1. **Lanzar:** Ejecuta `python gui.py`
2. **Seleccionar Imagen:** Click en "Browse" y elige tu archivo `.img` o `.iso`.
3. **Seleccionar Emuladores:** Marca las casillas de los emuladores que quieras correr.
   - Nota: ¡Debes tener los emuladores instalados!
4. **Configurar Timeout:** Usa el spinner para fijar tiempo máx (ej. 5 segundos).
5. **Ejecutar:** Click en el botón verde "RUN".
6. **Esperar:** Observa la barra de estado y logs de consola.
7. **Analizar:** Cambia entre pestañas para ver resultados.

### Explicación de Pestañas

- **Console:** Muestra logs del sistema en tiempo real de Neuro-Probe. Bueno para debuggear la herramienta.
- **Comparison:** Muestra la salida serial cruda de cada emulador lado a lado.
- **Divergences:** La pestaña más importante. Resalta exactamente dónde los emuladores se comportaron diferente. Texto rojo = Divergencia.

### Exportando Resultados

- **Export JSON:** Guarda un archivo de datos legible por máquina.
- **Export HTML:** Guarda un reporte visual que puedes abrir en Chrome/Firefox.

---

**[← Back to Home](Home)**
