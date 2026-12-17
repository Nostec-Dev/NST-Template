# 1. Cómo funciona la NST-XXXX

[← Índice de la documentación](README.md)

## Para qué existe

<!-- El problema que resuelve: en qué máquina va, qué tenía antes y por qué hacía falta esta placa. Dos o tres párrafos cortos. -->
[Qué problema resuelve y en qué sistema se usa.]

La placa hace tres cosas:

1. [Función 1].
2. [Función 2].
3. [Función 3].

## Diagrama de bloques

```mermaid
flowchart TB
    IN["[Entrada]"] --> P["[Protección]"]
    P --> A["[Etapa 1]"]
    A --> B["[Etapa 2]"]
    B --> OUT["[Salida]"]
```

## Esquemático

[![Esquemático](img/esquematico.png)](../hardware/NST-XXXX_Schematic_V1.0.pdf)

*Toca la imagen para abrir el PDF.*

---

<!-- Una sección por bloque del esquemático, en el mismo orden. En cada una: qué componentes tiene, qué hace y por qué se eligió así. -->

## Etapa 1: [nombre]

Componentes: `[ref]`, `[ref]`.

- **[Componente o función].** [Qué hace y por qué está ahí.]
- **[Componente o función].** [Qué hace y por qué está ahí.]

## Etapa 2: [nombre]

Componentes: `[ref]`, `[ref]`.

| Función | Cómo está configurada |
|---|---|
| [Función] | [Componentes y valores] |

## Indicadores

| LED | Encendido significa |
|---|---|
| [Nombre] | [Condición] |

## Resumen de protecciones

| Situación | Qué la cubre |
|---|---|
| Sobrecorriente o corto | [Fusible, límite de corriente…] |
| Polaridad invertida | [Componente o "no tiene"] |
| Picos de voltaje | [TVS…] |
