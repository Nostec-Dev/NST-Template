# NST-XXXX - Hardware

*(English version below / Versión en español abajo)*

---

## English

This folder contains the electronic design and manufacturing files of the **NST-XXXX V1.0**, [one sentence about what the board does].

### Directory Contents
<!-- Deja solo los archivos que existan. Usa el formato NST-XXXX_Tipo_V1.0.ext -->
* **`NST-XXXX_Schematic_V1.0.pdf`:** the circuit diagram. Use it to understand the connections and to troubleshoot the board.
* **`NST-XXXX_Schematic_EasyEDA_V1.0.json`:** editable schematic (EasyEDA Std).
* **`NST-XXXX_PCB_EasyEDA_V1.0.json`:** editable PCB (EasyEDA Std).
* **`NST-XXXX_Gerber_V1.0.zip`:** PCB manufacturing files. Upload this ZIP intact to JLCPCB, PCBWay or a similar service.
* **`NST-XXXX_BOM_V1.0.csv`:** bill of materials with LCSC part numbers.
* **`NST-XXXX_CPL_V1.0.csv`:** pick and place file, needed only for SMT assembly.
* **`NST-XXXX_3D_V1.0.step`:** 3D model of the board, to design enclosures.

### Opening the Files and Exporting for Manufacturing
1. In EasyEDA Std, open each JSON file with **File → Open → EasyEDA Source**.
2. In the PCB, rebuild the copper areas (**Shift + B**) and run the **DRC**.
3. Export the Gerber files with **Fabrication → PCB Fabrication File (Gerber)** and, for SMT assembly, the **Pick and Place File**.

### Main Features
* **[Feature]:** [key values].
* **[Feature]:** [key values].

### Power Supply & Safety Requirements
* **Power supply:** [voltage and minimum current].
* **Fuse:** [on-board or external, rating].
* **[Other requirement]:** [description].

Detailed documentation (in Spanish): [`docs/`](../docs/README.md).

---

## Español

Esta carpeta contiene los archivos de diseño electrónico y de fabricación de la **NST-XXXX V1.0**, [una frase sobre lo que hace la placa].

### Contenido de la carpeta
* **`NST-XXXX_Schematic_V1.0.pdf`:** el diagrama del circuito. Úsalo para entender las conexiones y para diagnosticar la placa.
* **`NST-XXXX_Schematic_EasyEDA_V1.0.json`:** esquemático editable (EasyEDA Std).
* **`NST-XXXX_PCB_EasyEDA_V1.0.json`:** PCB editable (EasyEDA Std).
* **`NST-XXXX_Gerber_V1.0.zip`:** archivos de fabricación de la PCB. Sube este ZIP intacto a JLCPCB, PCBWay o un servicio similar.
* **`NST-XXXX_BOM_V1.0.csv`:** lista de materiales con códigos LCSC.
* **`NST-XXXX_CPL_V1.0.csv`:** archivo de posiciones, necesario solo si pides ensamblaje SMT.
* **`NST-XXXX_3D_V1.0.step`:** modelo 3D de la placa, para diseñar carcasas.

### Abrir los archivos y exportar para fabricar
1. En EasyEDA Std, abre cada JSON con **File → Open → EasyEDA Source**.
2. En la PCB, reconstruye las zonas de cobre (**Shift + B**) y corre el **DRC**.
3. Exporta los Gerber con **Fabrication → PCB Fabrication File (Gerber)** y, si pides ensamblaje SMT, el **Pick and Place File**.

### Características principales
* **[Característica]:** [valores clave].
* **[Característica]:** [valores clave].

### Requisitos de alimentación y seguridad
* **Fuente:** [voltaje y corriente mínima].
* **Fusible:** [en la placa o externo, valor].
* **[Otro requisito]:** [descripción].

Documentación detallada: [`docs/`](../docs/README.md).

---
*Designed by Hugo Llanos - Nostec*
