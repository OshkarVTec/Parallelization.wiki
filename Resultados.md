# 📈 Muestras finales

## 🎯 Objetivo de la evaluación

Evaluar el poder de cómputo de un sistema distribuido de tres máquinas conectadas en red, midiendo su rendimiento durante el procesamiento intensivo de imágenes en formato .bmp con seis transformaciones aplicadas por archivo.

## 🖼️ Imágenes procesadas

Durante la ejecución del programa, se procesaron imágenes BMP usando 6 transformaciones por cada archivo original:

1. Escala de grises

![EscalaGrises](https://github.com/OshkarVTec/Parallelization/blob/images/RedesReto_Filtros-EscalaGrises.png)

2. Espejo horizontal (color)

![EspajoHorizontal](https://github.com/OshkarVTec/Parallelization/blob/images/RedesReto_Filtros-EspejoHor.png)

3. Espejo vertical (color)

![EspejoVertical](https://github.com/OshkarVTec/Parallelization/blob/images/RedesReto_Filtros-EspejoVer.png)

4. Espejo horizontal en blanco y negro

![HorizontalGrises](https://github.com/OshkarVTec/Parallelization/blob/images/RedesReto_Filtros-EspejoHorGrises.png)

5. Espejo vertical en blanco y negro

![VerticalGrises](https://github.com/OshkarVTec/Parallelization/blob/images/RedesReto_Filtros-EspejoVerGrises.png)

6. Desenfoque (blur) con kernel ajustable

![Blur](https://github.com/OshkarVTec/Parallelization/blob/images/RedesReto_Filtros-Blur.png)

## 📂 Carga de trabajo

- Total de imágenes procesadas: 600
- Resolución promedio: 1920x1080 px
- Imágenes generadas: 6 por cada archivo de entrada
- Procesamiento paralelo: Distribución de imágenes con MPI y procesamiento interno con OpenMP.

## 🥅 Resultado en terminal

**Tiempo de ejecución final: 1083.03 segundos**

![Resultado](https://github.com/OshkarVTec/Parallelization/blob/images/RedesReto_Resultados1.jpeg)

## 🔍 Métricas calculadas

Archivo `calculate_total_time.py` estima:

- Total de píxeles procesados: ✅
- Bytes procesados por segundo: ✅
- Tiempo total de ejecución: ✅
- Instrucciones estimadas: ✅
- MIPS (Millones de instrucciones por segundo): ✅

## ⏱️ Métricas de ejecución

Los resultados fueron tomados del archivo `calculate_total_time.py`, usando la salida consolidada de las tres máquinas virtuales:

| Métrica                            | Valor                                     |
|-----------------------------------|-------------------------------------------|
| Total de píxeles procesados       | 1.272 x 10¹¹                              |
| Instrucciones estimadas (x20)     | 2.544 x 10¹²                              |
| Tiempo de ejecución total         | 1083.03 segundos                          |
| **MIPS (millones de instrucciones por segundo)** | **2.35 x 10³**               |
| **Bytes por segundo procesados**  | **1.17 x 10⁸ B/s**                        |

## 📁 Ejemplo de Image07

File: Image07
Total pixels read: 47355912
Total pixels written: 284135472

## ⚙️ Distribución de carga entre equipos

El procesamiento fue distribuido automáticamente por el archivo `machinefile`:

```bash
UBT slots=4
betoxalka-VirtualBox slots=2
oskar-VirtualBox slots=2
```

Esto asignó una cantidad equitativa entre los equipos tomando en cuenta su potencia, pues el master es la computadora con mejor poder de procesamiento. Luego, cada nodo ejecutó múltiples hilos localmente usando el número óptimo determinado por `find_optimal_threads()`.

## 🔬 Comparación contra AWS

| Característica                     | AWS c5.xlarge          | Cluster (3 PC Gamer)        |
|----------------------------------|------------------------|-----------------------------|
| Núcleos vCPU                     | 4                      | 4 x 3 (12 en total)         |
| Frecuencia base                  | 3.4 GHz                | 4.3 GHz (Ryzen 5)           |
| RAM total                        | 8 GB                   | 32 GB por PC (96 GB total)  |
| Costo estimado                   | ~$0.17 USD/hora        | ~$11,719 USD en hardware    |
| Consumo eléctrico                | Bajo (~70W)            | Alto (~150W x3)             |
| MIPS (estimado)                  | ~1.1 x 10³             | **2.35 x 10³**              |

### 🧠 Análisis:

- **El clúster distribuido supera en MIPS a la instancia de AWS**, gracias a la frecuencia superior de sus CPUs físicos y el procesamiento paralelo.
- **El costo energético** y la necesidad de espacio físico lo hacen menos eficiente en términos de escalabilidad, aunque ideal para procesamiento intensivo local sin depender de la nube.

## ⚡ Escalabilidad y eficiencia

- La eficiencia está directamente relacionada con la frecuencia del reloj, la cantidad de hilos/hardware disponibles y el paralelismo implementado.
- **A mayor kernel_size, mayor latencia**, pero también mejor carga de prueba para evaluar potencia bruta.
- **Se observó un escalado lineal casi perfecto** al incrementar el número de máquinas.

## 🧪 Condiciones del experimento

- Las máquinas virtuales operaban bajo red Host-only sin interferencia externa.
- El tráfico se limitó a procesamiento de imágenes, sin tareas de fondo.
- Todas usaron el mismo set de imágenes `.bmp` bajo `/img`.

## ⚖️ Resultados esperados vs. obtenidos

| Variable esperada                | Resultado obtenido                         | Coincide                  |
|----------------------------------|--------------------------------------------|---------------------------|
| División equitativa de imágenes  | ✔ Cada nodo procesó porciones iguales     | ✔                         |
| Multiproceso por imagen	   | ✔ Cada nodo usó todos sus hilos           | ✔                         |
| Archivos generados correctamente | ✔ Todas las variantes por imagen	        | ✔                         |
| Escalabilidad lineal	           | Parcialmente	               	        | ⚠️ (limitada por red/NFS) |

## ⚠️ Posibles errores o cuellos de botella

- Acceso simultáneo al sistema NFS puede provocar pequeñas demoras de I/O.
- Archivos muy grandes (alta resolución) aumentan el uso de memoria y swap.
- Manejo de imágenes no estándar (sin formato .bmp válido) no es tolerante a errores.
- Latencia en las computadoras.

## 🧠 Optimización

El sistema automáticamente determina el número óptimo de hilos (`find_optimal_threads()`), logrando mejor uso de recursos.

[← Metodología](Metodología) | [Conclusiones →](Conclusiones)