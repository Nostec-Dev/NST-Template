# 3. Cálculos de diseño

[← Índice de la documentación](README.md)

<!-- Cada valor importante con su fórmula, el resultado y por qué se eligió. Cita la hoja de datos de donde sale cada constante. -->

Los valores de los componentes salen de sus hojas de datos: [componente, documento].

## Datos de partida

| Parámetro | Valor |
|---|---|
| Entrada | [voltaje] |
| Salida | [voltaje y corriente] |
| [Otro] | [valor] |

---

## 1. [Nombre del cálculo] ([componentes])

[Qué se calcula y por qué importa.]

```math
V_{OUT} = V_{REF}\left(1 + \frac{R_1}{R_2}\right)
```

Con [valores]: **[resultado]** ([rango con tolerancias]).

## 2. [Nombre del cálculo] ([componentes])

[Explicación.]

| Caso | Valor |
|---|---|
| Mínimo | [valor] |
| Típico | [valor] |
| Máximo | [valor] |

## Componentes con requisitos especiales

| Pieza | Qué debe cumplir un reemplazo |
|---|---|
| `[ref]` | [Voltaje, dieléctrico, potencia, encapsulado…] |

## Limitaciones conocidas e ideas para la siguiente versión

| Limitación | Idea para la siguiente versión |
|---|---|
| [Limitación] | [Mejora] |
