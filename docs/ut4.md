# UT4. Configuración de sistemas GNU/Linux

[:material-arrow-left: Volver al índice de todas las unidades](index.md)

!!! tip "Duración"
    20 horas

!!! abstract "Resultados de aprendizaje que se trabajan"
    **RA3.** Gestiona la información del sistema identificando estructuras de almacenamiento y aplicando medidas para asegurar la integridad de los datos.

## 4.1. Sistemas de archivos y estructura de directorios

Un **sistema de archivos** define cómo se organiza, nombra y almacena la información en una unidad de almacenamiento (qué metadatos se guardan de cada archivo, cómo se gestiona el espacio libre, qué tamaño máximo admite, etc.).

**Sistemas de archivos más habituales:**

| Sistema de archivos | SO principal | Journaling | Tamaño máx. de archivo | Notas |
| --- | --- | --- | --- | --- |
| FAT32 | Multiplataforma | No | 4 GB | Muy compatible, usado en pendrives |
| exFAT | Multiplataforma | No | Sin límite práctico | Sustituto de FAT32 para unidades grandes |
| NTFS | Windows | Sí | Muy grande | Soporta permisos, cifrado, compresión |
| ext4 | Linux | Sí | Muy grande | Sistema de archivos por defecto en muchas distros |
| Btrfs / XFS | Linux | Sí | Muy grande | Snapshots, mayor rendimiento en servidores |
| APFS | macOS | Sí | Muy grande | Optimizado para SSD |

**Journaling:** técnica por la que el sistema de archivos registra los cambios antes de aplicarlos, permitiendo recuperar la coherencia del sistema tras un corte de energía o un cuelgue, sin necesidad de revisar todo el disco.

**Estructura de directorios:**

- **Windows**: organización basada en **unidades con letra** (`C:`, `D:`...), cada una con su propia raíz y árbol de carpetas.
- **GNU/Linux**: un único **árbol jerárquico** con raíz `/` (FHS - *Filesystem Hierarchy Standard*), donde las distintas unidades se **montan** como subdirectorios de ese árbol. Directorios más relevantes:

| Directorio | Contenido |
| --- | --- |
| `/bin`, `/usr/bin` | Programas y comandos básicos |
| `/etc` | Archivos de configuración del sistema |
| `/home` | Directorios personales de los usuarios |
| `/var` | Datos variables: logs, colas, cachés |
| `/mnt`, `/media` | Puntos de montaje de unidades adicionales |
| `/dev` | Archivos especiales que representan dispositivos |
| `/proc`, `/sys` | Información del kernel y procesos en ejecución |

**Montaje (mount):** proceso de asociar una unidad o partición a un punto concreto del árbol de directorios (en Linux, mediante el comando `mount` o el archivo `/etc/fstab` para montajes automáticos al arrancar).

## 4.2. Administración de discos: particiones y volúmenes

**Particionar** un disco consiste en dividirlo lógicamente en secciones independientes, cada una con su propio sistema de archivos.

**Esquemas de particionado:**

- **MBR**: hasta 4 particiones primarias, o 3 primarias + 1 extendida que puede contener varias particiones lógicas.
- **GPT**: hasta 128 particiones sin necesidad de particiones extendidas, y discos de mayor capacidad.

**Volúmenes:**

- **Disco básico (Windows)**: cada partición es un volumen independiente.
- **Disco dinámico (Windows)**: permite crear volúmenes que abarcan varios discos físicos (distribuidos, reflejados...).
- **LVM - Logical Volume Manager (Linux)**: capa de abstracción entre las particiones físicas y el sistema de archivos, formada por:
    - **PV (Physical Volume)**: partición o disco físico.
    - **VG (Volume Group)**: agrupación de uno o varios PV.
    - **LV (Logical Volume)**: "partición virtual" creada dentro de un VG, que se puede redimensionar con mucha más flexibilidad que una partición tradicional.

**Herramientas de gestión de discos:**

| SO | Herramienta gráfica | Herramienta por comandos |
| --- | --- | --- |
| Windows | Administración de discos | `diskpart` |
| Linux | GParted | `fdisk`, `parted`, `lvm` |

