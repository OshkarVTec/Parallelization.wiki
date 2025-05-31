# 🧪 Funcionamiento

Diseño del sistema distribuido:

1. Una máquina actúa como nodo maestro (NFS Server).
2. Dos máquinas esclavas acceden al recurso compartido.
3. Las tareas se dividen en fragmentos de imágenes, que son procesadas por cada nodo con OpenMP para lograr ejecución paralela.

Condiciones de operación:

- Red local activa (host-only adapter).
- Acceso sin contraseña por SSH.
- MPICH y OpenMP instalados correctamente.

## 📂 Entradas

- Carpeta con 600 imágenes `.bmp`
- Tamaño del kernel de desenfoque (entre 55 y 150)

## 📤 Salidas

- Imágenes transformadas (5 versiones procesadas de cada imagen grises, espejo, blur, etc.)en carpeta `./out/`
- Archivos `operations_count_rankX.txt` por cada nodo
- Métricas: tiempo total, instrucciones procesadas, MIPS

## 🔁 Flujo de operación

1. El usuario elige carpeta y kernel desde la interfaz.
2. El sistema calcula el número óptimo de hilos.
3. Se ejecuta: `mpiexec -n 3 ./reto ./img/ 75`
4. Cada nodo procesa un subconjunto de imágenes.
5. Los resultados se guardan automáticamente.

[← Descripción](Descripción) | [Resultados →](Resultados)
