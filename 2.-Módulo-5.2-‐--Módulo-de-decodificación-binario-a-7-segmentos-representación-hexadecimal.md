## Descripción:
> Este módulo implementa un decodificador que sea capaz de tomar una cadena de 4 bits que representan números del 0 al 15 en sistema hexadecimal y representarla visualmente en un display de 7 segmentos. Utilizando lógica combinacional programada en la FPGA Nano Tang 9k como plataforma de desarrollo y con su respectivo montaje en placa de pruebas.

## Objetivo:
> Generar un código HVL para la FPGA Nano Tang 9k que decodifique un número binario de 4 bits para que un 7 segmentos pueda mostrar en formato hexadecimal estos números.

## Diagrama de bloques:
<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/01202a8879cf267496c8dca74f109e4634d11f1c/doc/imagenes/DiagramBloque%20MODBINHEX%207SEG.png" width="700">

## Tabla 1. Tabla de verdad para codificador Binario a 7segmentos en hexadecimal "CátodoComún"

| Hex | Ain | Bin | Cin | Din | A0 | B0 | C0 | D0 | E0 | F0 | G0 | Visualización |
|-----|-----|-----|-----|-----|----|----|----|----|----|----|----|---------------|
| 0   | 0   | 0   | 0   | 0   | 1  | 1  | 1  | 1  | 1  | 1  | 0  | 0             |
| 1   | 0   | 0   | 0   | 1   | 0  | 1  | 1  | 0  | 0  | 0  | 0  | 1             |
| 2   | 0   | 0   | 1   | 0   | 1  | 1  | 0  | 1  | 1  | 0  | 1  | 2             |
| 3   | 0   | 0   | 1   | 1   | 1  | 1  | 1  | 1  | 0  | 0  | 1  | 3             |
| 4   | 0   | 1   | 0   | 0   | 0  | 1  | 1  | 0  | 0  | 1  | 1  | 4             |
| 5   | 0   | 1   | 0   | 1   | 1  | 0  | 1  | 1  | 0  | 1  | 1  | 5             |
| 6   | 0   | 1   | 1   | 0   | 1  | 0  | 1  | 1  | 1  | 1  | 1  | 6             |
| 7   | 0   | 1   | 1   | 1   | 1  | 1  | 1  | 0  | 0  | 0  | 0  | 7             |
| 8   | 1   | 0   | 0   | 0   | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 8             |
| 9   | 1   | 0   | 0   | 1   | 1  | 1  | 1  | 0  | 0  | 1  | 1  | 9             |
| A   | 1   | 0   | 1   | 0   | 1  | 1  | 1  | 0  | 1  | 1  | 1  | A             |
| B   | 1   | 0   | 1   | 1   | 0  | 0  | 1  | 1  | 1  | 1  | 1  | b             |
| C   | 1   | 1   | 0   | 0   | 1  | 0  | 0  | 1  | 1  | 1  | 0  | C             |
| D   | 1   | 1   | 0   | 1   | 0  | 1  | 1  | 1  | 1  | 0  | 1  | d             |
| E   | 1   | 1   | 1   | 0   | 1  | 0  | 0  | 1  | 1  | 1  | 1  | E             |
| F   | 1   | 1   | 1   | 1   | 1  | 0  | 0  | 0  | 1  | 1  | 1  | F             |


## Tabla de Mintérmino de cada segmento:
<img src="https://github.com/GabrielChavarria/proyecto1-dise-o-logico/blob/389b985b783b0c0cda906c391f93c720e68e03e6/imagenes/TablaMinterm7SEG.png" width="710">

## Simplificación – Mapas de Karnaugh:
> ### SEGMENTO A0
| Mapa K Segmento            |    A0    |         |        |         |
|----------------------------|----------|---------|--------|---------|
|                            |          |         |        |         |
|          AinBin\CinDin     | Cin'Din' | CinDin' | CinDin | CinDin' |
| Ain'Bin                    |    1     |    0    |    1   |    1    |
| AinBin'                    |    0     |    1    |    1   |    1    |
| AinBin                     |    1     |    0    |    1   |    1    |
| AinBin'                    |    1     |    1    |    0   |    1    |

