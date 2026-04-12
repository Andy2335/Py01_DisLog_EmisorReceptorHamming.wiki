#Testbench y Simulación – Emisor Hamming (7,4)

---

## Objetivo del Testbench:

El Testbench en la programación funciona para verificar el correcto funcionamiento del módulo "top", el cual incluye:

- Codificación Hamming (7,4)
- Inserción de errores 
- Visualización del dato en display de 7 segmentos

Y busca comprobar con esto que el código Hamming generado es correcto, la inserción de errores funciona correctamente y la salida coincide con lo esperado en todos los casos

---

## Descripción del Testbench:

El archivo "top_tb.sv" realiza pruebas automáticas sobre el módulo "top".

El testbench lo que hace en la práctica es:

 - Recorrer todos los valores posibles de "data_in" (0000 a 1111)
 - Aplica diferentes valores de "BitError" (0 a 7) y por último
 - Compara la salida obtenida con la salida esperada.

---

### Validación:

Para cada prueba:

- Si el resultado es correcto → muestra "OK"
- Si hay error → muestra "ERROR"

Esto dentro del código, cuando se ejecuta en la terminal, "make test", a continuación, el código del testbench:

[Ver código del testbench](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/DepuracionModulos/src/Emisor/sim/top_tb.sv)

Capturas de pantalla de la simulación correcta del código:

<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/main/doc/imagenes/Captura%20de%20pantalla%202026-04-09%20221248.png" width="700">

<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/main/doc/imagenes/Captura%20de%20pantalla%202026-04-09%20221305.png" width="700">

---

## Sumulación de Ondas:

Las formas de onda obtenidas fueron por medio de la función GTKWave con "make wv" en la terminal , que permite visualizar el comportamiento temporal de un sistema. A través de estas simulaciones se puede observar cómo evolucionan las señales internas del módulo "top" en función de las entradas "data_in" y "BitError".

### Validación:

Las ondas permiten verificar visualmente que:

- El codificador Hamming genera correctamente los bits de paridad.
- La inserción de errores altera únicamente un bit específico.
- No se producen alteraciones adicionales en la transmisión.
- El sistema responde correctamente a todos los valores de entrada.

Captura de pantalla de la simulación de ondas del código:

<a href="https://raw.githubusercontent.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/main/doc/imagenes/Captura%20de%20pantalla%202026-04-09%20223112.png">
  <img src="https://raw.githubusercontent.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/main/doc/imagenes/Captura%20de%20pantalla%202026-04-09%20223112.png" width="700">
</a>

