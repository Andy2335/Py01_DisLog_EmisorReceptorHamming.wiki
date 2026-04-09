## Objetivo:
> Generar un código HVL para la FPGA Nano Tang 9k que simule el error producido en la transferencia de un conjunto de datos enviados.

## Descripción:
>  Dentro del proceso de emisión y recepción de datos se pueden producir errores en el paquete enviado. Por lo que el emisor y el receptor respectivamente decodifican y codifican los datos enviados mediante el algoritmo Hamming (7,4) con el fin de que el receptor pueda codificarlos y a la vez detectar el error de un bit y corregirlo o que identifique dos o más bits erroneos. Para lograr comprobar el funcionamiento del algorimo de Hamming se debe poder simular la inserción de errores en el paquete de bits y de esto se encarga este módulo.

## Diagrama de bloques:
<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/38f048b3ad924cee89513b90348bd02ffc368951/doc/imagenes/Mod5_3GenError.png" width="700">

## Requerimiento:
> Se toma como ejemplo una palabra de 7 bits que contempla 3bits de paridad y 4bits de datos implementando el algoritmo Hamming (7,4). Ej.(1111111) este representa el mensaje a transmitir y el módulo generador de error debe ser capaz de alterar 1bit a la vez cada uno de los bits en el complemento del bit original correspondiente. Por lo tanto se toma este ejemplo y se genera la tabla de verdad que representa este comportamiento.

## Tabla 1. Tabla de verdad del generador de error:

|                        | Cadena Error |    |    |    | Bits Transferencia |    |    |    |    |    |    |    |
|------------------------|--------------|----|----|----|--------------------|----|----|----|----|----|----|----|
| Posición<br>BitErroneo |              | E3 | E2 | E1 |                    | T7 | T6 | T5 | T4 | T3 | T2 | T1 |
| No Error               |              | 0  | 0  | 0  |                    | 1  | 1  | 1  | 1  | 1  | 1  | 1  |
| bit1                   |              | 0  | 0  | 1  |                    | 1  | 1  | 1  | 1  | 1  | 1  | 0  |
| bit2                   |              | 0  | 1  | 0  |                    | 1  | 1  | 1  | 1  | 1  | 0  | 1  |
| bit3                   |              | 0  | 1  | 1  |                    | 1  | 1  | 1  | 1  | 0  | 1  | 1  |
| bit4                   |              | 1  | 0  | 0  |                    | 1  | 1  | 1  | 0  | 1  | 1  | 1  |
| bit5                   |              | 1  | 0  | 1  |                    | 1  | 1  | 0  | 1  | 1  | 1  | 1  |
| bit6                   |              | 1  | 1  | 0  |                    | 1  | 0  | 1  | 1  | 1  | 1  | 1  |
| bit7                   |              | 1  | 1  | 1  |                    | 0  | 1  | 1  | 1  | 1  | 1  | 1  |



## Análisis de los resultados de la tabla de verdad:
> Se puede análisar desde un enfoque tradicional mediante POS (Product of sums), en lugar de esto se obseva que para cambiar un bit de posición se requiere cada una de las operaciones especificas de cada cadena de error y mediante una compuerta XNOR variar la salida de cada bit dependiendo del caso.

## Circuito combinacional del generador de error:
<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/1c8a82287be38069a902b28ea9b89f22b162aa4c/doc/imagenes/CircuitoGenError.jpg" width="700">

>Observación Ampliada -> Click Derecho -> Abrir en otra pestaña

## Configuración de pines - FPGA Nano Tanq 9k:
<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/e16aed143cce0d5a341fe56f3ef56d7b4f8522d8/doc/imagenes/MOD%205_3%20PINOUT.png" width="700">

## Programación VHVL del módulo generador de error:
[Lógica Módulo 5.3 GenError](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/1c8a82287be38069a902b28ea9b89f22b162aa4c/src/modulos/5_3GenError/src/design/top.sv)

## Generación y pruebas Testbench:
[Testbench Módulo 5.3 GenError](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/1c8a82287be38069a902b28ea9b89f22b162aa4c/src/modulos/5_3GenError/src/sim/top_tb.sv)

## Encapsulamiento:
[Código Fuente del Módulo 5.3 GenError](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/tree/1c8a82287be38069a902b28ea9b89f22b162aa4c/src/modulos/5_3GenError/src)