**RAID (Redundant Array of Independent Disks):** combina varios discos físicos en una única unidad lógica para mejorar el rendimiento, la tolerancia a fallos, o ambas cosas.

| Nivel | Nombre | Discos mínimos | Tolerancia a fallos | Capacidad útil | Idea |
| --- | --- | --- | --- | --- | --- |
| RAID 0 | Seccionado (*striping*) | 2 | Ninguna: un fallo pierde todos los datos | 100 % (suma de discos) | Reparte los datos en bloques entre los discos para maximizar la velocidad |
| RAID 1 | Reflejado (*mirroring*) | 2 | Tolera el fallo de un disco | 50 % (duplicada) | Duplica los mismos datos en dos discos |
| RAID 5 | Con paridad distribuida | 3 | Tolera el fallo de un disco | (n-1)/n del total | Reparte datos y paridad entre todos los discos: si uno falla, se reconstruye a partir de la paridad |

En Windows, estos niveles corresponden a los "discos dinámicos" ya mencionados (volumen seccionado = RAID 0, volumen reflejado = RAID 1); en Linux se gestionan por software con `mdadm`. Los servidores dedicados suelen usar además una controladora RAID hardware, más rápida y transparente para el sistema operativo.

!!! warning "RAID no es una copia de seguridad"
    El RAID protege frente al fallo de un disco, pero no frente a un borrado accidental, un ataque de ransomware o un error humano, que se replican igual en todos los discos del conjunto. Sigue siendo necesaria una copia de seguridad independiente (ver 4.3).

**Cuotas de disco:** permiten limitar el espacio que cada usuario puede ocupar en un volumen compartido, evitando que uno solo agote el espacio disponible para el resto.

- **Windows**: se habilitan por volumen NTFS (propiedades del disco → pestaña Cuota, o mediante directiva de grupo), definiendo un límite y, opcionalmente, un nivel de advertencia previo.
- **Linux**: el subsistema `quota` (comandos `edquota` para configurar y `repquota` para consultar) sobre sistemas de archivos que lo admitan (ext4 con las opciones `usrquota`/`grpquota`).

## 4.3. Copias de seguridad y restauración

Una **copia de seguridad (backup)** es una duplicación de la información que permite recuperarla ante un borrado accidental, un fallo de hardware, un ataque (p. ej. ransomware) o un desastre.

**Tipos de copia de seguridad:**

| Tipo | Qué copia | Ventaja | Inconveniente |
| --- | --- | --- | --- |
| Completa | Todos los datos seleccionados | Restauración simple (una sola copia) | Ocupa más espacio y tiempo |
| Incremental | Solo lo cambiado desde la última copia (de cualquier tipo) | Rápida y ligera | Restaurar requiere la completa + todas las incrementales, en orden |
| Diferencial | Solo lo cambiado desde la última copia **completa** | Restauración más simple que la incremental | Crece con el tiempo hasta la siguiente completa |

**Estrategia recomendada — regla 3-2-1:** mantener al menos **3** copias de los datos, en **2** soportes distintos, con **1** copia fuera de las instalaciones (offsite/nube).

**Herramientas habituales:** Copia de seguridad y restauración / Historial de archivos (Windows), Time Machine (macOS), `rsync` y `tar` (Linux), soluciones en la nube (OneDrive, Google Drive).

!!! warning "Una copia sin probar no es una copia fiable"
    Es tan importante hacer copias de seguridad como **verificar periódicamente que se pueden restaurar** correctamente. Una copia corrupta o incompleta solo se descubre, en el peor de los casos, cuando ya se necesita.

## Actividades

**Actividad 4.1 — Investigación: el árbol de directorios y los sistemas de archivos de GNU/Linux**
{: .actividad-titulo}

**Actividad individual.** Investiga para qué sirve cada directorio del árbol de GNU/Linux y qué sistemas de archivos puede usar, y compruébalo en la máquina virtual Ubuntu de la Actividad 3.2. El resultado es un **informe** con tablas, capturas y explicaciones escritas por ti, que amplía lo visto en el punto 4.1.

**Parte A. La jerarquía de directorios (FHS)**

Completa una tabla con **todos** los directorios siguientes. Para cada uno indica:

