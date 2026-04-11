# Oscilador con Inversores (74LS04)

## Descripción

En esta práctica se utilizó el integrado **74LS04** (Se compone de 6 compuertas NOT) para construir osciladores en anillo con diferentes números de inversores.

### Objetivo del Oscilador:
- Medir la frecuencia de oscilación  
- Calcular el retardo de propagación  
- Analizar el efecto dependiendo del número de inversores  
- Comparar mediciones dependiendo del tamaño del cableado  

---

## Diagrama del Circuito Integrado (74LS04)

 <img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/main/doc/imagenes/Compuertas%20NOT.png" width="700">

---

## Oscilador con 5 inversores:

Para realizar el oscilador con 5 compuertas NOT, se tuvieron que realizar la conexión entre las distintas compuertas, cuidando siempre el pin GND y el VCC. Para este caso se realizaron las siguientes conexiones:

## Conexión entre las 5 compuertas en anillo:

| Desde (salida)| Hacia (entrada)|
|---------------|----------------|
| 2             |3
| 4             |5
| 6             |9
| 8             |11
| 10            |1

## Circuito armado:

 <img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/main/doc/imagenes/CIRCUITO%201%20(5).jpg" width="700">

## Cálculo para 5 inversores

Se midió una frecuencia de:

```math
f = 12,88\ \text{MHz}
```

Por lo tanto, el período es:

```math
T = \frac{1}{f} = \frac{1}{12,88\ \text{MHz}} \approx 77,6\ \text{ns}
```

Para un oscilador en anillo:

```math
T = 2N t_p
```

Despejando:

```math
t_p = \frac{T}{2N}
```

Como se utilizan 5 inversores:

```math
N = 5
```

Sustituyendo:

```math
t_p = \frac{77,6\ \text{ns}}{2(5)} = \frac{77,6\ \text{ns}}{10} \approx 7,76\ \text{ns}
```

## Imagen del osciloscopio

 <img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/main/doc/imagenes/OSCILOSCOPIO%20(5).png" width="700">

## Conclusión

El oscilador de 5 inversores generó una señal periódica, cuya frecuencia depende del retardo de propagación de las compuertas. Se obtuvo un retardo aproximado de 7,76 ns, confirmando que al aumentar el número de inversores, disminuye la frecuencia debido al mayor tiempo de propagación entre estas.


---

## Oscilador con 3 inversores:

Para realizar el oscilador con 3 compuertas NOT, se tuvieron que realizar la conexión entre las distintas compuertas, cuidando siempre el pin GND y el VCC. Para este caso se realizaron las siguientes conexiones:

## Conexión entre las 3 compuertas en anillo:

| Desde (salida)| Hacia (entrada)|
|---------------|----------------|
| 2             |3
| 4             |5
| 6             |1


## *Circuito armado

 <img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/main/doc/imagenes/CIRCUITO%203%20-%201M.jpg" width="700">

## Cálculo para 3 inversores

Se midió una frecuencia de:

```math
f = 38,8\ \text{MHz}
```

Por lo tanto, el período es:

```math
T = \frac{1}{f} = \frac{1}{38,8\ \text{MHz}} \approx 25,8\ \text{ns}
```

Para un oscilador en anillo:

```math
T = 2N t_p
```

Despejando:

```math
t_p = \frac{T}{2N}
```

Como se utilizan 3 inversores:

```math
N = 3
```

Sustituyendo:

```math
t_p = \frac{25.8\ \text{ns}}{2(3)} = \frac{25.8\ \text{ns}}{6} \approx 4.3\ \text{ns}
```

## Imagen del osciloscopio

 <img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/main/doc/imagenes/OSCILOSCOPIO%20(3).png" width="700">

## Conclusión

El oscilador de 3 inversores presentó una mayor frecuencia debido al menor número de compuertas en el circuito. Se obtuvo un retardo de propagación aproximado de 4.3 ns, confirmando que al disminuir la cantidad de inversores, aumenta la frecuencia de oscilación.
---

## Oscilador con 3 inversores (Con cable de 1m):

Para realizar este caso, las conexiones fueron las mismas, tanto de entrada como de salida, del oscilador de 3 inversores normal, la diferencia en este caso es que para unir el pin 6 con el 1 se utilizó un cable de 1m en comparación de antes que se había utilizado un jumper normal.

## Conexión entre las 3 compuertas en anillo:

| Desde (salida)| Hacia (entrada)|
|---------------|----------------|
| 2             |3
| 4             |5
| 6             |1

## Circuito armado:

 <img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/main/doc/imagenes/CIRCUITO%203%20-%201M.jpg">

## Cálculo para 3 inversores (Con cable de 1m)

Se midió una frecuencia de:

```math
f = 35,5\ \text{MHz}
```

Por lo tanto, el período es:

```math
T = \frac{1}{f} = \frac{1}{35,5\ \text{MHz}} \approx 28,17\ \text{ns}
```

Para un oscilador en anillo:

```math
T = 2N t_p
```

Despejando:

```math
t_p = \frac{T}{2N}
```

Como se utilizan 3 inversores:

```math
N = 3
```

Sustituyendo:

```math
t_p = \frac{28,17\ \text{ns}}{2(3)} = \frac{28,17\ \text{ns}}{6} \approx 4,7\ \text{ns}
```

## Imagen del osciloscopio

 <img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/main/doc/imagenes/OSCILOSCOPIO%20(3)%201M.png" width="700">

## Conclusión

El uso de un cable largo de 1 m provocó una disminución en la frecuencia de oscilación y un ligero aumento en el retardo de propagación. Esto se debe a los efectos parásitos del cable, como la capacitancia e inductancia, que afectan el comportamiento del circuito.
---

## Oscilador con 1 inversor (Con y sin capacitor de 0.01μF):

Para realizar este caso se utilizó una sola compuerta, conectando la salida directamente a la entrada. Esta configuración no genera una oscilación como en el caso de los anillos anteriores, sino que coloca al inversor en su región de transición entre los niveles lógicos alto y bajo. El capacitor se agrega para disminuir el ruido y la inestabilidad.

## Conexión entre la compuerta en anillo:

| Desde (salida)| Hacia (entrada)|
|---------------|----------------|
| 2             |1


## Circuito armado:

 <img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/main/doc/imagenes/CIRCUITO%20(1).jpg" width="700">

## Análisis para 1 inversor

Al conectar la salida del inversor directamente con su entrada, el circuito entra en una condición inestable, ya que el inversor no puede definir si debe estar en estado lógico alto o bajo. Entonces, el sistema se establece en un punto intermedio  que corresponde al umbral de conmutación, que en el caso del 74LS04 se encuentra aproximadamente entre 1.2 V y 1.5 V. Experimentalmente se observó un valor cercano a 1.36 V.

Debido a que este punto es altamente sensible, pequeñas perturbaciones y ruido generan oscilaciones de baja amplitud y alta frecuencia. Para estabilizar la señal, se conecta un capacitor de 0.01 µF entre el nodo y tierra, lo que permite filtrar el ruido y obtener un voltaje más constante. 


## Imagen del osciloscopio

 <img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/main/doc/imagenes/OSCILOSCOPIO%20(1)%20SIN%20C.png" width="700">

## Conclusión

El inversor por si solo no genera oscilación, sino que se establece en un voltaje cercano al umbral. La señal es inestable debido al ruido, pero al agregar el capacitor se logra estabilizar, demostrando el comportamiento del inversor en su región de transición.
