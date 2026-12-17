# NST-XXXX: [Project name]

> **Plantilla Nostec.** Lee [`PLANTILLA.md`](PLANTILLA.md) para adaptarla y borra este aviso.

*(English version below / Versión en español abajo)*

<!-- Imagen principal: un render mientras no esté fabricada y una foto real cuando lo esté. -->
![NST-XXXX](docs/img/vista-superior.png)

---

## English

<!-- Una o dos frases: qué es, para qué sirve y en qué máquina o sistema se usa. -->
The **NST-XXXX** is [what it is] for [what it does / where it is used].

### Project Status
<!-- Una línea por parte. Valores típicos: completed, manufactured, in development, pending. -->
* **Hardware:** [status] (V1.0)
* **Firmware:** [status]
* **Mechanical design:** [status]

### Main Features
<!-- Cinco o seis puntos con los datos que importan: voltajes, corrientes, microcontrolador, protecciones. -->
* **[Feature]:** [short description with key values].
* **[Feature]:** [short description].
* **[Feature]:** [short description].

### Block Diagram

```mermaid
flowchart LR
    IN["[Input]"] --> A["[Stage 1]"]
    A --> B["[Stage 2]"]
    B --> OUT["[Output]"]
```

### Connections

| Connector | Pin 1 | Pin 2 | Connects to |
|---|---|---|---|
| `[NAME]` | [signal] | [signal] | [device] |

### Repository Structure
* **`/hardware`**: schematic (PDF and EasyEDA), PCB (EasyEDA and Gerber), BOM, CPL and 3D model.
* **`/firmware`**: PlatformIO source code.
* **`/mechanical`**: STL and STEP files of the parts.
* **`/docs`**: detailed technical documentation (in Spanish) and images.

### Documentation (in Spanish)
1. [How it works](docs/01-funcionamiento.md)
2. [Pins and connectors](docs/02-pines-y-conectores.md)
3. [Design calculations](docs/03-calculos.md)
4. [Manufacturing and assembly](docs/04-fabricacion-y-ensamblaje.md)
5. [Bring-up and testing](docs/05-puesta-en-marcha.md)
6. [History](docs/06-historial.md)

### Safety Notes
<!-- Fuente necesaria, fusible, polaridad, partes calientes o con alto voltaje, qué no conectar con la placa encendida. -->
* [Power supply and fuse requirements].
* [Main precautions].

### License
* **Hardware** (`/hardware`): CERN-OHL-S-2.0.
* **Firmware** (`/firmware`): GPLv3.

Details in [`LICENSE`](LICENSE).

---

## Español

<!-- La misma información que la versión en inglés. -->
La **NST-XXXX** es [qué es] para [qué hace / dónde se usa].

### Estado del Proyecto
* **Hardware:** [estado] (V1.0)
* **Firmware:** [estado]
* **Diseño mecánico:** [estado]

### Características Principales
* **[Característica]:** [descripción corta con los valores clave].
* **[Característica]:** [descripción corta].
* **[Característica]:** [descripción corta].

### Diagrama de Bloques

```mermaid
flowchart LR
    IN["[Entrada]"] --> A["[Etapa 1]"]
    A --> B["[Etapa 2]"]
    B --> OUT["[Salida]"]
```

### Conexiones

| Conector | Pin 1 | Pin 2 | Va a |
|---|---|---|---|
| `[NOMBRE]` | [señal] | [señal] | [dispositivo] |

### Estructura del Repositorio
* **`/hardware`**: esquemático (PDF y EasyEDA), PCB (EasyEDA y Gerber), BOM, CPL y modelo 3D.
* **`/firmware`**: código fuente para PlatformIO.
* **`/mechanical`**: archivos STL y STEP de las piezas.
* **`/docs`**: documentación técnica detallada e imágenes.

### Documentación
1. [Cómo funciona](docs/01-funcionamiento.md)
2. [Pines y conectores](docs/02-pines-y-conectores.md)
3. [Cálculos de diseño](docs/03-calculos.md)
4. [Fabricación y ensamblaje](docs/04-fabricacion-y-ensamblaje.md)
5. [Puesta en marcha y pruebas](docs/05-puesta-en-marcha.md)
6. [Historial](docs/06-historial.md)

### Notas de Seguridad
* [Requisitos de fuente y fusible].
* [Precauciones principales].

### Licencia
* **Hardware** (`/hardware`): CERN-OHL-S-2.0.
* **Firmware** (`/firmware`): GPLv3.

Detalles en [`LICENSE`](LICENSE).

---
*Designed by Hugo Llanos - Nostec*
