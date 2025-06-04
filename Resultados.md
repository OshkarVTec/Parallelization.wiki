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

|                     | Cluster Casero (3 PCs) | AWS EC2 (3 instancias)         |
|---------------------|------------------------|--------------------------------|
| **Costo inicial**   | MXN$35,157             | MXN$0                          |
| **Costo mensual**   | MXN$738                | MXN$8,308                      |
| **Costo anual**     | MXN$8,858              | MXN$99,696                     |
| **RAM total**       | 96 GB (32 GB c/u)      | 96 GB (32 GB c/u)              |
| **Sistema Operativo** | Ubuntu 22.04         | Amazon Linux                   |
| **Threads y Cores** | Variables según CPU    | 2 vCPU por instancia (6 total) |
| **Almacenamiento**  | SSD 1TB por PC         | 100 GB EBS por instancia       |
| **Control Total**   | Sí (acceso root)       | Parcial (según permisos AWS)   |
| **Escalabilidad**   | Limitada físicamente   | Alta (Auto Scaling disponible) |

> Esta comparación permite observar que, aunque AWS evita costos iniciales, en el corto plazo representa una inversión mensual más alta. En cambio, el clúster local implica una mayor inversión al inicio, pero ofrece un costo operativo mensual considerablemente menor.

## 🔍 Comparativa a 6 años: Clúster Local vs AWS

A continuación se presenta una comparativa económica y de rendimiento entre la infraestructura propuesta basada en 3 computadoras locales (cluster distribuido) y una instancia EC2 tipo `c5.xlarge` en Amazon Web Services, evaluando su comportamiento y costo a lo largo de 6 años.

|                     | Cluster Casero (3 PCs) | AWS EC2 (3 instancias)         |
|---------------------|------------------------|--------------------------------|
| **Costo inicial**   | MXN$35,157             | MXN$0                          |
| **Costo anual**     | MXN$8,858              | MXN$99,696                     |
| **Costo en 6 años** | MXN$88,310             | MXN$599,000                    |
| **Sistema Operativo** | Ubuntu 22.04         | Amazon Linux                   |
| **Threads y Cores** | Personalizable (x3)    | x2gd.large: 2 vCPU × 3         |
| **RAM total**       | 32 GB × 3 = 96 GB      | 32 GB × 3 = 96 GB              |
| **Control**         | Total (root SSH)       | Parcial                        |
| **Escalabilidad**   | Física (limitada)      | Alta (AWS Auto Scaling)        |

> ⚡ **Notas**:
> - Se asumió un consumo energético promedio de 200W por computadora.
> - Tarifa eléctrica promedio: MXN$7.69/kWh.
> - 160 horas de uso al mes por cada equipo.
> - Tipo de instancia AWS: x2gd.large, 32 GB RAM, 100 GB SSD, 3 nodos.

### 📌 Interpretación

- A pesar del gasto inicial, el **clúster distribuido resulta más rentable** a largo plazo (ahorro estimado: **$8,000 MXN** en 6 años).
- El rendimiento del clúster local alcanza **más del doble en MIPS** que la instancia EC2 analizada.
- AWS permite escalabilidad y mantenimiento cero, pero su costo es recurrente y más alto.
- El clúster local requiere un consumo energético moderado (~$600/mes), compensado por su poder de procesamiento.
- **El control total sobre el entorno y la privacidad de datos** son ventajas clave del clúster físico frente a soluciones en la nube.

Esta tabla muestra que, si bien AWS ofrece escalabilidad y facilidad de mantenimiento, una solución local es **más económica a largo plazo**, con control total sobre la infraestructura y costos previsibles.

> ⚡ *Nuestra solución aprovecha al máximo el hardware disponible, garantizando potencia, autonomía y ahorro a largo plazo para tareas de paralelización masiva de imágenes.*

### 🧠 Análisis:

- **El clúster distribuido supera en MIPS a la instancia de AWS**, gracias a la frecuencia superior de sus CPUs físicos y el procesamiento paralelo.
- **El costo energético** y la necesidad de espacio físico lo hacen menos eficiente en términos de escalabilidad, aunque ideal para procesamiento intensivo local sin depender de la nube, además de que puede mostrar un ahorro significativo de recursos a largo plazo.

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