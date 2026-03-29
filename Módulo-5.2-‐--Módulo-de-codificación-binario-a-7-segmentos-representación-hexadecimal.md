## Objetivo:
> Generar un código HVL para la FPGA Nano Tang 9k que codifique un número binario de 4 bits para que un 7 segmentos pueda mostrar en formato hexadecimal estos números.

## Diagrama de bloques:
<img src="https://github.com/GabrielChavarria/proyecto1-dise-o-logico/blob/2be405659124470d08aeed41ba5f932c14d7e176/imagenes/DiagramaBloqueMod5_2_7SEG%20(2).png" width="700">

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

>>Agrupar por D'

>>>A0 = BinCin+Ain'Cin+Ain'BinDin+Din'(Ain+Bin')+AinBin'Cin'

>>Agrupar por A'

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

>> Agrupar por A' y por B':

>>>B0 = Bin'(Ain'+Din') + Ain'(CinDin + Cin'Din') + AinDinCin'

>>>Obs: Compuerta XNOR: (CinDin + Cin'Din')

>>Solución
>>>B0 = B'(A' + D') + A'(C ⊙ D) + A D C'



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

>>> Agrupar por A':

>>>Solución

>>> C0 = AB' + A'(B + D + C') + DC'


> ### SEGMENTO D0
| Mapa K Segmento            | D0 |    |    |    |
|----------------------------|----|----|----|----|
|           CinDin<br>AinBin | 00 | 01 | 11 | 10 |
| 00                         | 1  | 0  | 1  | 1  |
| 01                         | 0  | 1  | 0  | 1  |
| 11                         | 1  | 1  | 0  | 1  |
| 10                         | 1  | 0  | 1  | 0  |

> **D0 = AinCin'Din' + Bin'Cin'Din'+ BinCin'Din + Ain'Bin'Cin + BinCinDin' + Bin'CinDin**

> ### SEGMENTO E0
| Mapa K Segmento            | E0 |    |    |    |
|----------------------------|----|----|----|----|
|           CinDin<br>AinBin | 00 | 01 | 11 | 10 |
| 00                         | 1  | 0  | 0  | 1  |
| 01                         | 0  | 0  | 0  | 1  |
| 11                         | 1  | 1  | 1  | 1  |
| 10                         | 1  | 0  | 1  | 1  |

> **E0 = CinDin' + CinAin + AinBin + DinBin'**

> ### SEGMENTO F0
| Mapa K Segmento            | F0 |    |    |    |
|----------------------------|----|----|----|----|
|           CinDin<br>AinBin | 00 | 01 | 11 | 10 |
| 00                         | 1  | 0  | 0  | 0  |
| 01                         | 1  | 1  | 0  | 1  |
| 11                         | 1  | 0  | 1  | 1  |
| 10                         | 1  | 1  | 1  | 1  |

> **F0 = Cin'Din' + AinBin' + AinCin + Ain'BinCin' + Ain'BinDin'**

> ### SEGMENTO G0
| Mapa K Segmento            | G0 |    |    |    |
|----------------------------|----|----|----|----|
|           CinDin<br>AinBin | 00 | 01 | 11 | 10 |
| 00                         | 0  | 0  | 1  | 1  |
| 01                         | 1  | 1  | 0  | 1  |
| 11                         | 0  | 1  | 1  | 1  |
| 10                         | 1  | 1  | 1  | 1  |

> **G0 = AinBin' + CinDin' + AinDin + Ain'BinCin' + Ain'Bin'Cin**

## Simplificación – Propiedades del álgebra Booleana:



>**Simplificacion - Segmento B0**
>>B0 = Ain'Bin'+Bin'Din'+AinDinCin'+Ain'CinDin+Ain'Cin'Din'






>>C0 = AinBin'+Bin'Cin'+Bin'Din+Ain'Cin+Cin'Din

>>D0 = AinCin'Din' + Bin'Cin'Din'+ BinCin'Din + Ain'Bin'Cin + BinCinDin' + Bin'CinDin

>>E0 = CinDin' + CinAin + AinBin + DinBin'

>>F0 = Cin'Din' + AinBin' + AinCin + Ain'BinCin' + Ain'BinDin'

>>G0 = AinBin' + CinDin' + AinDin + Ain'BinCin' + Ain'Bin'Cin


## Circuito lógico del codificador binario a 7 segmentos:
## Programación VHVL del codificador:
## Generación y pruebas Testbench:
## Encapsulamiento:


> Uso del ejemplo SevenSeg del repositorio: https://github.com/FZumb4do/open_source_fpga_environment/.git



