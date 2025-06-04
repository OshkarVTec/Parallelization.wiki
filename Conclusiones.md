# ✅ Reflexiones finales

El presente proyecto demostró la viabilidad y eficiencia de aplicar técnicas de **procesamiento paralelo híbrido (MPI + OpenMP)** en un entorno distribuido local, utilizando computadoras de propósito general conectadas en red.

## 🎓 Aprendizajes clave

- La combinación de **paralelismo a nivel de procesos (MPI)** y **paralelismo a nivel de hilos (OpenMP)** permite **maximizar el uso de recursos físicos** y mejorar significativamente el rendimiento.
- La implementación de un **pipeline de transformación de imágenes** permitió probar múltiples patrones de acceso a memoria y procesamiento matemático con gran carga computacional.
- La optimización dinámica del número de hilos con `find_optimal_threads()` mejoró la adaptabilidad de la solución a cada nodo.
- Distribución de tareas eficiente: El uso de MPI para distribuir archivos entre nodos, combinado con OpenMP para paralelizar el procesamiento de cada imagen, demostró ser una arquitectura efectiva para sistemas distribuidos.
- Aprovechamiento del hardware: Logramos explotar el potencial de múltiples núcleos en cada equipo participante, reduciendo significativamente el tiempo de ejecución comparado con una solución secuencial.
- Sincronización y NFS: El uso de un sistema de archivos compartido como NFS facilitó la centralización de insumos y resultados, pero también introdujo ligeros cuellos de botella en acceso simultáneo.

## 🚀 Impacto del paralelismo

- Se procesaron más de **127 mil millones de píxeles** en menos de 20 minutos, superando los valores estimados de una instancia de AWS de tipo c5.xlarge.
- La eficiencia fue notablemente mayor gracias a la **alta frecuencia de reloj** y la disponibilidad de **CPU reales** por nodo.
- El clúster mostró una **buena escalabilidad horizontal**, manteniendo coherencia en tiempos de ejecución al distribuir la carga de trabajo.

## 🔐 Robustez y confiabilidad

- Tolerancia básica a errores: El sistema valida que cada archivo tenga formato .bmp, pero podría fortalecerse la detección de errores de lectura/escritura.
- Modularidad del código: Separar funciones de transformación en reto_librerias.h permitió mantener claridad, modularidad y escalabilidad en el código fuente.

## 🧠 Lecciones técnicas

- El tráfico "interesante" activa la ejecución distribuida: Sin carga definida, el sistema permanece pasivo. Esto es crucial al diseñar entornos que operan por demanda, como lo hace mpiexec.
- Los benchmarks dependen del entorno: La velocidad de red, la capacidad de disco, la RAM disponible y la carga del sistema anfitrión pueden alterar sustancialmente las métricas obtenidas.

## ⚖️ Costos y escalabilidad

- A pesar de su gran rendimiento, la solución **no es escalable sin inversión en hardware** y tiene un **consumo energético considerable**.
- En contextos donde la **seguridad de datos**, **autonomía local** o la **disponibilidad sin conexión** son cruciales, esta solución puede competir con nubes comerciales.

## 📌 Recomendaciones para futuras versiones

- Incluir una **interfaz más robusta y multiplataforma** para facilitar el uso sin necesidad de terminal.
- Automatizar la recolección y consolidación de métricas de todos los nodos.
- Expandir a una arquitectura heterogénea con GPUs y nodos en la nube para pruebas comparativas avanzadas.
- Balanceo de carga dinámico: Incluir una fase que detecte cuellos de botella y redistribuya tareas en tiempo real entre nodos.
- Monitoreo centralizado: Implementar métricas en vivo accesibles desde una interfaz web o panel de control central.
- Compatibilidad con otros formatos: Extender soporte a otros tipos de imagen como PNG o JPEG mediante librerías externas como libpng o libjpeg.

## 🌐 Impacto del proyecto

- Esta práctica consolidó la comprensión de conceptos clave en redes, sistemas distribuidos y computación paralela, incluyendo:
- Montaje de una red de VMs con NFS y SSH
- Programación con MPI y OpenMP
- Benchmarking con métricas como MIPS
- Desarrollo de interfaces gráficas con PyQt para interacción visual
- El proyecto simula un entorno real de granja de procesamiento, común en industrias como análisis de imágenes médicas, inteligencia artificial, procesamiento de video y simulación científica.

## 🔚 Conclusiones

- Se demostró que el uso combinado de **MPI y OpenMP** permite un procesamiento distribuido eficaz.
- La carga se reparte adecuadamente entre nodos, y el sistema escoge automáticamente el mejor número de hilos.
- La **interfaz gráfica PyQt6** simplifica la ejecución del sistema para usuarios no técnicos.
- El uso de NFS y SSH entre máquinas garantiza que el sistema funcione como una granja real.
- El código es portable y puede escalar a más nodos o utilizar GPUs.
- La automatización de métricas y logs permite evaluar el rendimiento sin intervención manual.

## 🧠 Reflexión final

Este reto permitió integrar conceptos clave de redes, sistemas distribuidos, computación paralela, procesamiento de imágenes y diseño de interfaces en un entorno práctico. Más allá del código, se desarrollaron habilidades de coordinación, documentación, validación experimental y comunicación técnica.

💡 **Recomendación futura**: Agregar procesamiento en GPU (CUDA u OpenCL) para comparar contra CPU + OpenMP.

[← Resultados](Resultados) | →