> **A0 = CinBin+CinAin'+AinDin'+Bin'Din'+DinBinAin'+AinCin'Bin'**

>>**Simplificacion - Segmento A0**

>>>A0 = CinBin+CinAin'+AinDin'+Bin'Din'+DinBinAin'+AinCin'Bin'

>>Reordenar expresión

>>>A0 = BinCin+Ain'Cin+AinDin'+Bin'Din'+Ain'Bin'Din'+Ain'Bin'Cin'

>>Agrupar por Din'

>>>A0 = BinCin+Ain'Cin+Ain'BinDin+Din'(Ain+Bin')+AinBin'Cin'

>>Agrupar por Ain'

>>>A0 = Din'(Ain+Bin')+Ain'(Cin+BinDin)+BinCin+AinBin'Cin'

>>Solución

>>>A0 = Din'(Ain+Bin')+Ain'(Cin+BinDin)+BinCin+AinBin'Cin'


> ### SEGMENTO B0
| Mapa K Segmento            |    B0    |         |        |         |
|----------------------------|----------|---------|--------|---------|
|                            |          |         |        |         |
|          AinBin\CinDin     | Cin'Din' | CinDin' | CinDin | CinDin' |
| Ain'Bin                    |    1     |    1    |    1   |    1    |
| AinBin'                    |    1     |    0    |    1   |    0    |
| AinBin                     |    0     |    1    |    0   |    0    |
| AinBin'                    |    1     |    1    |    0   |    1    |

> **B0 = Ain'Bin'+Bin'Din'+AinDinCin'+Ain'CinDin+Ain'Cin'Din'**

>>**Simplificacion - Segmento B0**

>>>B0 = Ain'Bin'+Bin'Din'+AinDinCin'+Ain'CinDin+Ain'Cin'Din'

>> Agrupar por Ain' y por Bin':

>>>B0 = Bin'(Ain'+Din') + Ain'(CinDin + Cin'Din') + AinDinCin'

>>>Obs: Compuerta XNOR: (CinDin + Cin'Din')

>>Solución
>>>B0 = Bin'(Ain' + Din') + Ain'(Cin ⊙ Din) + Ain Din Cin'



> ### SEGMENTO C0
| Mapa K Segmento            |    C0    |         |        |         |
|----------------------------|----------|---------|--------|---------|
|                            |          |         |        |         |
|          AinBin\CinDin     | Cin'Din' | CinDin' | CinDin | CinDin' |
| Ain'Bin                    |    1     |    1    |    1   |    0    |
| AinBin'                    |    1     |    1    |    1   |    1    |
| AinBin                     |    0     |    1    |    0   |    0    |
| AinBin'                    |    1     |    1    |    1   |    1    |

> **C0 = AinBin'+Ain'Bin + Ain'Din + DinCin' + Ain'Cin'**

>>**Simplificacion - Segmento C0**

>>> Agrupar por Ain':

>>>Solución

>>> C0 = AinBin' + Ain'(Bin + Din + Cin') + DinCin'



> ### SEGMENTO D0
| Mapa K Segmento            |    D0    |         |        |         |
|----------------------------|----------|---------|--------|---------|
|                            |          |         |        |         |
|          AinBin\CinDin     | Cin'Din' | CinDin' | CinDin | CinDin' |
| Ain'Bin                    |    1     |    0    |    1   |    1    |
| AinBin'                    |    0     |    1    |    0   |    1    |
| AinBin                     |    1     |    1    |    0   |    1    |
| AinBin'                    |    1     |    0    |    1   |    0    |

> **D0 = Ain'Bin'Din' + BinCin'Din + BinCinDin' + Bin'CinDin + AinCin'Din'**

>>**Simplificacion - Segmento D0**

>>> Agrupar por Din' y por Din:

>>>Solución

>>> D0 = Din'(Ain'Bin' + BinCin + AinCin') + Din(BinCin' + Bin'Cin)



