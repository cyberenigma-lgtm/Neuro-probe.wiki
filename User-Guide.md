# User Guide

[English](#english) | [Español](#español)

---

<a name="english"></a>
## 🇬🇧 English

This guide covers all aspects of using Neuro-Probe effectively.

- [Configuration](#configuration)
- [CLI Usage](#cli-usage)
- [GUI Usage](#gui-usage)
- [Exports & Reports](#exports--reports)

### Configuration

Neuro-Probe uses `config.json` for persistent settings.

```json
{
    "emulators": {
        "qemu": {
            "path": "path/to/qemu",
            "cmd": "-m 32 -nographic -serial file:qemu_serial.log"
        },
        "virtualbox": {
             "path": "path/to/VBoxManage"
        }
    },
    "default_timeout": 5,
    "markers": "[]{}!?CT2L"
}
```

- **path:** Absolute path to emulator executable
- **markers:** Characters Neuro-Probe looks for in serial output

### CLI Usage

The Command Line Interface is ideal for automation and CI/CD.

**Basic Syntax:**
```bash
python probe.py --image <path> [options]
```

**Options:**
- `--emulators`: Comma-separated list (e.g. `qemu,virtualbox`)
- `--timeout`: Max execution time in seconds
- `--output`: Path to save JSON report

**Examples:**
```bash
# Run analysis with 10s timeout
python probe.py --image kernel.img --timeout 10

# Run only QEMU and save report
python probe.py --image kernel.img --emulators qemu --output report.json
```

### GUI Usage

The Graphical User Interface provides visual feedback and real-time logs.

**Controls:**
- **Browse:** Select kernel image file
- **Checkboxes:** Enable/disable emulators
- **Timeout:** Slider/input for seconds
- **RUN:** Start analysis
- **Export Buttons:** Save results to disk
- **Clear:** Reset logs and results

**Tabs:**
1. **Console:** Real-time system logs
2. **Comparison:** Side-by-side emulator output
3. **Divergences:** Highlighted differences

### Exports & Reports

**JSON Report:**
Machine-readable format containing:
- Raw serial output
- Detected markers
- Divergence analysis
- Execution metadata

**HTML Report:**
Visual report viewable in any browser:
- Color-coded results
- Side-by-side comparison
- Summary statistics

---

<a name="español"></a>
## 🇪🇸 Español

Esta guía cubre todos los aspectos del uso efectivo de Neuro-Probe.

- [Configuración](#configuración)
- [Uso CLI](#uso-cli)
- [Uso GUI](#uso-gui)
- [Exportaciones y Reportes](#exportaciones-y-reportes)

### Configuración

Neuro-Probe usa `config.json` para configuraciones persistentes.

```json
{
    "emulators": {
        "qemu": {
            "path": "ruta/a/qemu",
            "cmd": "-m 32 -nographic -serial file:qemu_serial.log"
        },
        "virtualbox": {
             "path": "ruta/a/VBoxManage"
        }
    },
    "default_timeout": 5,
    "markers": "[]{}!?CT2L"
}
```

- **path:** Ruta absoluta al ejecutable del emulador
- **markers:** Caracteres que Neuro-Probe busca en la salida serial

### Uso CLI

La Interfaz de Línea de Comandos es ideal para automatización y CI/CD.

**Sintaxis Básica:**
```bash
python probe.py --image <ruta> [opciones]
```

**Opciones:**
- `--emulators`: Lista separada por comas (ej. `qemu,virtualbox`)
- `--timeout`: Tiempo máx de ejecución en segundos
- `--output`: Ruta para guardar reporte JSON

**Ejemplos:**
```bash
# Análisis con timeout de 10s
python probe.py --image kernel.img --timeout 10

# Solo QEMU y guardar reporte
python probe.py --image kernel.img --emulators qemu --output report.json
```

### Uso GUI

La Interfaz Gráfica proporciona feedback visual y logs en tiempo real.

**Controles:**
- **Browse:** Seleccionar imagen del kernel
- **Checkboxes:** Activar/desactivar emuladores
- **Timeout:** Deslizador/entrada para segundos
- **RUN:** Iniciar análisis
- **Export Buttons:** Guardar resultados en disco
- **Clear:** Reiniciar logs y resultados

**Pestañas:**
1. **Console:** Logs del sistema en tiempo real
2. **Comparison:** Salida de emuladores lado a lado
3. **Divergences:** Diferencias resaltadas

### Exportaciones y Reportes

**Reporte JSON:**
Formato legible por máquina que contiene:
- Salida serial cruda
- Marcadores detectados
- Análisis de divergencias
- Metadatos de ejecución

**Reporte HTML:**
Reporte visual visible en cualquier navegador:
- Resultados codificados por colores
- Comparación lado a lado
- Estadísticas de resumen

---

**[← Back to Home](Home)**
