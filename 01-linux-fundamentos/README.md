# 01 - Fundamentos de Linux por línea de comandos

## Contexto

Este proyecto reúne mis primeros laboratorios de Linux: navegación por el sistema de archivos, manejo de archivos y carpetas, y lectura y edición de archivos, incluidos los logs del sistema. Los hice en un servidor Ubuntu sin interfaz gráfica, que es como se trabaja en la mayoría de servidores de un data center: solo con la terminal. El objetivo fue aprender a ubicarme en el sistema, leer permisos, interpretar errores, manejar archivos de forma segura y revisar logs como primer paso para diagnosticar un incidente.

**Entorno:** VirtualBox 7.2, Ubuntu Server 26.04 LTS sin entorno gráfico, 2 GB de RAM, red NAT y acceso por consola.

## Desarrollo

### 1. Identificar dónde estoy y con qué usuario

```
pwd
ls -lah
```

![Identificación](img/01-identificacion.png)

Antes de ejecutar cualquier comando reviso el prompt, que me indica con qué usuario estoy conectado, en qué equipo y en qué carpeta. El símbolo `$` confirma que soy un usuario sin privilegios de administrador.

`pwd` muestra la ruta completa de la carpeta actual. `ls -lah` lista su contenido con tres opciones combinadas: `-l` para ver los detalles, `-a` para incluir los archivos ocultos (los que empiezan con punto) y `-h` para mostrar los tamaños en K, M o G en lugar de bytes.

Un detalle que me llamó la atención: `.bash_history`, el archivo donde se guardan los comandos que escribo, tiene permisos `-rw-------`, así que solo mi usuario puede leerlo.

### 2. Estructura del sistema de archivos

```
ls -lh /
```

![Raíz del sistema](img/02-raiz.png)

En Linux no hay letras de disco como en Windows: todo cuelga de una sola raíz, `/`. Las carpetas que más voy a usar son:

| Carpeta | Contenido |
|---------|-----------|
| `/etc` | Configuración del sistema y de los servicios |
| `/var/log` | Registros (logs) del sistema |
| `/home` | Carpetas personales de los usuarios |
| `/root` | Carpeta personal del administrador |
| `/tmp` | Archivos temporales |

El primer carácter de cada línea indica el tipo: `d` es una carpeta, `l` es un enlace (por ejemplo, `bin -> usr/bin`) y `-` es un archivo.

### 3. Rutas absolutas y relativas

```
cd /var/log
cd ..
cd ..
ls -a
cd etc
pwd
cd
```

![Rutas](img/03-rutas.png)

El primer `cd` usa una ruta absoluta: empieza con `/` y funciona desde cualquier lugar. Después subí dos niveles con `cd ..` hasta la raíz y entré a `etc` con una ruta relativa, que se cuenta desde donde estoy.

Antes de entrar a `etc` ejecuté `ls -a` para comprobar que la carpeta existía en ese nivel. Al final, `cd` sin argumentos me devolvió a mi carpeta personal.

### 4. Logs ordenados por tamaño

```
ls -lhS /var/log
```

![Logs por tamaño](img/04-logs-por-tamano.png)

La opción `-S` ordena los archivos de mayor a menor. El log más grande es `syslog`, porque registra la actividad general del sistema. Este comando sirve como primer paso cuando un disco se está llenando y hay que encontrar qué archivo está creciendo.

### 5. Permisos de archivos sensibles

```
ls -l /etc/shadow /etc/sudoers
ls /root
```

![Permisos](img/05-permisos.png)

Los permisos se leen en tres grupos: dueño, grupo y los demás.

- `/etc/shadow` (`-rw-r-----`): guarda las contraseñas cifradas. root puede leerlo y modificarlo, el grupo `shadow` solo leerlo, y el resto de usuarios no tiene ningún acceso.
- `/etc/sudoers` (`-r--r-----`): define quién puede actuar como administrador. Ni siquiera root tiene permiso de escritura directa, para evitar modificaciones accidentales.

