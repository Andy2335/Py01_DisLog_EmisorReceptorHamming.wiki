# Diseño digital combinacional en dispositivos programables
Este proyecto implementa dos sistemas digitales un Emisor-Receptor con Código Hamming (7,4) para la corrección de errores y un oscilador en anillo para producir una señal de reloj. Además de las posibles mejoras del Emisor - Receptor Hamming y la funcionalidad del oscilador de anillo en sistemas digitales.

## Sistema Emisor-Receptor con Código Hamming (7,4)
Este proyecto implementa un sistema digital de transmisión y recepción de datos con detección y corrección de errores utilizando el algoritmo **Hamming (7,4)** sobre una FPGA **Tang Nano 9K**.

## Objetivo del Proyecto
Diseñar e implementar un sistema digital programable capaz de demostrar el funcionamiento práctico del código Hamming (7,4) en un entorno real de hardware, validando su capacidad de:

- **Detección de errores**
- **Corrección de errores de un solo bit**
- **Recuperación de datos originales**

El sistema permite:
- Ingresar una palabra de datos de 4 bits.
- Codificar dicha palabra con Hamming (7,4).
- Simular errores en cualquier bit transmitido.
- Transmitir la palabra codificada al receptor.
- Detectar y corregir errores de un solo bit.
- Visualizar datos y estados mediante displays de 7 segmentos e indicadores LED.

El sistema está dividido en dos grandes bloques: **Transmisor y Receptor**

### Transmisor
Responsable de:

1. Recibir palabra de 4 bits.
2. Codificar usando Hamming (7,4).
3. Permitir inserción manual de error.
4. Transmitir palabra de 7 bits.

### Circuito lógico
<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/72acfdb7f2096a860ce7f8336c35dc0469f61547/doc/imagenes/DiagramaConexi%C3%B3nEmisor.jpg" width="700">

### Implementación Circuito
<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/ed75d05014ae4b4bd7023ea22161bb1d16848676/doc/imagenes/Implementacion1.jpeg" width="700">

### Receptor
Responsable de:

1. Recibir palabra codificada.
2. Calcular síndrome de error.
3. Detectar posición del bit erróneo.
4. Corregir error automáticamente.
5. Recuperar palabra original.

[Enlace al Receptor](https://github.com/GabrielChavarria/proyecto1-dise-o-logico/wiki)