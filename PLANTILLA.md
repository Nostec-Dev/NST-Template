# Cómo usar esta plantilla

Plantilla para los repositorios de proyectos **Nostec**. Sigue la misma estructura de [NST-FRC32](https://github.com/Nostec-Dev/NST-FRC32) y [NST-CPB48](https://github.com/Nostec-Dev/NST-CPB48).

> Cuando termines de adaptar el proyecto, **borra este archivo**.

## 1. Crear el repositorio

1. En GitHub, abre este repositorio y toca **Use this template → Create a new repository**.
2. Ponle el nombre con el formato `NST-` + función + número, por ejemplo:
   - `NST-FRC32`: *Filament Recycler Controller*, con ESP32.
   - `NST-CPB48`: *CNC Power Board*, de 48 V.
3. Escríbele una descripción corta, en inglés y español si cabe.

## 2. Reemplazar los marcadores

Busca y reemplaza en todos los archivos:

| Marcador | Reemplázalo por |
|---|---|
| `NST-XXXX` | El código del proyecto |
| `[Project name]` / `[Nombre del proyecto]` | El nombre descriptivo |
| `[...]` | El dato que pide cada texto entre corchetes |

Los comentarios `<!-- ... -->` son guías: explican qué escribir en cada sección y no se ven en GitHub. Puedes borrarlos al terminar.

## 3. Quitar lo que no aplique

| Carpeta | Bórrala si… |
|---|---|
| `firmware/` | El proyecto no tiene microcontrolador |
| `mechanical/` | El proyecto no tiene piezas impresas ni mecanizadas |
| Un documento de `docs/` | No tiene contenido para ese proyecto; quítalo también del índice |

## 4. Convenciones

**Nombres de archivo:** `NST-XXXX_Tipo_V1.0.ext`

| Tipo | Ejemplo |
|---|---|
| Esquemático para leer | `NST-XXXX_Schematic_V1.0.pdf` |
| Esquemático editable | `NST-XXXX_Schematic_EasyEDA_V1.0.json` |
| PCB editable | `NST-XXXX_PCB_EasyEDA_V1.0.json` |
| Fabricación | `NST-XXXX_Gerber_V1.0.zip` |
| Lista de materiales | `NST-XXXX_BOM_V1.0.csv` |
| Posiciones para ensamblaje | `NST-XXXX_CPL_V1.0.csv` |
| Modelo 3D | `NST-XXXX_3D_V1.0.step` |

**Versiones:**
- `V1.0` es la primera versión que se fabrica.
- Sube el número menor (`V1.1`) por correcciones que no cambian la función, y el mayor (`V2.0`) por cambios de diseño importantes.
- Las revisiones internas de diseño (rev 2.5, rev 2.6…) se cuentan en `docs/06-historial.md`.

**Idiomas:** los README en inglés y español, con el inglés primero; la documentación técnica de `docs/` en español.

**Imágenes:** van en `docs/img/` con nombres en minúsculas y guiones, por ejemplo `vista-superior.png` o `placa-fabricada.jpg`. Usa un render mientras la placa no esté fabricada y fotos reales cuando lo esté.

**Archivos editables:** publica siempre los archivos fuente de EasyEDA, no solo los Gerber. Con una licencia abierta es lo que permite que otros modifiquen el diseño.

## 5. Antes de publicar

- [ ] Reemplazaste todos los marcadores. Busca `NST-XXXX` y `[` para comprobarlo.
- [ ] Borraste las carpetas y documentos que no aplican.
- [ ] El README tiene imagen, estado, conexiones y notas de seguridad.
- [ ] `LICENSE` tiene el nombre del proyecto y el año correctos.
- [ ] En GitHub agregaste la descripción y los *topics*, por ejemplo `nostec`, `open-hardware`, `pcb`, `easyeda`, `esp32`.
- [ ] Borraste este archivo, `PLANTILLA.md`.

## 6. Cada vez que fabriques una versión

- [ ] Crea un **Release** en GitHub (`V1.0`, `V1.1`…) y adjunta el ZIP de Gerber, la BOM y el CPL de esa versión.
- [ ] Actualiza el estado en el README y agrega la versión en `docs/06-historial.md`.
- [ ] Agrega fotos de la placa fabricada y las mediciones de `docs/05-puesta-en-marcha.md`.
