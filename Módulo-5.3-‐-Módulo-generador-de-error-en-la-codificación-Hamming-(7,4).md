## Objetivo:
> Generar un código HVL para la FPGA Nano Tang 9k que simule el error producido en la transferencia de un conjunto de datos enviados.

## Descripción:
>  Dentro del proceso de emisión y recepción de datos se pueden producir errores en el paquete enviado. Por lo que el emisor y el receptor respectivamente decodifican y codifican los datos enviados mediante el algoritmo Hamming (7,4) con el fin de que el receptor pueda codificarlos y a la vez detectar el error de un bit y corregirlo o que identifique dos o más bits erroneos. Para lograr comprobar el funcionamiento del algorimo de Hamming se debe poder simular la inserción de errores en el paquete de bits y de esto se encarga este módulo.

## Diagrama de bloques:
<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/38f048b3ad924cee89513b90348bd02ffc368951/doc/imagenes/Mod5_3GenError.png" width="700">

## Tabla 1.


## Circuito combinacional del generador de error 
<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/1c8a82287be38069a902b28ea9b89f22b162aa4c/doc/imagenes/CircuitoGenError.jpg" width="700">
>Observación Ampliada -> Click Derecho -> Abrir en otra pestaña


## Programación VHVL del codificador:



## Generación y pruebas Testbench:


## Encapsulamiento:





