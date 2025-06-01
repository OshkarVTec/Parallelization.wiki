# 🧪 Funcionamiento del Cluster de Procesamiento Paralelo

## 🔄 Proceso General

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


### 🔧 1. Preparación del entorno de trabajo

🌐 Configuración de red local (Host-only)

Se utilizaron tres máquinas virtuales en VirtualBox, interconectadas por un adaptador de red solo-anfitrión, lo cual garantiza aislamiento de red y conectividad directa entre nodos.

- Asignación de direcciones IP estáticas usando netplan
- Rango: 192.168.133.0/24
- Comunicación validada por ping entre nodos

🗃️ Compartición de archivos con NFS

- El nodo maestro (Node 0) actuó como servidor NFS.
- Los nodos esclavos (Node 1 y Node 2) montaron /mirror como sistema de archivos compartido.
- Permisos configurados con: /mirror *(rw,sync,no_subtree_check,no_root_squash)

### 👤 2. Configuración de usuario común mpiu1

Para asegurar consistencia de ejecución y acceso a los recursos compartidos:

- Se creó el usuario mpiu1 con el mismo UID/GID en todos los nodos.
- Su home directory se asignó como /mirror/mpiu1.
- SSH sin contraseña fue configurado desde el nodo maestro para automatizar ejecuciones remotas mediante MPI.

### 📦 3. Instalación de herramientas clave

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

## 📜 Archivo machinefile
Este archivo define cómo se reparte la ejecución entre equipos:

UBT slots=1

betoxalka-VirtualBox slots=1

oskar-VirtualBox slots=1

Esto indica que cada nodo tiene asignado 1 proceso MPI, equilibrando la carga.

[← Descripción](Descripción) | [Resultados →](Resultados)