- **Para qué se utiliza**, con tus propias palabras.
- **Un ejemplo real** de lo que contiene en tu VM (un archivo o subdirectorio concreto).
- Si su contenido es **estático** (solo cambia al instalar o actualizar) o **variable** (cambia mientras el sistema funciona).
- Si se puede **borrar o modificar a mano** sin riesgo, solo con cuidado (como `root`), o nunca.

| Grupo | Directorios |
| --- | --- |
| Raíz y arranque | `/`, `/boot`, `/boot/efi` |
| Programas y bibliotecas | `/bin`, `/sbin`, `/lib`, `/lib64`, `/usr`, `/usr/bin`, `/usr/sbin`, `/usr/lib`, `/usr/share`, `/usr/local`, `/opt` |
| Configuración | `/etc` |
| Usuarios | `/home`, `/root` |
| Datos variables | `/var`, `/var/log`, `/var/cache`, `/var/lib`, `/var/spool`, `/var/tmp`, `/tmp`, `/run` |
| Dispositivos y kernel | `/dev`, `/proc`, `/sys` |
| Montaje | `/mnt`, `/media` |
| Servicios y otros | `/srv`, `/lost+found`, `/snap` (Ubuntu) |

Además, responde a estas preguntas:

1. ¿Qué es el **FHS** (*Filesystem Hierarchy Standard*), quién lo mantiene y cuál es su versión actual?
2. ¿Qué diferencia hay entre `/bin` y `/sbin`, y entre `/usr/bin` y `/usr/local/bin`? ¿Dónde instalarías un programa compilado por ti?
3. En Ubuntu, ejecuta `ls -l /` y fíjate en `/bin`, `/sbin` y `/lib`. ¿Qué son realmente? Investiga qué es la **fusión de `/usr`** (*usrmerge*) y por qué la han adoptado las distribuciones actuales.
4. ¿Por qué `/proc` y `/sys` no ocupan espacio en el disco? ¿Qué muestra `cat /proc/cpuinfo` y de dónde sale esa información?
5. ¿Qué diferencia hay entre `/tmp` y `/var/tmp`? ¿Qué ocurre con su contenido al reiniciar?
6. ¿Para qué sirve `/lost+found` y en qué sistemas de archivos aparece?
7. Al instalar Ubuntu creaste particiones separadas (Actividad 3.2). ¿Qué ventajas tiene montar `/home`, `/var` o `/boot` en una partición propia?

**Parte B. Sistemas de archivos en GNU/Linux**

Investiga los siguientes sistemas de archivos y elabora una **tabla comparativa**:

| Tipo | Sistemas de archivos |
| --- | --- |
| Nativos de Linux | ext2, ext3, ext4, XFS, Btrfs |
| Otros usados en Linux | ZFS (OpenZFS), F2FS |
| Compatibilidad con otros SO | FAT32, exFAT, NTFS |
| Virtuales o especiales | `swap`, `tmpfs`, `proc`, `sysfs`, `devtmpfs` |

Para cada uno de los **nativos, los de otros usos y los de compatibilidad**, compara al menos:

- Año de aparición y quién lo desarrolla.
- Tamaño máximo de archivo y de volumen.
- *Journaling* o mecanismo equivalente (*copy-on-write* en Btrfs y ZFS).
- Funciones avanzadas: instantáneas (*snapshots*), compresión, cifrado, sumas de verificación, redimensionado en caliente (¿se puede ampliar?, ¿y reducir?).
- Uso típico: escritorio, servidores, memorias flash, intercambio con Windows/macOS...
- Qué distribuciones lo usan por defecto (por ejemplo Ubuntu, Fedora, RHEL, openSUSE).

Para los **virtuales o especiales**, explica en uno o dos párrafos qué son, por qué no guardan archivos en el disco como los demás (o, en el caso de `swap`, por qué no guarda archivos) y dónde aparecen montados en tu VM.

Después, responde:

1. ¿Qué diferencias hay entre ext2, ext3 y ext4? ¿Por qué ext3 supuso un salto tan importante respecto a ext2?
2. Explica con tus palabras la diferencia entre **journaling** y **copy-on-write**.
3. ¿Por qué Fedora y openSUSE usan Btrfs por defecto, RHEL usa XFS y Ubuntu y Debian siguen con ext4?
4. Si tuvieras que dar formato a un pendrive para pasar archivos de más de 4 GB entre un equipo Linux, uno Windows y un Mac, ¿qué sistema de archivos elegirías y por qué?

