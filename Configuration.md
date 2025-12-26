# Configuration

[English](#english) | [Español](#español)

---

<a name="english"></a>
## 🇬🇧 English

Neuro-Probe uses a simple `config.json` file in the root directory.

### Default Configuration

```json
{
    "emulators": {
        "qemu": {
            "path": "qemu-system-x86_64",
            "cmd": "-m 32 -nographic -serial file:{serial_file}"
        },
        "virtualbox": {
             "path": "VBoxManage"
        }
    },
    "default_timeout": 5,
    "markers": "[]{}!?CT2L"
}
```

### Options Explained

- **emulators:** Dictionary of supported emulators.
  - **path:** Absolute path to executable. If in system PATH, just filename works.
  - **cmd:** (QEMU only) specific command arguments.
- **default_timeout:** Default time in seconds if not specified.
- **markers:** String of characters that are considered "significant markers" in serial output.

### Customizing Markers

If your kernel outputs specialized debug characters (e.g., `@` for interrupts, `#` for panic), add them to the `markers` string:

```json
"markers": "[]{}!?CT2L@#"
```

### Setting Paths

If emulators are not in your PATH, provide absolute paths (use `\\` for backslashes on Windows):

```json
"qemu": {
    "path": "C:\\Program Files\\qemu\\qemu-system-x86_64.exe"
}
```

---

<a name="español"></a>
## 🇪🇸 Español

Neuro-Probe utiliza un archivo `config.json` simple en el directorio raíz.

### Configuración Por Defecto

```json
{
    "emulators": {
        "qemu": {
            "path": "qemu-system-x86_64",
            "cmd": "-m 32 -nographic -serial file:{serial_file}"
        },
        "virtualbox": {
             "path": "VBoxManage"
        }
    },
    "default_timeout": 5,
    "markers": "[]{}!?CT2L"
}
```

### Explicación de Opciones

- **emulators:** Diccionario de emuladores soportados.
  - **path:** Ruta absoluta al ejecutable. Si está en PATH del sistema, solo el nombre funciona.
  - **cmd:** (Solo QEMU) argumentos específicos de comando.
- **default_timeout:** Tiempo por defecto en segundos si no se especifica.
- **markers:** Cadena de caracteres que son considerados "marcadores significativos" en la salida serial.

### Personalizando Marcadores

Si tu kernel imprime caracteres de debug especializados (ej. `@` para interrupciones, `#` para panic), agrégalos a la cadena `markers`:

```json
"markers": "[]{}!?CT2L@#"
```

### Configurando Rutas

Si los emuladores no están en tu PATH, provee rutas absolutas (usa `\\` para barras invertidas en Windows):

```json
"qemu": {
    "path": "C:\\Program Files\\qemu\\qemu-system-x86_64.exe"
}
```

---

**[← Back to Home](Home)**
