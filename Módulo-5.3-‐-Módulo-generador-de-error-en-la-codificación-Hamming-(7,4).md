## Objetivo:
> Generar un código HVL para la FPGA Nano Tang 9k que simule el error producido en la transferencia de un conjunto de datos enviados.

## Descripción:
>  Dentro del proceso de emisión y recepción de datos se pueden producir errores en el paquete enviado. Por lo que el emisor y el receptor respectivamente decodifican y codifican los datos enviados mediante el algoritmo Hamming (7,4) con el fin de que el receptor pueda codificarlos y a la vez detectar el error de un bit y corregirlo o que identifique dos o más bits erroneos. Para lograr comprobar el funcionamiento del algorimo de Hamming se debe poder simular la inserción de errores en el paquete de bits y de esto se encarga este módulo.

## Diagrama de bloques:
<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/38f048b3ad924cee89513b90348bd02ffc368951/doc/imagenes/Mod5_3GenError.png" width="700">

## Tabla 1. Tabla de verdad del generador de error:

## Análisis de los resultados de la tabla de verdad:
>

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





