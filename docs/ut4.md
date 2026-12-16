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

## 4.2. Trabajo con archivos y directorios desde la terminal

La **terminal** (o consola) permite manejar el sistema escribiendo órdenes. Todo lo que se hace con el explorador de archivos (crear carpetas, copiar, mover, borrar...) se puede hacer también con comandos, y en un servidor sin entorno gráfico es la única forma de hacerlo.

Al abrirla aparece el **prompt**, que indica que el sistema espera una orden:

```text
alumno@ubuntu:~$
```

| Parte | Significado |
| --- | --- |
| `alumno` | Usuario con el que se ha iniciado sesión |
| `ubuntu` | Nombre del equipo |
| `~` | Directorio en el que te encuentras (`~` = tu directorio personal) |
| `$` | Usuario normal (en el administrador, `root`, el prompt termina en `#`) |

### 4.2.1. Sintaxis de un comando

```text
comando [opciones] [argumentos]
```

- **Opciones**: modifican el comportamiento del comando. Empiezan por `-` y se pueden combinar (`ls -l -a` equivale a `ls -la`).
- **Argumentos**: indican sobre qué actúa el comando (un archivo, un directorio...).
- Los corchetes indican que esa parte es **opcional**: no se escriben.

!!! warning "Mayúsculas y minúsculas"
    GNU/Linux **distingue entre mayúsculas y minúsculas**: `Proyecto`, `proyecto` y `PROYECTO` son tres nombres distintos. Lo mismo ocurre con los comandos y sus opciones.

!!! tip "Autocompletar con el tabulador"
    Si escribes el principio de un nombre y pulsas **Tab**, la terminal lo completa. Si hay varias posibilidades, pulsa **Tab** dos veces para verlas. Ahorra tiempo y evita errores al escribir.

### 4.2.2. Rutas absolutas y relativas

Una **ruta** indica dónde está un archivo o directorio dentro del árbol de directorios (ver 4.1).

| Símbolo | Significado |
| --- | --- |
| `/` | Directorio raíz (al principio de una ruta) o separador entre directorios |
| `~` | Directorio personal del usuario (p. ej. `/home/alumno`) |
| `.` | Directorio actual |
| `..` | Directorio padre (el que contiene al actual) |

- **Ruta absoluta**: empieza por `/` y describe el camino completo desde la raíz. Funciona igual estés donde estés.
  `/home/alumno/proyecto/css/estilos.css`
- **Ruta relativa**: no empieza por `/` y se interpreta a partir del directorio en el que estás.
  Si estás en `/home/alumno/proyecto`, la ruta `css/estilos.css` lleva al mismo archivo.

!!! note "Nombres con espacios"
    Si un nombre contiene espacios, escríbelo entre comillas (`cd "mis documentos"`). Para evitar problemas, en informática es habitual no usar espacios ni tildes en los nombres: `mis_documentos`.

### 4.2.3. `pwd` — mostrar el directorio actual

*Print working directory.* Muestra la **ruta absoluta** del directorio en el que te encuentras.

```bash
pwd
```

```text
/home/alumno/proyecto/css
```

El prompt también indica dónde estás, pero de forma abreviada (`~/proyecto/css`); `pwd` da siempre la ruta completa. Es útil para comprobar dónde has llegado después de varios `cd`.

### 4.2.4. `cd` — cambiar de directorio

*Change directory.* Cambia el directorio de trabajo.

```bash
cd /etc          # ruta absoluta: va a /etc
cd proyecto      # ruta relativa: entra en "proyecto" dentro del directorio actual
cd ..            # sube al directorio padre
cd ../..         # sube dos niveles
cd ~             # vuelve al directorio personal
cd               # sin argumentos: también vuelve al directorio personal
```

### 4.2.5. `ls` — listar el contenido de un directorio

*List.* Muestra los archivos y directorios. Sin argumentos, lista el directorio actual.

```bash
ls               # contenido del directorio actual
ls /etc          # contenido de otro directorio
ls -l            # formato largo: permisos, propietario, tamaño, fecha...
ls -a            # incluye los archivos ocultos
ls -lh           # formato largo con tamaños legibles (K, M, G)
```

!!! info "Archivos ocultos"
    En GNU/Linux, un archivo o directorio es **oculto** si su nombre empieza por un punto (p. ej. `.bashrc`). `ls -a` también muestra las entradas `.` y `..`, que existen en todos los directorios.

### 4.2.6. `mkdir` — crear directorios

*Make directory.*

```bash
mkdir proyecto                  # crea un directorio
mkdir css js img                # crea varios a la vez
mkdir -p proyecto/assets/img    # crea también los directorios intermedios que no existan
```

Sin `-p`, si `proyecto/assets` no existe, `mkdir proyecto/assets/img` da error.

### 4.2.7. `nano` — editar archivos de texto

Editor de texto que funciona dentro de la terminal. Si el archivo no existe, lo crea al guardar.

```bash
nano index.html
```

| Atajo | Acción |
| --- | --- |
| `Ctrl` + `O` | Guardar (pide confirmar el nombre: pulsa `Intro`) |
| `Ctrl` + `X` | Salir (si hay cambios sin guardar, pregunta si quieres guardarlos) |
| `Ctrl` + `K` | Cortar la línea actual |
| `Ctrl` + `U` | Pegar lo cortado |
| `Ctrl` + `W` | Buscar texto |

En la parte inferior de `nano` aparecen los atajos; el símbolo `^` significa `Ctrl`.

### 4.2.8. `touch` — crear archivos vacíos

Crea uno o varios archivos **vacíos**. Es más rápido que abrir `nano` cuando solo necesitas que el archivo exista.

```bash
touch index.html                     # crea un archivo vacío
touch contacto.html estilos.css      # crea varios a la vez
```

Si el archivo **ya existe**, `touch` no borra ni cambia su contenido: solo actualiza su fecha de modificación.

### 4.2.9. `cat` — mostrar el contenido de un archivo

*Concatenate.* Muestra en pantalla el contenido de uno o varios archivos de texto.

```bash
cat index.html               # muestra el archivo
cat cabecera.html pie.html   # muestra uno detrás de otro (los "concatena")
```

Es útil para consultar archivos cortos sin abrir un editor.

### 4.2.10. `cp` — copiar archivos y directorios

*Copy.* Sintaxis: `cp origen destino`.

```bash
cp index.html index_copia.html   # copia con otro nombre en el mismo directorio
cp index.html backup/            # copia dentro del directorio backup (mismo nombre)
cp -r proyecto proyecto_v2       # copia un directorio con todo su contenido
cp -i index.html backup/         # pregunta antes de sobrescribir
```

- Para copiar un **directorio** es obligatorio `-r` (*recursivo*); sin ella, `cp` lo omite y avisa.
- Si en el destino ya existe un archivo con ese nombre, `cp` lo **sobrescribe sin preguntar** (salvo que uses `-i`).

### 4.2.11. `mv` — mover y renombrar

*Move.* Sintaxis: `mv origen destino`. Sirve para **dos cosas**:

```bash
mv estilos.css css/              # mover: lleva el archivo al directorio css
mv inicio.html index.html        # renombrar: mismo directorio, nombre nuevo
mv proyecto_v2 /tmp/             # también mueve directorios (no necesita -r)
mv -i index.html backup/         # pregunta antes de sobrescribir
```

Igual que `cp`, si el destino ya existe lo **sobrescribe sin preguntar** salvo con `-i`.

### 4.2.12. `rm` — borrar archivos y directorios

*Remove.*

```bash
rm notas.txt              # borra un archivo
rm a.txt b.txt            # borra varios
rm -i notas.txt           # pide confirmación antes de borrar
rm -r proyecto_viejo      # borra un directorio con todo su contenido
```

Sin `-r`, `rm` no borra directorios y muestra un error.

