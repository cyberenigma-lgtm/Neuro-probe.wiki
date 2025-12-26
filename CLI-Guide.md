# CLI Guide

[English](#english) | [Español](#español)

---

<a name="english"></a>
## 🇬🇧 English

The Command Line Interface (CLI) is perfect for automation, scripts, and CI/CD pipelines.

### Basic Syntax

```bash
python probe.py [options]
```

### Full Command Reference

| Option | Description | Required | Default |
|--------|-------------|----------|---------|
| `--image` | Path to the kernel disk image | Yes | - |
| `--emulators` | Comma-separated list of emulators to use | No | "qemu,virtualbox" |
| `--timeout` | Maximum execution time in seconds | No | 5 |
| `--output` | Path to save JSON report file | No | None (print to stdout) |
| `--help` | Show help message | No | - |

### Examples

**1. Basic Run (QEMU & VirtualBox)**
```bash
python probe.py --image kernel.img
```

**2. Specific Emulators**
```bash
python probe.py --image kernel.img --emulators qemu
```

**3. Long Timeout for Slow Boot**
```bash
python probe.py --image kernel.img --timeout 30
```

**4. CI/CD Integration (Save JSON)**
```bash
python probe.py --image kernel.img --output results.json
```

### Exit Codes

- `0`: Success (Analysis completed)
- `1`: Error (Invalid arguments, image not found, analysis failed)

---

<a name="español"></a>
## 🇪🇸 Español

La Interfaz de Línea de Comandos (CLI) es perfecta para automatización, scripts y pipelines CI/CD.

### Sintaxis Básica

```bash
python probe.py [opciones]
```

### Referencia de Comandos

| Opción | Descripción | Requerido | Por defecto |
|--------|-------------|-----------|-------------|
| `--image` | Ruta a la imagen de disco del kernel | Sí | - |
| `--emulators` | Lista separada por comas de emuladores | No | "qemu,virtualbox" |
| `--timeout` | Tiempo máximo de ejecución en segundos | No | 5 |
| `--output` | Ruta para guardar archivo de reporte JSON | No | Ninguno (imprimir a stdout) |
| `--help` | Mostrar mensaje de ayuda | No | - |

### Ejemplos

**1. Ejecución Básica (QEMU y VirtualBox)**
```bash
python probe.py --image kernel.img
```

**2. Emuladores Específicos**
```bash
python probe.py --image kernel.img --emulators qemu
```

**3. Timeout Largo para Boot Lento**
```bash
python probe.py --image kernel.img --timeout 30
```

**4. Integración CI/CD (Guardar JSON)**
```bash
python probe.py --image kernel.img --output results.json
```

### Códigos de Salida

- `0`: Éxito (Análisis completado)
- `1`: Error (Argumentos inválidos, imagen no encontrada, fallo de análisis)

---

**[← Back to Home](Home)**
