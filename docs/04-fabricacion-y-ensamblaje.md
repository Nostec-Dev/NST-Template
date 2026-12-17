# 4. Fabricación y ensamblaje

[← Índice de la documentación](README.md)

## Archivos

| Archivo | Para qué |
|---|---|
| [`hardware/NST-XXXX_Gerber_V1.0.zip`](../hardware/) | Fabricar la PCB |
| [`hardware/NST-XXXX_BOM_V1.0.csv`](../hardware/) | Lista de materiales con códigos LCSC |
| [`hardware/NST-XXXX_CPL_V1.0.csv`](../hardware/) | Posiciones para el ensamblaje SMT |

## Pedir la PCB

| Opción | Valor |
|---|---|
| Capas | [2 / 4] |
| Tamaño | [ancho × alto mm] |
| Espesor | 1,6 mm |
| Color | [color] |
| Acabado | HASL |
| Cobre exterior | 1 oz |
| Vías | Tented (cubiertas) |

## Ensamblaje

<!-- Qué ensambla el fabricante y qué se suelda a mano. En JLCPCB, las piezas Basic no pagan cargo de montaje y cada referencia Extended paga uno; conviene decidir cuáles soldar a mano. -->

| Opción | Qué ensambla el fabricante | Qué sueldas tú |
|---|---|---|
| [Opción] | [Piezas] | [Piezas] |

## Piezas con agujero (soldadura a mano)

| Pieza | Cantidad | Dónde va |
|---|---|---|
| [Pieza] | [n] | `[ref]` |

## Lo que hay que comprar aparte

- [Pieza que no está en la BOM].
- [Fuente, fusible, módulos, cables…].

## Orden de soldadura y orientación

1. De lo más bajo a lo más alto: [orden].

| Pieza | Cómo orientarla |
|---|---|
| Electrolíticos | La franja es el negativo; el + va al lado marcado en la serigrafía |
| Diodos | La franja es el cátodo; va hacia la marca de la serigrafía |
| [Pieza] | [Indicación] |
