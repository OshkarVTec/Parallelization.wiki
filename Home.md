# Granja de Computadoras: Procesamiento de Imágenes en Paralelo usando MPI y OpenMP

## ❓ Descripción general del proyecto

Este proyecto presenta una solución distribuida para el procesamiento masivo de imágenes BMP, utilizando tecnologías de paralelización híbrida basadas en **MPI** (Message Passing Interface) para distribución entre nodos y **OpenMP** (Open Multi-Processing) para procesamiento multithread dentro de cada nodo. Diseñada para ejecutarse en una granja de computadoras conectadas en red local.

El procesamiento se realiza sobre imágenes en formato BMP (bitmap), aplicando transformaciones como:

- Escala de grises
- Espejado horizontal y vertical (a color y en blanco y negro)
- Desenfoque (blur) con kernel configurable

## 🎯 Objetivo general

Diseñar e implementar un sistema distribuido de tres computadoras interconectadas mediante NFS y MPICH2 para procesar 600 imágenes de gran formato utilizando paralelización con OpenMP.

## 🧩 Herramientas Utilizadas

| Herramienta / Tecnología  | Función Principal                                |
|---------------------------|--------------------------------------------------|
| Ubuntu 22.04 LTS          | Sistema operativo de las máquinas virtuales      |
| VirtualBox                | Entorno de virtualización de las VMs             |
| OpenMPI / MPICH           | Paralelización entre equipos (procesos MPI)      |
| OpenMP                    | Paralelización dentro de cada equipo (hilos CPU) |
| C / C++                   | Lenguaje del procesamiento de imágenes           |
| Python + QtDesigner       | Interfaz gráfica del sistema                     |
| NFS	                    | Compartición de archivos en red                  |
| SSH	                    | Comunicación segura entre nodos                  |
| PyQt6                     | Interfaz gráfica                                 |
| MIPS, Bytes /s            | Métricas de rendimiento                          |
| GitHub Pages / Wiki       | Documentación del proyecto                       |

## 🗄️ Estructura del proyecto

El proyecto está estructurado en los siguientes componentes:
- reto_librerias.h: Funciones para efectos en imágenes BMP
- reto.c: Código principal que ejecuta la carga paralela
- machinefile: Archivo de nodos para ejecución distribuida
- parallelization_ui.py / parallelization_main.py: Interfaz gráfica del sistema
- calculate_total_time.py: Cálculo de métricas como MIPS, pixeles procesados, etc.
- Carpeta /img: Imágenes de entrada para el procesamiento
- Carpeta /out: Resultados de las imágenes transformadas

## 🧪 Resultados Esperados

- Aceleración de procesamiento gracias al uso de 3 computadoras
- Carga equilibrada entre los nodos gracias a MPI y el archivo machinefile
- Interfaz gráfica funcional para usuarios no técnicos
- Reportes automáticos del rendimiento (pixeles, tiempo, MIPS)

## 📁 Índice

- 📌 [Descripción del proyecto](Descripción)
- ⚙️ [Metodología](Metodología)
- 📊 [Resultados y análisis](Resultados)
- ✅ [Conclusiones y aprendizajes](Conclusiones)

**Repositorio del Código:**  
[🔗 GitHub Parallelization Project](https://github.com/tu-usuario/parallelization)

←  | [Descripción →](Descripción)