!!! danger "rm no usa papelera"
    Lo que se borra con `rm` **desaparece directamente**, no va a la papelera y no se puede recuperar. Revisa bien el comando antes de pulsar `Intro`, sobre todo con `rm -r`.

### 4.2.13. `rmdir` — borrar directorios vacíos

*Remove directory.* Borra un directorio **solo si está vacío**.

```bash
rmdir pruebas
```

Si el directorio contiene algo, da error («El directorio no está vacío») y no borra nada. Por eso es más seguro que `rm -r`: nunca elimina archivos por descuido.

### 4.2.14. Obtener ayuda: `man` y `--help`

No hace falta memorizar todas las opciones de cada comando: el propio sistema las documenta.

```bash
man ls        # manual completo del comando ls
ls --help     # resumen breve de sus opciones
```

Dentro de `man`:

| Tecla | Acción |
| --- | --- |
| Flechas / `Espacio` | Desplazarse por el manual |
| `/` + texto | Buscar ese texto (`n` salta a la siguiente coincidencia) |
| `q` | Salir |

!!! note "El caso de cd"
    `cd` no es un programa, sino una orden interna de la propia terminal, así que `man cd` no encuentra nada. Su ayuda se consulta con `help cd`.

### 4.2.15. `history` — órdenes anteriores

Muestra, numeradas, las órdenes que has escrito en la terminal.

```bash
history
```

Para no volver a escribir una orden, usa las flechas **↑** y **↓**: recorren el historial y puedes editar la orden antes de pulsar `Intro`.

### 4.2.16. Comodines

Los **comodines** permiten referirse a **varios archivos a la vez** mediante un patrón, en lugar de escribir sus nombres uno a uno. Se pueden usar con cualquier comando que reciba nombres de archivo: `ls`, `cp`, `mv`, `rm`, `cat`...

| Comodín | Significado | Ejemplo | Coincide con |
| --- | --- | --- | --- |
| `*` | Cualquier cadena de caracteres (incluso ninguno) | `*.html` | `index.html`, `contacto.html` |
| `?` | Exactamente un carácter cualquiera | `foto?.jpg` | `foto1.jpg`, `fotoA.jpg` (no `foto10.jpg`) |
| `[ ]` | Un carácter de los indicados | `foto[123].jpg` | `foto1.jpg`, `foto2.jpg`, `foto3.jpg` |
| `[a-z]` | Un carácter dentro del rango | `tema[1-5].md` | `tema1.md` ... `tema5.md` |
| `[! ]` | Un carácter que **no** esté entre los indicados | `[!i]*` | Todo lo que no empieza por `i` |

```bash
ls *.html                   # todos los archivos que terminan en .html
cp *.css css/               # copia todas las hojas de estilo al directorio css
mv *.jpg *.png img/         # mueve todas las imágenes jpg y png a img
cat cap?.txt                # muestra cap1.txt, cap2.txt... (un solo carácter)
rm copia_*                  # borra todo lo que empieza por "copia_"
ls foto[1-3].jpg            # foto1.jpg, foto2.jpg y foto3.jpg
```

**¿Quién interpreta los comodines?** No es el comando, sino la propia terminal (el *shell*): antes de ejecutar la orden, sustituye el patrón por la lista de nombres que coinciden. Así, si en el directorio hay `a.html` y `b.html`, al escribir `rm *.html` lo que realmente se ejecuta es `rm a.html b.html`.

!!! note "Detalles a tener en cuenta"
    - `*` **no incluye los archivos ocultos** (los que empiezan por punto): `ls *` no muestra `.bashrc`.
    - Si ningún archivo coincide con el patrón, el shell lo deja tal cual y el comando da error porque busca un archivo con ese nombre literal: `ls *.pdf` → «No existe el archivo o el directorio».
    - Entre comillas, los comodines **no se expanden**: `ls "*.html"` busca un archivo que se llame literalmente `*.html`.

