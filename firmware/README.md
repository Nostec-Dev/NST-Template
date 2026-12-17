# NST-XXXX - Firmware

*(English version below / Versión en español abajo)*

---

## English

**Status: [in development / working / V1.0].** PlatformIO (C++) source code for the [microcontroller] of the NST-XXXX. Licensed under GPLv3 (see [`LICENSE`](../LICENSE)).

### Functions
* [Function 1].
* [Function 2].
* Safety: [protections the firmware implements].

### Pin Map
<!-- Copia aquí el resumen; el mapa completo va en docs/02-pines-y-conectores.md. Mantén include/pins.h igual a esta tabla. -->

| Function | GPIO |
|---|---|
| [Function] | [n] |

### Build and Upload
1. Install [Visual Studio Code](https://code.visualstudio.com/) and the **PlatformIO IDE** extension.
2. Open this `firmware/` folder in VS Code.
3. Connect the board by USB and use **PlatformIO: Build**, then **PlatformIO: Upload**.
4. **PlatformIO: Serial Monitor** shows the debug messages.

### Folder Structure
* `platformio.ini`: board, framework and build options.
* `include/pins.h`: every pin of the board in one place.
* `src/main.cpp`: program entry point.
* `lib/`: project libraries.

---

## Español

**Estado: [en desarrollo / funcionando / V1.0].** Código fuente en C++ (PlatformIO) para el [microcontrolador] de la NST-XXXX. Se publica con licencia GPLv3 (ver [`LICENSE`](../LICENSE)).

### Funciones
* [Función 1].
* [Función 2].
* Seguridad: [protecciones que implementa el firmware].

### Mapa de pines

| Función | GPIO |
|---|---|
| [Función] | [n] |

### Compilar y cargar
1. Instala [Visual Studio Code](https://code.visualstudio.com/) y la extensión **PlatformIO IDE**.
2. Abre esta carpeta `firmware/` en VS Code.
3. Conecta la placa por USB y usa **PlatformIO: Build** y luego **PlatformIO: Upload**.
4. **PlatformIO: Serial Monitor** muestra los mensajes de depuración.

### Estructura de la carpeta
* `platformio.ini`: placa, framework y opciones de compilación.
* `include/pins.h`: todos los pines de la placa en un solo lugar.
* `src/main.cpp`: punto de entrada del programa.
* `lib/`: librerías propias del proyecto.

---
*Designed by Hugo Llanos - Nostec*
