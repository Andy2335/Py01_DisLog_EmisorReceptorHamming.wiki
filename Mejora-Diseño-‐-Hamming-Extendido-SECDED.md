# Mejora al sistema actual
> El sistema actual permite el envio y recepción de bloques de 7bits que implementan el algoritmo Hamming (7,4) en donde 4bits son información del mensaje y 3bits adicionales que se encargan de verificarlo. En donde solo se tiene la capacidad de detectar si hay 1 error y en qué bit está ubicado para ser corregido. Su deficiencia está en los casos en dónde hay más de 1bit erroneo. Como solución a esto se implementa el algoritmo de Hamming extendido (8,4) el cual agrega un bit de paridad global con este cambio ahora es capaz de corregir 1bit erroneo de manera confiable ó detectar si hay 2 bits erroneos.

![HammingExt](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/2794e4b522de494d63614a044a0176fbb70596f2/doc/imagenes/M%C3%B3dulo%20Hamming%20Extendido.png)

# Implementación Algoritmo Hamming Extendido (8,4)
> El Algoritmo Hamming Extendido...

![alt](url)

## Módulo de codificación Hamming - Emisor
### Paso 1: Implementar codificación Hamming (7, 4) "Normal"

En este paso se implementa la versión básica del código Hamming (7,4), la cual ta se documentó en la wiki, en el Modulo 5.1 ‐ Módulo de Codificación Paridad Par.  Enlace:  [wiki](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/wiki/Modulo-5.1-%E2%80%90-M%C3%B3dulo-de-Codificaci%C3%B3n-Paridad-Par)

A rasgos generales, se toman 4 bits de datos y se generan 3 bits de paridad (p1, p2, p4), formando una palabra de 7 bits.

El objetivo principal del sistema es lograr detectar y corregir errores simples insertados en los bits al receptor.

### Paso 2: Calcular bit de paridad global "Bit 8"

En este paso se madifica la codificación Hamming (7,4) normal, vista anteriormente, a una versión **SECDED (8,4)**, agregando un bit adicional de paridad global llamado **p8**.

En la versión Hamming (7,4) normal, la palabra codificada está formada por 7 bits:

    {p1, p2, d3, p4, d2, d1, d0}

donde:

- d3, d2, d1, d0 son los bits de datos  
- p1, p2, p4 son los bits de paridad de Hamming  

Para convertir esta palabra en una versión SECDED, se agrega un octavo bit, llamado bit de paridad global, quedando la palabra final de esta forma:

    {p8, p1, p2, d3, p4, d2, d1, d0}

El bit p8 se calcula como el XOR de todos los bits de la palabra Hamming de 7 bits:

    p8 = p1 ⊕ p2 ⊕ d3 ⊕ p4 ⊕ d2 ⊕ d1 ⊕ d0

En SystemVerilog se implementa así:

    p8 = ^code_out[6:0];
    code_out[7] = p8;

La función ^code_out[6:0] realiza el XOR de todos los bits, generando la paridad global.

Esto permite que el sistema pase de Hamming (7,4) a SECDED (8,4), lo cual significa que ahora se puede dar la corrección de un error simple y la detección de errores dobles  

Además, fue necesario modificar en el código original:

- El tamaño de la salida (de 7 a 8 bits)  
- El encoder  
- El módulo de inserción de error  
- El archivo de constraints (agregando el pin para Transf[7])  

Con esto, el transmisor genera una palabra SECDED completa de 8 bits lista para su transmisión.

Código SECDEC que se implementó en el proyecto: [`src/Transmisor/design/top_secdec.sv`](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/SECDED/src/Transmisor/design/top_secdec.sv)



### Paso 3: Simular la transmisión - "Errores"

En este paso se implementa la simulación de errores durante la transmisión de la palabra codificada, con el objetivo de verificar el comportamiento del sistema por posibles fallas en la comunicación.

Para esto, se utiliza un módulo que permite invertir (cambiar) un bit específico de la palabra SECDED antes de ser transmitida.

La palabra original codificada es:

    WordHamming[7:0]

y la salida transmitida es:

    transmision[7:0]

Por defecto, la transmisión es igual a la palabra codificada:

    transmision = WordHamming

Sin embargo, dependiendo del valor de la señal:

    BitError[3:0]

se invierte uno de los bits de la palabra.

El comportamiento es el siguiente:

- 0000 → sin error  
- 0001 → error en el bit 0  
- 0010 → error en el bit 1  
- 0011 → error en el bit 2  
- 0100 → error en el bit 3  
- 0101 → error en el bit 4  
- 0110 → error en el bit 5  
- 0111 → error en el bit 6  
- 1000 → error en el bit 7  

Esto se implementa en el código mediante una estructura `case`, donde se invierte el bit seleccionado:

    transmision[i] = ~WordHamming[i]

Este módulo permite simular errores de un solo bit, lo cual es suficiente para validar el funcionamiento del código SECDED.

Para implementar esto y probarlo, se modificó el testbench original, para revisar que todo funcionara correctamente también en esta versión SECDED: [`src/Transmisor/sim/top_secdec_tb.sv`](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/SECDED/src/Transmisor/sim/top_secdec_tb.sv)