!!! danger "Comodines y rm"
    `rm *` borra **todos** los archivos del directorio actual, y `rm -r *` también todos sus subdirectorios, sin papelera. Antes de borrar con un comodín, **prueba el mismo patrón con `ls`** para ver exactamente qué archivos se van a borrar:

    ```bash
    ls copia_*      # 1. compruebo qué archivos coinciden
    rm copia_*      # 2. solo entonces los borro
    ```

### 4.2.17. Ejemplo completo: estructura de un proyecto web

```bash
cd ~                                   # partimos del directorio personal
mkdir -p mi_web/css mi_web/js mi_web/img
cd mi_web
pwd                                    # comprobamos dónde estamos: /home/alumno/mi_web
nano index.html                        # escribimos la página y guardamos
nano estilos.css                       # creamos la hoja de estilos... en el sitio equivocado
mv estilos.css css/                    # la movemos a su carpeta
ls -l css                              # comprobamos que está allí
cat index.html                         # revisamos el contenido de la página
cd ..
cp -r mi_web mi_web_backup             # copia de seguridad del proyecto
rm -r mi_web_backup                    # (cuando ya no la necesitemos)
```

### 4.2.18. Resumen

| Comando | Para qué sirve | Opciones más usadas |
| --- | --- | --- |
| `pwd` | Mostrar el directorio actual | — |
| `cd` | Cambiar de directorio | `cd ..`, `cd ~` |
| `ls` | Listar contenido | `-l`, `-a`, `-h` |
| `mkdir` | Crear directorios | `-p` |
| `nano` | Crear y editar archivos de texto | `Ctrl+O` guardar, `Ctrl+X` salir |
| `touch` | Crear archivos vacíos | — |
| `cat` | Mostrar el contenido de archivos | — |
| `cp` | Copiar | `-r`, `-i` |
| `mv` | Mover o renombrar | `-i` |
| `rm` | Borrar (sin papelera) | `-r`, `-i` |
| `rmdir` | Borrar directorios vacíos | — |
| `man`, `--help` | Consultar la ayuda de un comando | `q` para salir de `man` |
| `history` | Ver las órdenes anteriores | Flechas ↑ ↓ |
| `*`, `?`, `[ ]` | Comodines: varios archivos a la vez | Probar con `ls` antes de `rm` |

## 4.3. Administración de discos: particiones y volúmenes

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
    El RAID protege frente al fallo de un disco, pero no frente a un borrado accidental, un ataque de ransomware o un error humano, que se replican igual en todos los discos del conjunto. Sigue siendo necesaria una copia de seguridad independiente (ver 4.4).

**Cuotas de disco:** permiten limitar el espacio que cada usuario puede ocupar en un volumen compartido, evitando que uno solo agote el espacio disponible para el resto.

- **Windows**: se habilitan por volumen NTFS (propiedades del disco → pestaña Cuota, o mediante directiva de grupo), definiendo un límite y, opcionalmente, un nivel de advertencia previo.
- **Linux**: el subsistema `quota` (comandos `edquota` para configurar y `repquota` para consultar) sobre sistemas de archivos que lo admitan (ext4 con las opciones `usrquota`/`grpquota`).

## 4.4. Copias de seguridad y restauración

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

<!-- Actividades ocultas temporalmente

## Actividades

**Actividad 4.1 — Particionado y volúmenes**
{: .actividad-titulo}

En una máquina virtual Linux, añade un disco virtual adicional, particiónalo con `fdisk` o `parted`, formatea la partición con `ext4` y móntala de forma persistente en `/mnt/datos` (editando `/etc/fstab`). Repite el proceso creando un volumen lógico LVM (PV, VG, LV) sobre otro disco adicional y compara ambos enfoques.

**Actividad 4.2 — Estrategia de copias de seguridad**
{: .actividad-titulo}

Plantea una estrategia de copia de seguridad 3-2-1 para los datos de una pequeña empresa (documentos de facturación, código fuente de un proyecto y una base de datos). Indica qué tipo de copia (completa, incremental o diferencial) aplicarías cada día de la semana y justifica la elección en términos de espacio ocupado y tiempo de restauración.

-->
