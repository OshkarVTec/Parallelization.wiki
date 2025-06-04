# 🎯 Descripción del problema

El proyecto tiene como propósito construir una **granja de computadoras** capaz de realizar procesamiento masivo de imágenes en paralelo. Está inspirado en la necesidad empresarial de alternativas locales a soluciones de cómputo en la nube como AWS, priorizando un mejor **costo-beneficio** y menor dependencia externa.

Las empresas emergentes requieren procesamiento de imágenes (como visión artificial, análisis satelital o digitalización) sin los costos elevados de soluciones empresariales. Este sistema muestra cómo 3 computadoras interconectadas pueden simular una arquitectura de procesamiento distribuido y obtener un rendimiento comparable a soluciones cloud.

## ⌛ Antecedentes

Actualmente, se requiere de sistemas de almacenamiento y procesamiento de información que sean confiables, donde la razón costo beneficio, permita a las empresas mantenerse a la vanguardia sin problemas en operación y costo. Esto ha permitido el surgimiento de varias empresas a nivel mundial que ofrecen sus servicios de almacenamiento y procesamiento, siendo la de mayor preponderancia en el mercado, AWS. Sin embargo, para ciertas necesidades de empresas que comienzan operaciones o que sus necesidades no requieren del estado del arte en las características de los servicios básicos ofrecidos, se recomienda hacer uso de recursos locales de cómputo.

Por este motivo, se plantea este reto donde se debe diseñar un sistema distribuido constituido por tres computadoras, capaz de procesar y almacenar información. Una de las tres computadoras es definida como el Master, mientras las otras dos son esclavos. Se define una carpeta compartida de la que se obtienen archivos de imagen en formato bmp y son procesadas en paralelo por los tres equipos que conforman el sistema distribuido. El sistema distribuido debe tener acciones a seguir en caso de que uno o dos de los esclavos fallen y repartir el trabajo entre los equipos que responden al llamado del Master.

## 🎯 Objetivo General

Desarrollar un sistema distribuido basado en **Ubuntu + MPI + OpenMP** capaz de:
- Procesar más de 600 imágenes grandes (>3000 px)
- Ejecutar 6 transformaciones por imagen
- Aprovechar la capacidad de cómputo de múltiples equipos

## 🎯 Objetivos específicos

- Configurar una granja de computadoras (cluster pequeño) conectadas por red local.
- Implementar una solución que permita ejecutar procesos en paralelo entre diferentes equipos.
- Aplicar transformaciones visuales a las imágenes: escala de grises, desenfoque, espejado horizontal y vertical, en color y blanco y negro.
- Medir el rendimiento del sistema en base a métricas como:
- Tiempo de ejecución
- MIPS (Millions of Instructions Per Second)
- Cantidad de píxeles procesados
- Integrar una interfaz gráfica que permita la ejecución sencilla del procesamiento por parte del usuario.

## 🧰 Sistema a generar

En el contexto de sistemas distribuidos y redes locales, uno de los desafíos más comunes es aprovechar de forma eficiente el poder de cómputo conjunto de múltiples equipos interconectados. Procesar imágenes de gran tamaño o grandes volúmenes de imágenes en un solo equipo puede volverse lento o inviable, especialmente si se requieren transformaciones intensivas como desenfoque, conversión a escala de grises o efectos de espejo.

Este proyecto busca demostrar la capacidad de procesamiento paralelo de una red de tres computadoras que trabajan de manera cooperativa para realizar estas tareas de procesamiento de imágenes utilizando modelos híbridos de paralelización al compartir recursos mediante NFS y ejecutar las tareas de manera simultanea mediante MPI + OpenMP:

- Distribución entre equipos (MPI)
- Paralelismo a nivel de CPU en cada nodo (OpenMP)

Este sistema permite aplicar transformaciones a imágenes BMP usando técnicas de procesamiento paralelo en clúster. Las imágenes son:

- Convertidas a escala de grises
- Difuminadas (blur) con un tamaño de kernel definido
- Espejadas vertical y horizontalmente en color y blanco y negro

Todo el proceso es controlado desde una GUI (interfaz gráfica) sencilla desarrollada en Python (PyQt6), y ejecutado de manera paralela mediante `mpiexec`.

Procesar múltiples imágenes o aplicar efectos de post-procesamiento sobre archivos gráficos puede representar una carga alta para sistemas tradicionales. En lugar de depender exclusivamente de una computadora potente, proponemos una solución escalable y modular. Aprovechamos estos tres equipos de cómputo tipo "gamer", configurados como nodos de un pequeño cluster paralelo, lo que reduce costos y permite escalar fácilmente el procesamiento.

### ⚙️ Infraestructura Simulada

- **3 equipos virtuales** conectados mediante red Host-Only (emulando red local)
- Comunicación mediante protocolo SSH y carpetas compartidas usando NFS
- Paralelización distribuida controlada mediante archivo `machinefile`

> _"mpirun -np 3 -f machinefile ./reto ./img 75"_

## 🔧 Supuestos de la solución

- Todos los equipos corren el mismo sistema operativo (Ubuntu 22.04 LTS).
- Las imágenes a procesar se encuentran en una carpeta compartida montada por NFS.
- La comunicación entre equipos se realiza a través de SSH sin contraseña.
- Se utiliza MPICH/OpenMPI para la distribución entre nodos.
- Se utiliza OpenMP para acelerar los cálculos en cada nodo.
- El sistema soporta imágenes sin compresión en formato BMP 24 bits.

## 📷 Muestras de procesamiento de imágenes

Se espera que, tras el procesamiento, por cada imagen BMP en la carpeta de entrada se generen 6 archivos de salida, correspondientes a cada transformación aplicada:

- Imagen en escala de grises
- Imagen desenfocada (blur con kernel)
- Imagen espejada horizontal
- Imagen espejada vertical
- Imagen espejada horizontal en blanco y negro
- Imagen espejada vertical en blanco y negro

## 🎛️ Herramientas

- Lenguaje C: núcleo de procesamiento
- MPI (MPICH): distribución entre nodos
- OpenMP: paralelismo en hilos por nodo
- PyQt6: interfaz para ejecución y control
- Ubuntu + VirtualBox + NFS: entorno distribuido

[← Home](Home) | [Metodología →](Metodología)
