# Guía de acceso remoto por SSH a Android mediante Termux


## Índice

* [1. Introducción](#1-introducción)
* [2. Instalación de Termux](#2-instalación-de-termux-)
* [3. Usuario de Termux e IP del móvil](#3-usuario-de-termux-e-ip-del-móvil-)
* [4. Activación del servicio SSH en Termux](#4-activa-el-servicio-ssh-en-termux-️)
* [5. Conexión a Termux desde un ordenador con Linux](#5-conexión-a-termux-desde-un-ordenador-con-linux-)
* [6. Usar _rsync_ para copiar archivos del movil al ordenador vía SSH](#6-usar-rsync-para-copiar-archivos-del-movil-al-ordenador-vía-ssh)
* [7. Referencias](#7-referencias)

---

## 1. Introducción

Esta guía tiene como objetivo explicar paso a paso y brevemente cómo configurar un dispositivo móvil con **sistema operativo Android** para permitir el acceso remoto a su terminal desde un ordenador. Para ello, utilizaremos **Termux**, un emulador de terminal y entorno Linux para Android, junto con el protocolo SSH (Secure Shell), que nos permitirá controlar el teléfono de forma segura a través de la red local desde un equipo con un sistema operativo basado en Linux. Esta guia se centrará en distribuciones como Debian o Ubuntu.

---

## 2. Instalación de Termux 🌱

El primer paso es instalar **Termux** en nuestro dispositivo Android. Para ello, realizaremos los siguientes pasos en orden:

1. Abre la tienda de aplicaciones **Google Play Store** en tu teléfono móvil.
2. En la barra de búsqueda superior escribe **Termux**.
3. Selecciona la aplicación oficial de **Termux** (identificada por su icono negro con el símbolo >_).

![imagen](imagenes/icona_termux.jpg)

4. Pulsa el botón **Instalar** y espera a que finalice la descarga e instalación.
5. Una vez instalada, **abre la aplicación** para iniciarla por primera vez.

Ventana inicial de Termux:

![imagen](imagenes/inicio_termux.jpeg)

Como podemos ver nos da la bienvenida y nos ofrece dos enlaces con documentación e información de utilidad y a continuación nos da 3 instrucciones de ejemplo:


| Inglés | Español | Comando |
| --- | --- | --- |
| Search | Buscar | `pkg search <nombre>` |
| Install | Instalar | `pkg install <paquete>` |
| Upgrade | Actualizar | `pkg upgrade` |

Por último nos aporta un enlace en el que podemos informar de errores o _bugs_.


⚠️ _**IMPORTANTE**: Al igual que con cualquier otro sistema basado en Linux, es recomendable actualizar **Termux** antes de usarlo por primera vez. En **Termux** el usuario que tenemos tiene permisos de superusuario, por lo que no es necesario usar *sudo* antes de los comandos. **Termux** funciona de manera similar a las distribuciones Debian o Ubuntu._

6. Para **actualizar los paquetes iniciales** tras abrir la aplicación debemos ejecutar los situientes comandos:

```bash
pkg update
pkg upgrade -y
```

---

## 3. Usuario de Termux e IP del móvil 🔍

Para poder conectarnos desde otro equipo mediante el servicio SSH, necesitamos saber con qué **nombre de usuario** vamos a iniciar sesión y cuál es la **dirección IP** de nuestro teléfono dentro de la red Wi-Fi.

1. Cómo obtener el **nombre de usuario**:

En la **terminal** de **Termux**, ejecuta el siguiente **comando**:

```
whoami
```

El sistema te devolverá un **identificador único** (por ejemplo: `u0_a123`). Este usuario lo asigna la propia aplicación y no puede ser modificado. ✍️ Anota el nombre de usuario, ya que será el usuario que utilizaremos para la conexión.

2. Establece una **contraseña**:

Antes de iniciar el servidor SSH, es **obligatorio** asignar una contraseña a nuestro usuario de **Termux** para poder autenticarnos:

```
passwd
```

**Introduce la contraseña** que desees (no se verá en pantalla mientras la escribes) y **confírmala** volviéndola a escribir.

3. Cómo **obtener** la **dirección IP local**:

Para conocer la **IP de tu móvil** en la red Wi-Fi, ejecuta:

```
ifconfig
```

💡 *NOTA: Si el comando no está disponible, instala el paquete necesario con `pkg install net-tools -y` y vuelve a intentarlo*

4. **Busca** la línea correspondiente a **tu conexión inalámbrica** (habitualmente wlan0) y localiza el campo **inet**. Allí verás una dirección con un formato similar a 192.168.1.45. ✍️ Anota esta dirección IP.

---

## 4. Activa el servicio SSH en Termux 🛠️

Por defecto, **Termux** no incluye las herramientas de conexión remota instaladas, por lo que debemos **instalar el paquete openssh** e iniciar el servicio.

1. Instala el **paquete OpenSSH** ejecutando:

```
pkg install openssh -y
```

2. Inicia el demonio (_daemon_) SSH con el siguiente comando:

```
sshd
```

Si el comando no devuelve ningún mensaje de error, significa que el servidor SSH ya está activo y escuchando peticiones.

---

## 5. Conexión a Termux desde un ordenador con Linux 🚀

Una vez configurado el móvil, nos dirigimos a nuestro ordenador Linux (asegurándonos de que ambos dispositivos estén conectados a la misma red Wi-Fi).

1. Abre una terminal en tu sistema Debian.

Primero verifica que tienes el cliente SSH instalado en tu distribución de Linux (suele venir por defecto, pero puedes asegurarte con `sudo apt update && sudo apt install openssh-client -y`).

2. Ejecuta el comando de conexión utilizando los datos obtenidos en los pasos anteriores y especificando el puerto 8022 con el parámetro -p:

```
ssh -p 8022 usuario_termux@ip_del_movil
```

>> _Ejemplo práctico: Si tu usuario es u0_a245 y la IP de tu móvil es 192.168.1.45, el comando será: `ssh -p 8022 u0_a245@192.168.1.45`

⚠️ _NOTA: A diferencia de los sistemas Linux tradicionales que usan el puerto 22, **Termux** utiliza por defecto el **puerto 8022** para las conexiones SSH debido a restricciones de permisos en Android._

La primera vez que te conectes, aparecerá un mensaje preguntando si confías en la **huella digital (_fingerprint_) del dispositivo**. Escribe **_yes_** y pulsa **Enter**.

3. Introduce la contraseña que creaste en el **apartado 3** de esta guía con el comando `passwd` en **Termux** y pulsa Enter.

✅ **¡Listo!** Si has seguido todos los pasos correctamente, el prompt de tu terminal en Debian cambiará al de Termux, permitiéndote controlar tu dispositivo Android de forma remota.

Para cerrar la conexión en cualquier momento, simplemente escribe `exit` y pulsa **Enter**.

---

## 6. Usar _rsync_ para copiar archivos del movil al ordenador vía SSH

Una vez instalado, Termux nos permite usar su consola para copiar archivos existentes en nuestro teléfono móvil a nuestro ordenador vía SSH. Para ello podemos utilizar el programa **rsync**.

1. Instalación de **rsync** y preparación del móvil

* Preparación de móvil

Primero tenemos que conceder a **Termux** permiso para acceder al almacenammiento de android. Para ello vamos a ejecutar el comando `termux-setup-storage`y vamos a aceptar el mensaje que nos aparece en pantalla. A continuación tendremos acceso al directorio **~/storage**. Este contiene enlaces simbólicos a diferentes carpetas del usuario que existen en el almacenamiento interno del teléfono.

* Instalación de **rsync**

Para instalar **rsync** solo debemos introducir el comando `pkg install rsync`. Una vez termine la instalación podemos comprobar que todo ha ido bien con el comando `rsync --version`.

2. Uso de **rsync** para copiar una carpeta del móvil a un ordenador.
El comando base sería el siguiente:

```bash
rsync [OPCIONES] ~/storage/carpeta/origen/ usuario_termux@IP_móvil:/ruta/destino/ordenador/
```

💡 **CONSEJO**: **Termux** por defecto apenas trae programas instalados. Es importante instalar **mandoc** para poder consultar, al igual que haríamos en la terminal del ordenador, los diferentes manuales de los programas. Para instalar **mandoc** tenemos que ejecutar el comando `pkg install mandoc`. A continuación podríamos consultar el manual de **rsync** ejecutando el comando `man rsync`.

⚠️ **IMPORTANTE**: Es necesario actualizar los repositorios y los programas ya instalados antes de la instalación de cualquier componente nuevo en **Termux** (al igual que haríamos en nueso sistema operativo linux). Para ello deberíamos ejecutar antes de cualquiera de las instrucciones de este apartado 6 el comando `pkg update && pkg upgrade` y proceder a la actualización del sistema y programas.

---

## 7. Referencias

 * [Termux en _Google Play_](https://play.google.com/store/apps/details?id=com.termux)
 * [Página de la _Wikipedia_](https://es.wikipedia.org/wiki/Termux) en español de **Termux**
 * [Página en _GitHub_](https://github.com/termux/termux-app) de **Termux**
 * [Guía para principiantes](https://dev.to/rhythmusbyte/termux-a-beginners-guide-1o30) de **Termux** en inglés

---

 ## Información del Proyecto

 Esta documentación se ha elaborado utilizando Markdown.

 El control de versiones se realiza mediante Git y el repositorio remoto se encuentra alojado en GitHub.

 ## Próximas mejoras

 Como instalar y usar **Nmap** en **Termux**

 ## Recomendaciones de seguridad

 1. Cuando establezcas la contraseña del servicio SSH asegúrate de que es una contraseña robusta: que tenga una longitud mínima de 14 caracteres y que combine mayúsculas, minúsculas, números y caracteres especials.

 2. Nunca anotes tus contraseñas, tu usuario o tu IP en algún sitio público ya que podrías estar convirtiendo tu terminal en un equipo sujeto a amenazas.

 3. Cuando termines de usar el servicio SSH en tu teléfono recuerda cerrar la sesión o salir de **Termux** para mayor seguridad.
