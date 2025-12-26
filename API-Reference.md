# API Reference

[English](#english) | [Español](#español)

---

<a name="english"></a>
## 🇬🇧 English

Use Neuro-Probe classes in your own Python scripts.

### Core Class: `NeuroProbe`

```python
from probe import NeuroProbe

probe = NeuroProbe(config_path="config.json")
```

#### Methods

- **`run_analysis(image_path, emulators, timeout)`**
  Running the full analysis pipeline.
  - Returns: `Dict` with results

- **`compare_results(results)`**
  Compares outputs from run_analysis.
  - Returns: `List` of differences

### Emulator Classes

Located in `emulators/`.

#### `BaseEmulator`

- **`run(image_path, timeout)`** -> `bool`
- **`get_serial_output()`** -> `str`
- **`cleanup()`** -> `void`

### Example Script

```python
from probe import NeuroProbe

def test_kernel():
    probe = NeuroProbe()
    
    # Run QEMU only
    results = probe.run_analysis(
        "kernel.img",
        ["qemu"],
        timeout=5
    )
    
    # Check output
    if "PANIC" in results["qemu"]["output"]:
        print("Kernel Panic detected!")
    else:
        print("Kernel OK")

if __name__ == "__main__":
    test_kernel()
```

---

<a name="español"></a>
## 🇪🇸 Español

Usa las clases de Neuro-Probe en tus propios scripts de Python.

### Clase Principal: `NeuroProbe`

```python
from probe import NeuroProbe

probe = NeuroProbe(config_path="config.json")
```

#### Métodos

- **`run_analysis(image_path, emulators, timeout)`**
  Ejecuta el pipeline de análisis completo.
  - Retorna: `Dict` con resultados

- **`compare_results(results)`**
  Compara salidas de run_analysis.
  - Retorna: `List` de diferencias

### Clases de Emulador

Ubicadas en `emulators/`.

#### `BaseEmulator`

- **`run(image_path, timeout)`** -> `bool`
- **`get_serial_output()`** -> `str`
- **`cleanup()`** -> `void`

### Script de Ejemplo

```python
from probe import NeuroProbe

def test_kernel():
    probe = NeuroProbe()
    
    # Ejecutar solo QEMU
    results = probe.run_analysis(
        "kernel.img",
        ["qemu"],
        timeout=5
    )
    
    # Revisar salida
    if "PANIC" in results["qemu"]["output"]:
        print("Kernel Panic detectado!")
    else:
        print("Kernel OK")

if __name__ == "__main__":
    test_kernel()
```

---

**[← Back to Home](Home)**
