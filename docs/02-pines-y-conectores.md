# 2. Pines y conectores

[← Índice de la documentación](README.md)

## Mapa de la placa

<!-- Vista superior con números sobre cada conector, botón y LED, y la tabla con el mismo orden. -->
![Mapa de conectores](img/mapa-conectores.png)

| # | Serigrafía | Qué se conecta |
|---|---|---|
| 1 | `[NOMBRE]` | [Dispositivo] |

## Conectores, pin por pin

<!-- Agrupa por tipo: alimentación, potencia, motores, sensores. Usa los nombres de la serigrafía. -->

| Conector | Tipo | Pin 1 | Pin 2 | Notas |
|---|---|---|---|---|
| `[NOMBRE]` | [Bornera 5,0 mm / JST XH 2,54 mm / header] | [señal] | [señal] | [voltaje, corriente máxima, GPIO] |

> [Advertencias de conexión: qué no se debe unir, qué tipo de interruptor usar, etc.]

## Mapa de pines del microcontrolador

<!-- Borra esta sección si la placa no tiene microcontrolador. Debe coincidir con firmware/include/pins.h. -->

| Pin del módulo | GPIO | Red en el esquemático | Función |
|---|---|---|---|
| [n] | [GPIOn] | `[RED]` | [Función] |

**Pines libres:** [lista].
**Pines de arranque (strapping) conectados:** [lista y cómo se usan].

## Configuración

<!-- Interruptores DIP, puentes (jumpers), potenciómetros: qué posición hace qué. -->

| Interruptor o puente | Posición | Efecto |
|---|---|---|
| `[NOMBRE]` | [ON / OFF] | [Efecto] |