`ls /root` devuelve `Permission denied` porque esa carpeta tiene permisos `drwx------`: solo root puede entrar, y mi usuario cae en "los demás", que no tiene permisos.

### 6. Diagnóstico de errores comunes

```
LS
cd /var/log
cd readme
cd README
```

![Errores](img/06-errores.png)

| Error | Causa | Qué revisar |
|-------|-------|-------------|
| `command not found` | El comando no existe con ese nombre | Ortografía y mayúsculas: `LS` no es `ls` |
| `No such file or directory` | No hay nada con ese nombre en la ruta indicada | Mayúsculas, ortografía y si estoy en la carpeta correcta |
| `Not a directory` | El nombre existe, pero es un archivo y no una carpeta | Que no estoy intentando entrar con `cd` a un archivo |

### 7. Consulta del manual

```
man ls
```

![Manual de ls](img/07-man.png)

Para encontrar la opción que ordena por tamaño no usé internet: abrí el manual de `ls`, busqué con `/-S`, avancé con `n` hasta la descripción de la opción y salí con `q`. Muchos servidores no tienen acceso a internet, así que saber consultar la documentación local es necesario.

### 8. Crear una estructura de carpetas y archivos

```
mkdir -p examen/servidores/web examen/servidores/db
touch examen/servidores/db/estado.txt examen/servidores/web/estado.txt
ls -R examen
```

![Crear estructura](img/08-crear-estructura.png)

Con `-p`, `mkdir` crea toda la ruta, incluidas las carpetas intermedias que todavía no existen. Sin esa opción falla con `No such file or directory`. Tanto `mkdir` como `touch` aceptan varios argumentos, así que cada parte se resuelve con un solo comando. `ls -R` muestra el contenido de cada subcarpeta para verificar el resultado.

### 9. Respaldo de una carpeta completa

```
cp -r examen examen-backup
ls -R examen-backup
ls -R examen
```

![Respaldo con cp](img/09-respaldo-cp.png)

`cp` no copia carpetas por defecto. Con `-r` (recursivo) copia la carpeta con todo su contenido. Para verificar el respaldo, listé la copia y el original uno debajo del otro y comprobé que tienen la misma estructura.

### 10. Borrado seguro

```
ls -R examen-backup/
rm -ir examen-backup/
ls
```

![Borrado seguro](img/11-borrado-seguro.png)

`rm` borra sin papelera y sin pedir confirmación. Por eso sigo tres pasos: reviso el contenido antes de borrar, uso `-i` para confirmar cada elemento y verifico al final que solo desapareció lo que quería borrar. La salida muestra cómo `rm -r` borra de adentro hacia afuera: primero los archivos, después las subcarpetas y al final la carpeta principal, porque una carpeta solo puede eliminarse cuando está vacía.

### 11. Crear y editar un archivo con nano

```
nano incidente-001.txt
```

![Edición con nano](img/12-nano-editar.png)

`nano` es un editor de texto que funciona dentro de la terminal. Si el archivo no existe, lo crea. Guardé con `Ctrl + O` y salí con `Ctrl + X`. Mientras hay cambios sin guardar, nano muestra un asterisco junto al nombre del archivo.

### 12. Ver el contenido y el tamaño

```
ls -l incidente-001.txt
cat incidente-001.txt
```

![Contenido del archivo](img/13-cat-incidente.png)

`cat` muestra el contenido completo de un archivo corto, y `ls -l` su tamaño. El archivo pasó de 0 bytes a 95 bytes al escribirle texto: cada carácter, incluidos los saltos de línea, ocupa un byte.

### 13. Monitorear un log en vivo

```
tail -f /var/log/auth.log
```

![auth.log en vivo](img/14-auth-log-en-vivo.png)

Dejé abierto el log de autenticación con `tail -f`, que muestra cada línea nueva en el momento en que se escribe. Desde una segunda consola virtual (`Ctrl + Alt + F2`) inicié sesión con una contraseña incorrecta a propósito, después con la correcta, y cerré la sesión. El log registró toda la secuencia en orden:

