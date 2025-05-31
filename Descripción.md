# 🎯 Detalles del reto

## Antecedentes

Actualmente, se requiere de sistemas de almacenamiento y procesamiento de información que sean confiables, donde la razón costo beneficio, permita a las empresas mantenerse a la vanguardia sin problemas en operación y costo. Esto ha permitido el surgimiento de varias empresas a nivel mundial que ofrecen sus servicios de almacenamiento y procesamiento, siendo la de mayor preponderancia en el mercado, AWS. Sin embargo, para ciertas necesidades de empresas que comienzan operaciones o que sus necesidades no requieren del estado del arte en las características de los servicios básicos ofrecidos, se recomienda hacer uso de recursos locales de cómputo

## Sistema a generar

Este sistema permite aplicar transformaciones a imágenes BMP usando técnicas de procesamiento paralelo en clúster. Las imágenes son:

- Convertidas a escala de grises
- Difuminadas (blur) con un tamaño de kernel definido
- Espejadas vertical y horizontalmente en color y blanco y negro

Todo el proceso es controlado desde una GUI (interfaz gráfica) sencilla desarrollada en Python (PyQt6), y ejecutado de manera paralela mediante `mpiexec`.

## 🎛️ Herramientas

- Lenguaje C: núcleo de procesamiento
- MPI (MPICH): distribución entre nodos
- OpenMP: paralelismo en hilos por nodo
- PyQt6: interfaz para ejecución y control
- Ubuntu + VirtualBox + NFS: entorno distribuido

[← Home](Home) | [Metodología →](Metodología)
