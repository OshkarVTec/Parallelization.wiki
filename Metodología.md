# 🧪 Funcionamiento del Cluster de Procesamiento Paralelo

La solución fue diseñada bajo un enfoque de **procesamiento distribuido híbrido**, aprovechando tecnologías paralelas a nivel de clúster (MPI) y de procesador (OpenMP). Este diseño permite dividir el trabajo entre varias computadoras, y luego subdividir ese trabajo internamente en cada una de ellas.

## 🛠️ Tecnologías Utilizadas

| Herramienta         | Uso Principal                                     |
|---------------------|---------------------------------------------------|
| **Ubuntu 22.04 LTS** | Sistema operativo de todas las VMs               |
| **VirtualBox**       | Virtualización de entornos                       |
| **OpenMP**           | Paralelización multinúcleo en cada máquina       |
| **MPI (MPICH)**      | Comunicación entre máquinas                      |
| **NFS**              | Compartición de archivos entre nodos             |
| **Python + PyQt6**   | Interfaz gráfica para ejecución del programa     |
| **C (GCC)**          | Lógica principal de procesamiento de imágenes    |

## 📐 Diseño del Sistema

1. **Paralelización distribuida (MPI)**  
   Se divide la lista de imágenes entre todos los procesos definidos en `machinefile`, permitiendo que cada máquina procese un subconjunto distinto.

2. **Paralelización local (OpenMP)**  
   Cada proceso (por nodo) utiliza múltiples hilos para procesar su lote de imágenes. El número óptimo de hilos es determinado automáticamente por una rutina de benchmarking interna.

3. **Procesamiento de Imágenes**  
   Por cada imagen, se aplican 6 transformaciones:
   - Escala de grises
   - Desenfoque (blur)
   - Espejo horizontal (color)
   - Espejo vertical (color)
   - Espejo horizontal (escala de grises)
   - Espejo vertical (escala de grises)

## 🖥️ Interfaz Gráfica

Se desarrolló una GUI con PyQt6, la cual permite:

- Seleccionar carpeta de entrada
- Especificar tamaño de kernel
- Ejecutar el procesamiento vía botón con validaciones

## 🔄 Flujo de Ejecución

    A[Inicio] --> B[Lectura de argumentos (MPI Rank 0)]

    B --> C[Broadcast de parámetros (MPI)]

    C --> D[Distribución de imágenes entre procesos]

    D --> E[Procesamiento por hilo (OpenMP)]

    E --> F[Escritura de imágenes transformadas]

    F --> G[Registro de métricas locales]

    G --> H[Fin del proceso]

## 🔄 Proceso Detallado

La metodología seguida combina elementos de sistemas distribuidos, procesamiento en paralelo, y automatización de entornos virtuales. A continuación se detalla el flujo completo desde la configuración del entorno hasta la ejecución del procesamiento.

Diseño del sistema distribuido:

1. Una máquina actúa como nodo maestro (NFS Server).
2. Dos máquinas esclavas acceden al recurso compartido.
3. Las tareas se dividen en fragmentos de imágenes, que son procesadas por cada nodo con OpenMP para lograr ejecución paralela.

Condiciones de operación:

- Red local activa (host-only adapter).
- Acceso sin contraseña por SSH.
- MPICH y OpenMP instalados correctamente.
- Se utilizó un conjunto de imágenes de prueba (.bmp) en la carpeta de entrada.
- Todas las imágenes fueron leídas y transformadas por al menos uno de los nodos.
- La ejecución fue controlada desde un script que también guarda métricas de rendimiento.

## 🔧 1. Preparación del entorno de trabajo

### 🌐 Configuración de red local (Host-only)

Se utilizaron tres máquinas virtuales en VirtualBox, interconectadas por un adaptador de red solo-anfitrión, lo cual garantiza aislamiento de red y conectividad directa entre nodos.

- Asignación de direcciones IP estáticas usando netplan
- Rango: 192.168.133.0/24
- Comunicación validada por ping entre nodos

### 🗃️ Compartición de archivos con NFS

- El nodo maestro (Node 0) actuó como servidor NFS.
- Los nodos esclavos (Node 1 y Node 2) montaron /mirror como sistema de archivos compartido.
- Permisos configurados con: /mirror *(rw,sync,no_subtree_check,no_root_squash)

#### 👤 2. Configuración de usuario común mpiu1

Para asegurar consistencia de ejecución y acceso a los recursos compartidos:

- Se creó el usuario mpiu1 con el mismo UID/GID en todos los nodos.
- Su home directory se asignó como /mirror/mpiu1.
- SSH sin contraseña fue configurado desde el nodo maestro para automatizar ejecuciones remotas mediante MPI.

#### 📦 3. Instalación de herramientas clave

- MPI (MPICH) – Para distribución de procesos entre máquinas
- OpenMP – Para paralelismo de múltiples hilos dentro de cada máquina
- GCC / build-essential – Compilación de código fuente
- Qt Designer + PyQt6 – Interfaz gráfica de usuario (GUI) para lanzar procesamiento

## 📂 Entradas

- Carpeta con 600 imágenes `.bmp`
- Tamaño del kernel de desenfoque (entre 55 y 150)

## 📤 Salidas

- Imágenes transformadas (5 versiones procesadas de cada imagen grises, espejo, blur, etc.)en carpeta `./out/`
- Archivos `operations_count_rankX.txt` por cada nodo
- Métricas: tiempo total, instrucciones procesadas, MIPS

## 🔁 Flujo de ejecución del programa

1. El usuario selecciona una carpeta y el tamaño del kernel desde la interfaz.

2. El programa principal (reto.c) es ejecutado usando:

- mpirun -np 3 --hostfile machinefile ./reto <carpeta> <kernel>

3. El programa distribuye la carga de imágenes automáticamente entre nodos usando MPI:

- Nodo 0: envía la lista de archivos
- El sistema calcula el número óptimo de hilos.
- Cada nodo procesa en paralelo las imágenes asignadas (OpenMP)
- Se aplican 6 transformaciones por imagen (con nombre y salida únicos)
- Se escriben métricas en archivos operations_count_rankX.txt

5. Los resultados son almacenados en la carpeta ./out

## 📂 Organización de Carpetas

```bash
Parallelization/
├── reto.c                       # Archivo principal
├── reto_librerias.h            # Funciones para manipulación BMP
├── operations_count_rankX.txt  # Métricas por proceso
├── /img                        # Imágenes de entrada
├── /out                        # Imágenes procesadas
├── /mirror                     # Carpeta NFS compartida
├── parallelization_main.py     # Lógica de la interfaz
├── parallelization_ui.py       # Diseño UI (Qt Designer)
```

## 📜 Archivo machinefile
Este archivo define cómo se reparte la ejecución entre equipos:

UBT slots=4

betoxalka-VirtualBox slots=2

oskar-VirtualBox slots=2

Esto indica que cada el nodo principal (master) tiene más carga que los esclavos, logrando un equilibrio entre potencia y trabajo.

## 📎 Consideraciones Técnicas

- Todas las máquinas virtuales fueron configuradas en red "solo-anfitrión"
- Las IPs fueron asignadas manualmente vía netplan
- El usuario mpiu1 tiene acceso común vía NFS compartido
- Las imágenes BMP deben cumplir el estándar de 24 bits sin compresión

[← Descripción](Descripción) | [Resultados →](Resultados)
