# 🧪 Funcionamiento

### 📂 Entradas

- Carpeta con imágenes `.bmp`
- Tamaño del kernel de desenfoque (entre 55 y 150)

### 📤 Salidas

- Imágenes transformadas en carpeta `./out/`
- Archivos `operations_count_rankX.txt` por cada nodo
- Métricas: tiempo total, instrucciones procesadas, MIPS

### 🔁 Flujo de operación

1. El usuario elige carpeta y kernel desde la interfaz.
2. El sistema calcula el número óptimo de hilos.
3. Se ejecuta: `mpiexec -n 3 ./reto ./img/ 75`
4. Cada nodo procesa un subconjunto de imágenes.
5. Los resultados se guardan automáticamente.