**Parte C. Comprobación en tu máquina virtual**

Arranca la VM Ubuntu de la Actividad 3.2 y adjunta una captura de cada comando, con una frase que explique qué muestra:

| Comando | Qué debe mostrar |
| --- | --- |
| `ls -l /` | Los directorios de la raíz y cuáles son enlaces simbólicos |
| `lsblk -f` | Las particiones, su sistema de archivos y su punto de montaje |
| `df -hT` | El espacio usado en cada sistema de archivos montado y su tipo |
| `findmnt` | El árbol completo de montajes, incluidos los virtuales (`proc`, `sysfs`, `tmpfs`...) |
| `cat /etc/fstab` | Qué se monta automáticamente al arrancar, y con qué opciones |
| `cat /proc/filesystems` | Los sistemas de archivos que admite el kernel que estás usando |
| `man hier` | La descripción oficial de la jerarquía de directorios (captura del principio) |

**Parte D. Conclusión**

Escribe un párrafo final en el que recomiendes un sistema de archivos para cada uno de estos casos, justificando la elección: (a) el portátil de un desarrollador web, (b) un servidor de bases de datos con discos grandes, (c) un NAS doméstico donde se quieren instantáneas de los datos y (d) una tarjeta microSD de una Raspberry Pi.

!!! tip "Fuentes recomendadas"
    - La página de manual `man hier` y `man fs` de tu propia VM.
    - La especificación oficial del FHS en la web de la Linux Foundation (*Filesystem Hierarchy Standard*, versión 3.0).
    - La documentación del kernel Linux sobre sistemas de archivos (`docs.kernel.org/filesystems`).
    - La documentación oficial de Ubuntu, Fedora o Red Hat sobre el sistema de archivos que usan por defecto.

    Cita siempre la fuente de cada dato (en especial los tamaños máximos y los años). No copies y pegues: las explicaciones deben estar escritas por ti.

**Entrega:** un único **PDF** subido a Aules, con:

- **Portada** con tu nombre, la fecha y la versión de Ubuntu de tu VM.
- Un apartado por cada parte (A, B, C y D), con las tablas completas y las respuestas numeradas.
- Las **capturas** de la Parte C, en las que se vea tu usuario o el nombre de tu VM.
- Un apartado final de **fuentes consultadas**.

**Actividad 4.2 — Investigación: niveles RAID y su uso real**
{: .actividad-titulo}

**Actividad individual.** Amplía lo visto en el punto 4.2 sobre RAID: investiga los niveles más utilizados, cómo se implementan y en qué situaciones conviene cada uno. El resultado es un **informe** con tablas, esquemas, cálculos y explicaciones escritas por ti.

**Parte A. Conceptos básicos**

Explica con tus palabras, en uno o dos párrafos cada uno:

1. Qué significa **RAID** y qué tres objetivos puede perseguir: rendimiento, tolerancia a fallos o capacidad.
2. Las tres técnicas en las que se basan los niveles RAID: **seccionado** (*striping*), **reflejado** (*mirroring*) y **paridad**. Incluye un esquema propio de cada una, con bloques de datos repartidos entre los discos.
3. Qué es un **disco de reserva** (*hot spare*) y qué es la **reconstrucción** (*rebuild*) de un conjunto RAID.
4. Qué es **JBOD** y por qué no es un nivel RAID propiamente dicho.

**Parte B. Comparativa de niveles**

Elabora una tabla comparativa de los niveles **RAID 0, 1, 5, 6 y 10 (1+0)**, con estas columnas:

| Nivel | Técnica | Discos mínimos | Capacidad útil | Discos que pueden fallar | Rendimiento en lectura | Rendimiento en escritura | Uso típico |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RAID 0 | | | | | | | |
| ... | | | | | | | |

Para cada nivel añade un **esquema** de cómo se reparten los datos (puedes dibujarlo a mano o con una herramienta como draw.io). Menciona brevemente para qué existían los niveles RAID 2, 3 y 4 y por qué casi no se usan hoy.

**Parte C. Cálculos**