| Evento | Línea del log |
|--------|---------------|
| Contraseña incorrecta | `password check failed` y `FAILED LOGIN 1 FROM tty2` |
| Inicio de sesión correcto | `session opened for user` |
| Cierre de sesión | `session closed` y `Removed session 4` |

Un intento fallido aislado es normal. Lo que indica un posible ataque de fuerza bruta es un patrón: muchos fallos seguidos en poco tiempo. Ese es el tipo de evento que vigila una herramienta como Wazuh. Las horas del log están en UTC, por eso es importante que el servidor tenga la hora sincronizada.

También observé la rotación de logs: el sistema renombra el log anterior como `auth.log.1` y empieza uno nuevo, para que los archivos no llenen el disco. Si un evento antiguo no aparece en `auth.log`, hay que buscarlo en los archivos rotados.

### 14. Buscar en un archivo largo

```
less /etc/services
```

![Búsqueda en less](img/15-less-snmp.png)

`less` abre un archivo largo en un visor donde puedo avanzar, retroceder y buscar sin modificar nada. Busqué `/snmp` y confirmé que SNMP usa el puerto 161/udp y que las alertas (`snmp-trap`) llegan por el 162/udp. Son los puertos que usa una herramienta de monitoreo como Zabbix.

## Problemas resueltos

**Opción mal escrita sin mensaje de error.** Escribí `ls -1` (el número uno) en lugar de `ls -l` (la letra ele). No apareció ningún error porque `-1` también es una opción válida: lista un archivo por línea. Me di cuenta porque esperaba ver permisos y solo salieron nombres. Aprendí a comparar siempre el resultado con lo que esperaba obtener.

**Mayúsculas en las opciones.** Usé `-s` en lugar de `-S` para ordenar por tamaño. El comando funcionó, pero agregó una columna y no ordenó la lista. Linux distingue mayúsculas de minúsculas también en las opciones, así que ahora las copio del manual tal cual aparecen.

**Comparar tamaños sin mirar la unidad.** Al buscar el archivo más grande elegí uno de 812K por encima de otro de 1.2M, porque comparé solo los números. Ahora reviso primero la unidad (G, M, K) y después el número.

**Ruta relativa desde el lugar equivocado.** Ejecuté `cd var` estando en mi carpeta personal y recibí `No such file or directory`. Una ruta relativa busca dentro de la carpeta actual, y `var` está en la raíz. La solución era subir primero con `cd ..` o usar la ruta absoluta `/var`.

**Comando distinto al planificado.** Al renombrar `estado.txt` a `estado-db.txt`, escribí mal la ruta de destino y el archivo terminó un nivel más arriba, en `servidores` en lugar de `db`. `mv` puede mover y renombrar en un mismo paso, así que no apareció ningún error. Lo detecté al revisar con `ls -R` y lo corregí con otro `mv`. Ahora comparo lo que voy a ejecutar con lo que había planificado antes de presionar Enter.

![Corrección de mv](img/10-mv-correccion.png)

**Leer una carpeta en lugar de un archivo.** Ejecuté `tail -n 15 /var/log` y recibí un error, porque `/var/log` es una carpeta y `tail` lee archivos. El log que buscaba era `/var/log/syslog`, dentro de esa carpeta.

**Revisar el log equivocado.** Para buscar inicios de sesión pensé primero en `syslog`, el log general. Los eventos de autenticación se registran en `/var/log/auth.log`. Saber qué log revisar para cada tipo de evento ahorra tiempo durante un incidente.

## Qué mejoraría

- Verificar el resultado de cada comando antes de pasar al siguiente, no solo ejecutarlo.
- Al reportar un evento, incluir siempre la hora exacta y su zona horaria.
- Usar `-i` con `cp`, `mv` y `rm` cuando trabajo en carpetas con información importante, porque los tres sobrescriben o borran sin avisar.
- En el próximo laboratorio, conectarme por SSH desde Windows para trabajar con más comodidad y poder copiar la salida de los comandos.