> ### SEGMENTO E0
| Mapa K Segmento            |    E0    |         |        |         |
|----------------------------|----------|---------|--------|---------|
|                            |          |         |        |         |
|          AinBin\CinDin     | Cin'Din' | CinDin' | CinDin | CinDin' |
| Ain'Bin                    |    1     |    0    |    0   |    1    |
| AinBin'                    |    0     |    0    |    0   |    1    |
| AinBin                     |    1     |    1    |    1   |    1    |
| AinBin'                    |    1     |    0    |    1   |    1    |

> **E0 = CinDin' + CinAin + AinBin + Din'Bin'**

>>**Simplificacion - Segmento E0**

>>> Agrupar por 

>>>Solución

>>> E0 = Din'(Bin'+Cin) + Ain(Cin + Bin) 



> ### SEGMENTO F0
| Mapa K Segmento            |    E0    |         |        |         |
|----------------------------|----------|---------|--------|---------|
|                            |          |         |        |         |
|          AinBin\CinDin     | Cin'Din' | CinDin' | CinDin | CinDin' |
| Ain'Bin                    |    1     |    0    |    0   |    0    |
| AinBin'                    |    1     |    1    |    0   |    1    |
| AinBin                     |    1     |    0    |    1   |    1    |
| AinBin'                    |    1     |    1    |    1   |    1    |

> **F0 = AinCin + AinBin' + BinDin' + Cin'Din' + Ain'BinCin'**

>>**Simplificacion - Segmento F0**

>>> Agrupar por Ain y Din'

>>>Solución

>>> F0 = Ain(Cin + Bin') + Din'(Bin + Cin') + Ain'BinCin' 




> ### SEGMENTO G0
| Mapa K Segmento            |    G0    |         |        |         |
|----------------------------|----------|---------|--------|---------|
|                            |          |         |        |         |
|          AinBin\CinDin     | Cin'Din' | CinDin' | CinDin | CinDin' |
| Ain'Bin                    |    0     |    0    |    1   |    1    |
| AinBin'                    |    1     |    1    |    0   |    1    |
| AinBin                     |    0     |    1    |    1   |    1    |
| AinBin'                    |    1     |    1    |    1   |    1    |

> **G0 = AinDin + AinBin' + CinBin' + CinDin' + Ain'BinCin'**

>>**Simplificacion - Segmento G0**

>>> Agrupar por Ain y Cin

>>>Solución

>>> G0 = Ain(Din + Bin') + Cin(Bin' + Din') + Ain'BinCin'

## Circuito lógico del codificador binario a 7 segmentos:
<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/2b67b0d89464db074e364965a549854039df6238/doc/imagenes/Circuito_ModDeco7SegHex.jpg" width="700">


>Observación Ampliada -> Click Derecho -> Abrir en otra pestaña

## Configuración de pines - FPGA Nano Tanq 9k:
<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/708d99ca6e9fc8ee8955e89aec61a08c85fd805c/doc/imagenes/M%C3%B3dulo%20de%20codificaci%C3%B3n%20binario%20a%207%20segmentos%20con%20visualizaci%C3%B3n%20hexadecimal.png" width="700">

> Observación: **Restricción** de corriente de salida de la **FPGA Nano Tanq 9k set 8mA max** utilizar


> salidas multiplexadas mediante transistores en caso de utilizar más de 1 módulo de 7 segmentos.

## Programación VHVL del decodificador:
[Lógica Módulo 5.2 DecoBinHexSevSeg](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/8645a96cb2ff6432892c918bdf842ca53cf58278/src/modulos/5_3sevenseg/src/design/top.sv)


## Generación y pruebas Testbench:
[Testbench Módulo 5.2 DecoBinHexSevSeg](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/8645a96cb2ff6432892c918bdf842ca53cf58278/src/modulos/5_3sevenseg/src/sim/top_tb.sv)


## Encapsulamiento:
<img src="https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/blob/01202a8879cf267496c8dca74f109e4634d11f1c/doc/imagenes/DiagramBloque%20MODBINHEX%207SEG.png" width="700">

[Código Fuente del Módulo 5.2 DecoBinHexSevSeg](https://github.com/Andy2335/Py01_DisLog_EmisorReceptorHamming/tree/333e063efae194f406628bffed080a535b8ad02e/src/modulos)