Dispones de **4 discos de 4 TB**. Calcula, para RAID 0, 1 (en pares), 5, 6 y 10:

- La capacidad útil y el porcentaje de espacio aprovechado.
- Cuántos discos pueden fallar sin perder datos y, si depende de *cuáles* fallen, explica por qué.

Repite el cálculo de RAID 5 y RAID 6 con **6 discos de 4 TB** y comenta cómo cambia el aprovechamiento.

**Parte D. Implementación**

Investiga y compara las tres formas de montar un RAID:

| Tipo | Ejemplos | Ventajas | Inconvenientes |
| --- | --- | --- | --- |
| RAID por **hardware** (controladora dedicada) | | | |
| RAID por **software** del SO | `mdadm` (Linux), Espacios de almacenamiento y discos dinámicos (Windows) | | |
| ***Fake RAID*** (de la BIOS/UEFI de la placa base) | | | |

Responde además:

1. ¿Qué aportan **ZFS (RAID-Z1, RAID-Z2)** y **Btrfs** frente a un RAID clásico con `mdadm`? Investiga el problema del **agujero de escritura** (*write hole*) del RAID 5.
2. ¿Por qué muchos fabricantes desaconsejan RAID 5 con discos de gran capacidad? Relaciónalo con el tiempo de reconstrucción y con los **errores de lectura irrecuperables** (URE).
3. ¿Qué nivel RAID usan por defecto los **NAS** domésticos (por ejemplo, Synology SHR o QNAP)? Busca un ejemplo concreto.
4. Explica con un ejemplo por qué **RAID no es una copia de seguridad** (punto 4.2).

**Parte E. Casos prácticos**

Recomienda un nivel RAID (o ninguno) para cada caso y justifícalo en términos de coste, rendimiento y tolerancia a fallos:

1. Un equipo de edición de vídeo que necesita la máxima velocidad; los proyectos se guardan además en un servidor.
2. El servidor de archivos de una gestoría con 10 empleados, con presupuesto ajustado.
3. Un servidor de bases de datos con muchas escrituras que no puede detenerse.
4. Un NAS para guardar las copias de seguridad de una pyme, con 8 discos grandes.

???+ example "Ampliación (opcional): RAID 1 por software en tu VM"
    Si quieres comprobarlo en la práctica, en la VM Ubuntu de la Actividad 3.2 (apágala y toma antes una **instantánea**):

    1. Añade en VirtualBox **dos discos virtuales** nuevos de 1 GB.
    2. Instala la herramienta con `sudo apt install mdadm` y crea el RAID 1 con `sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc` (comprueba antes con `lsblk` los nombres de tus discos).
    3. Dale formato `ext4`, móntalo en `/mnt/raid` y copia algunos archivos.
    4. Consulta el estado con `cat /proc/mdstat` y `sudo mdadm --detail /dev/md0`.
    5. Simula el fallo de un disco con `sudo mdadm /dev/md0 --fail /dev/sdc` y comprueba que los archivos siguen accesibles.

    Adjunta capturas de cada paso si lo haces.

**Entrega:** un único **PDF** subido a Aules, con portada (nombre y fecha), un apartado por cada parte (A a E) con los esquemas, tablas y cálculos, y un apartado final de **fuentes consultadas**. Cita siempre de dónde sacas cada dato y escribe las explicaciones con tus propias palabras.

<!-- Actividades ocultas temporalmente

**Actividad 4.3 — Particionado y volúmenes**
{: .actividad-titulo}

En una máquina virtual Linux, añade un disco virtual adicional, particiónalo con `fdisk` o `parted`, formatea la partición con `ext4` y móntala de forma persistente en `/mnt/datos` (editando `/etc/fstab`). Repite el proceso creando un volumen lógico LVM (PV, VG, LV) sobre otro disco adicional y compara ambos enfoques.

**Actividad 4.4 — Estrategia de copias de seguridad**
{: .actividad-titulo}

Plantea una estrategia de copia de seguridad 3-2-1 para los datos de una pequeña empresa (documentos de facturación, código fuente de un proyecto y una base de datos). Indica qué tipo de copia (completa, incremental o diferencial) aplicarías cada día de la semana y justifica la elección en términos de espacio ocupado y tiempo de restauración.

-->
