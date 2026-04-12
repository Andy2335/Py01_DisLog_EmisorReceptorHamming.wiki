# Mejora al sistema actual
> El sistema actual permite el envio y recepción de bloques de 7bits que implementan el algoritmo Hamming (7,4) en donde 4bits son información del mensaje y 3bits adicionales que se encargan de verificarlo. En donde solo se tiene la capacidad de detectar si hay 1 error y en qué bit está ubicado para ser corregido. Su deficiencia está en los casos en dónde hay más de 1bit erroneo. Como solución a esto se implementa el algoritmo de Hamming extendido (8,4) el cual agrega un bit de paridad global con este cambio ahora es capaz de corregir 1bit erroneo de manera confiable ó detectar si hay 2 bits erroneos.

![HammingExt](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/2794e4b522de494d63614a044a0176fbb70596f2/doc/imagenes/M%C3%B3dulo%20Hamming%20Extendido.png)

# Implementación Algoritmo Hamming Extendido (8,4)
> El Algoritmo Hamming Extendido...

![alt](url)

## Módulo de codificación Hamming - Emisor
> ### Paso 1: Implementar codificación Hamming (7, 4) "Normal"
> ### Paso 2: Calcular bit de paridad global "Bit 8"
> ### Paso 3: Simular la transmisión - "Errores"

## Módulo de decodificación Hamming - Receptor
> ### Paso 1: Calcular el síndrome de los datos recibidos
> ### Paso 2: Calcular bit paridad global de los datos recibidos
> ### Paso 3: Verificar la transmisión - Resultados posibles









