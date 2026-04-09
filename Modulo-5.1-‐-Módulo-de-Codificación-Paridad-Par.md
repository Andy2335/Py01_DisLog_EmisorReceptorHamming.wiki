# Módulo de codificación Hamming (7,4) con paridad par

## Descripción del Módulo
Este módulo implementa la codificación Hamming (7,4) con paridad par para una palabra de entrada de 4 bits.  
Su función es recibir una palabra binaria de 4 bits y generar una palabra codificada de 7 bits, agregando 3 bits de paridad que permiten posteriormente detectar y corregir errores de un solo bit en el receptor.


---

## Objetivo 

Codificar una palabra binaria de 4 bits en formato Hamming (7,4), usando paridad par, para producir una salida de 7 bits lista para ser transmitida al transmisor.

---

## Diagrama de bloques:
<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/b3750da508aa32642bcd2d97f5dc79d9d07d7d1c/doc/imagenes/MOD%20Hamming.png" width="700">

## Entradas y salidas

### Entrada
- `data_in[3:0]`: palabra binaria de 4 bits  
  - `data_in[3] = d3`
  - `data_in[2] = d2`
  - `data_in[1] = d1`
  - `data_in[0] = d0`

### Salida
- `code_out[6:0]`: palabra codificada Hamming (7,4)  
  Distribución usada en este diseño:

| Índice en salida | Posición Hamming | Contenido |
|---|---:|---|
| `code_out[6]` | 1 | `p1` |
| `code_out[5]` | 2 | `p2` |
| `code_out[4]` | 3 | `d3` |
| `code_out[3]` | 4 | `p4` |
| `code_out[2]` | 5 | `d2` |
| `code_out[1]` | 6 | `d1` |
| `code_out[0]` | 7 | `d0` |

---

## Fundamento del Código Hamming

En el código Hamming (7,4), los bits de paridad se ubican en las posiciones que son potencias de 2:

- Posición 1 → `p1`
- Posición 2 → `p2`
- Posición 4 → `p4`

Los bits de datos se ubican en las posiciones restantes:

- Posición 3 → `d3`
- Posición 5 → `d2`
- Posición 6 → `d1`
- Posición 7 → `d0`

Para paridad par, las ecuaciones utilizadas son:

- `p1 = d3 ⊕ d2 ⊕ d0`
- `p2 = d3 ⊕ d1 ⊕ d0`
- `p4 = d2 ⊕ d1 ⊕ d0`

---

## Diagrama del módulo Hamming (7,4)

```text
                    ┌──────────────────────────────┐
                    │      Mod 5.1                 │
                    │   Hamming Encoder (7,4)      │
                    │        Paridad Par           │
                    └──────────────────────────────┘
       PIN25  data_in[0] ───────────────►
       PIN26  data_in[1] ───────────────►
       PIN27  data_in[2] ───────────────►
       PIN28  data_in[3] ───────────────►

       PIN29  err_sw[0]  ───────────────►
       PIN30  err_sw[1]  ───────────────►
       PIN33  err_sw[2]  ───────────────►

       ◄────────────── code_out[0]  PIN79
       ◄────────────── code_out[1]  PIN80
       ◄────────────── code_out[2]  PIN81
       ◄────────────── code_out[3]  PIN82
       ◄────────────── code_out[4]  PIN83
       ◄────────────── code_out[5]  PIN84
       ◄────────────── code_out[6]  PIN85
```

---

## Código de codificación de paridad par

Código fuente:
[`design/hamming74_encoder.sv`](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/ModParidadPar/5_1%20Paridad%20Par/design/hamming74_encoder.sv)

---

## Ejemplo de funcionamiento verificado en simulación

El caso `data_in = 4'b1011` fue probado en el testbench del módulo.

Salida esperada:

`code_out = 7'b0110011`

Link del código prueba: [`sim/tb_hamming74_encoder.sv`](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/ModParidadPar/5_1%20Paridad%20Par/sim/tb_hamming74_encoder.sv)

---

## Ejemplo anterior. Funcionamiento 

Según la entrada del ejemplo anterior:

```text
data_in = 4'b1011
```

Entonces:

```text
d3 = 1
d2 = 0
d1 = 1
d0 = 1
```

### Cálculo de bits de paridad

```text
p1 = d3 ⊕ d2 ⊕ d0
p1 = 1 ⊕ 0 ⊕ 1 = 0

p2 = d3 ⊕ d1 ⊕ d0
p2 = 1 ⊕ 1 ⊕ 1 = 1

p4 = d2 ⊕ d1 ⊕ d0
p4 = 0 ⊕ 1 ⊕ 1 = 0
```

### Salida codificada

```text
code_out = {p1,p2,d3,p4,d2,d1,d0}
code_out = 0110011
```

---

## Tabla de ejemplo

| data_in | p1 | p2 | p4 | code_out |
|-------|---|---|---|---------|
| 0000 | 0 | 0 | 0 | 0000000 |
| 0001 | 1 | 1 | 1 | 1101001 |
| 0010 | 0 | 1 | 1 | 0101010 |
| 0011 | 1 | 0 | 0 | 1000011 |
| 1011 | 0 | 1 | 0 | 0110011 |

