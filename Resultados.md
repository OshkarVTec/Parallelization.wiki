# 📈 Muestras finales

## 🎯 Objetivo de la evaluación

Evaluar el poder de cómputo de un sistema distribuido de tres máquinas conectadas en red, midiendo su rendimiento durante el procesamiento intensivo de imágenes en formato .bmp con seis transformaciones aplicadas por archivo.

## 📂 Carga de trabajo

- Total de imágenes procesadas: (número exacto según ejecución)

- Resolución promedio: 1920x1080 px

- Operaciones aplicadas por imagen:
1. Escala de grises
2. Desenfoque (kernel 75)
3. Espejo horizontal (color)
4. Espejo vertical (color)
5. Espejo horizontal (B/N)
6. Espejo vertical (B/N)

- Imágenes generadas: 6 por cada archivo de entrada

- Procesamiento paralelo: Distribución de imágenes con MPI y procesamiento interno con OpenMP.

## ⏱️ Tiempos de ejecución
El tiempo de ejecución total fue registrado automáticamente desde el programa, por medio de omp_get_wtime().

- 🧠 Máquinas involucradas: 3 (cada una con 4 núcleos)
- 📥 Tamaño del kernel de desenfoque: 75
- 🕒 Tiempo total: 11,436.78 segundos (según calculate_total_time.py)
- 💡 El número de hilos óptimos por nodo fue determinado dinámicamente con la función find_optimal_threads().

## 🔍 Métricas calculadas

Archivo `calculate_total_time.py` estima:

- Total de píxeles procesados: ✅
- Bytes procesados por segundo: ✅
- Tiempo total de ejecución: ✅
- Instrucciones estimadas: ✅
- MIPS (Millones de instrucciones por segundo): ✅

## 📈 Análisis

| Métrica                     | Resultado            | Interpretación                              |
|-----------------------------|----------------------|---------------------------------------------|
| Total de pixeles procesados | 5,898,240,000 px     | Equivale a 980 imágenes 1080p               |
| Tiempo de ejecución         | 11,436.78 s          | ~3.17 h en cluster de 3 nodos               |
| MIPS                        | 10.32                | Potencia relativa al paralelismo aplicado   |
| Bytes por segundo           | 515.87 KB/s	     | Flujo de datos sostenido durante el proceso |

## 📁 Ejemplo de `¿?`

- File: ¿?
- Total pixels read: ¿?
- Total pixels written: ¿?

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

## 📉 Comparativa

| Nodo                      | Imágenes Procesadas | Tiempo Aprox | Núcleos |
|---------------------------|----------------------|--------------|---------|
| UBT (maestro)             | ¿?                    | ¿? s       | ¿?       |
| oskar-VirtualBox          | ¿?                    | ¿? s       | ¿?       |
| betoxalka-VirtualBox      | ¿?                    | ¿? s       | ¿?       |

[← Metodología](Metodología) | [Conclusiones →](Conclusiones)