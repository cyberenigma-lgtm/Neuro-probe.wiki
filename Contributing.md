# Contributing

[English](#english) | [Español](#español)

---

<a name="english"></a>
## 🇬🇧 English

We welcome contributions! 

### How to Contribute

1. **Fork** the repository
2. **Clone** your fork
3. **Branch** off `main`
4. **Code** your changes
5. **Test** using `test_suite.py`
6. **Push** and create a **Pull Request**

### Code Style

- **Python:** PEP 8
- **Comments:** Bilingual if possible, English mandatory
- **Structure:** Keep modularity (add new files for new logic)

### Testing

Run the included test suite before submitting:
```bash
python test_suite.py
```
Ensure all tests pass.

### Adding an Emulator

To add a new emulator (e.g. `vmware.py`), implement the `Emulator` base class interface found in `emulators/base.py`.

---

<a name="español"></a>
## 🇪🇸 Español

¡Damos la bienvenida a contribuciones!

### Cómo Contribuir

1. **Fork** el repositorio
2. **Clona** tu fork
3. **Rama (Branch)** desde `main`
4. **Programa** tus cambios
5. **Prueba** usando `test_suite.py`
6. **Push** y crea un **Pull Request**

### Estilo de Código

- **Python:** PEP 8
- **Comentarios:** Bilingüe si es posible, Inglés obligatorio
- **Estructura:** Mantén la modularidad

### Testing

Ejecuta la suite de pruebas incluida antes de enviar:
```bash
python test_suite.py
```
Asegura que todos los tests pasen.

### Añadir un Emulador

Para añadir un nuevo emulador (ej. `vmware.py`), implementa la interfaz de la clase base `Emulator` que se encuentra en `emulators/base.py`.

---

**[← Back to Home](Home)**
