<div align="center">

# 🛡️ PCGuardControl

**Control remoto de un ordenador con Windows mediante Telegram**

![Windows](https://img.shields.io/badge/Windows-7%20%7C%208%20%7C%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![License](https://img.shields.io/badge/Licencia-Propietaria-red?style=for-the-badge)

[Introducción](#-introducción) •
[Funciones](#-funciones-principales) •
[Sistemas](#️-sistemas-compatibles) •
[Configuración](#️-configuración-del-script) •
[Proxy](#-configuración-del-proxy) •
[Inicio](#-cómo-obtener-los-datos-para-el-inicio)

</div>

---

## 📝 Introducción

Te damos la bienvenida a **PCGuardControl**, una herramienta para controlar de forma remota tu propio ordenador con Windows mediante Telegram.

El bot permite realizar acciones cotidianas en el PC directamente desde un chat: gestionar la energía y el sonido, trabajar con archivos y aplicaciones, obtener capturas de pantalla, controlar procesos, usar un ratón y un teclado remotos, iniciar la transmisión de la pantalla y de la cámara y mucho más.

Se admiten **uno o varios administradores**. Por ejemplo, se puede dar acceso a varios usuarios de confianza en un mismo ordenador.

El proyecto recibe actualizaciones con correcciones, mejoras y nuevas funciones.

---

## 🌟 Funciones principales

🔧 **Navegación cómoda** — las funciones principales están reunidas en secciones claras: sistema, transmisión, procesos, multimedia, aplicaciones, plugins y otras herramientas.

> 👇 Haz clic en una sección para desplegar una minigalería y su descripción.

<details open>
<summary><b>📡 Transmisión en directo</b></summary>

<br>

<p align="center">
  <img src="resource/image/primarymenuserver.png" width="275" align="top" alt="Selección del modo de transmisión">
  <img src="resource/image/livecamera.png" width="275" align="top" alt="Cámara">
  <img src="resource/image/livedesktop.png" width="275" align="top" alt="Escritorio">
  <img src="resource/image/desktop-func.png" width="275" align="top" alt="Funciones">
  <img src="resource/image/liveFileManager.png" width="275" align="top" alt="Administrador de archivos">
</p>

- **🖥️ Transmisión en directo** — mira el escritorio en tiempo real, elige el monitor, los FPS, la calidad y la escala. Se admite una transmisión de audio independiente: puedes escuchar el micrófono y el sonido del sistema.
  - **📁 Administrador de archivos** — la transmisión incluye un administrador de archivos completo: explora archivos, usa la vista previa, descárgalos y elimínalos.
- **📸 Cámara** — recibe la imagen de las cámaras conectadas y usa la videovigilancia a través de Telegram. Hay transmisión de audio disponible: puedes escuchar el micrófono y el sonido del sistema.

</details>

<details>
<summary><b>🤖 Bot y ajustes</b></summary>

<br>

<p align="center">
  <img src="resource/image/language.png" width="275" align="top" alt="Idioma de la interfaz">
  <img src="resource/image/botconfig.png" width="275" align="top" alt="Configuración del bot">
  <img src="resource/image/panelbot.png" width="275" align="top" alt="Panel del bot">
  <img src="resource/image/preferences.png" width="275" align="top" alt="Preferencias del bot">
</p>

- **🌍 8 idiomas de interfaz** — inglés, ucraniano, ruso, español, italiano, francés, alemán y árabe.
- **🤖 Configuración del bot** — gestiona administradores, token, proxy, usuarios y la ubicación de la configuración. Para cada administrador se puede configurar por separado el acceso a las funciones y secciones del bot.
- **⚙️ Panel del bot** — desde el panel del bot están disponibles:
  - reinicio del bot;
  - reinicio con derechos de administrador;
  - apagado del bot;
  - activación/desactivación de notificaciones;
  - cambio de idioma;
  - centro de actualizaciones;
  - gestión del inicio automático;
  - ajustes;
  - restablecimiento de la configuración;
  - configuración del bot;
  - selección del perfil de rendimiento del bot.

</details>

<details>
<summary><b>🧰 Sistema y energía</b></summary>

<br>

<p align="center">
  <img src="resource/image/panelsystem.png" width="275" align="top" alt="Panel del sistema">
  <img src="resource/image/systemSection.png" width="275" align="top" alt="Gestión de Windows">
  <img src="resource/image/PowerPC.png" width="275" align="top" alt="Gestión de energía">
</p>

- **🧰 Panel del sistema** — acceso rápido al sistema, funciones peligrosas, limpieza, instalador de programas, aplicaciones, transmisión en directo, procesos, multimedia, módulos y plugins.
- **🖥️ Gestión de Windows** — energía, bloqueo de pantalla, cierre de sesión, red, Wi‑Fi, reinicio del Explorador, brillo, batería, protección antirrobo y sensor de movimiento.
- **🔋 Gestión de energía** — apaga, reinicia o hiberna el PC de inmediato o con temporizador. Se puede introducir la hora manualmente y cancelar la acción programada.

</details>

<details>
<summary><b>🎵 Multimedia, ratón y teclado</b></summary>

<br>

<p align="center">
  <img src="resource/image/playersettings.png" width="400" align="top" alt="Control multimedia">
  <img src="resource/image/devicecontrol.png" width="359" align="top" alt="Teclado, ratón y portapapeles">
</p>

- **🎵 Control multimedia** — controla la reproducción y el volumen: pausa/reanudar, pista anterior/siguiente, silenciar y cambiar el nivel de volumen.
- **🖱️ Teclado, ratón y portapapeles** — controla el ratón y el teclado, escribe texto, envía combinaciones de teclas y trabaja con el portapapeles.

</details>

<details>
<summary><b>🖼️ Capturas y grabación</b></summary>

<br>

<p align="center">
  <img src="resource/image/takescreenshot.png" width="480" align="top" alt="Capturas de pantalla">
  <img src="resource/image/recording.png" width="340" align="top" alt="Grabación">
  <img src="resource/image/recordingexample.png" width="340" align="top" alt="Ejemplo de grabación de pantalla">
</p>

- **🖼️ Capturas de pantalla** — obtén una captura de uno o de todos los monitores, activa la visualización del cursor, elige el formato de imagen, el tamaño y el monitor predeterminado.
- **🎬 Grabación** — haz capturas y fotos con la cámara, graba vídeo con la webcam, la pantalla de uno o de todos los monitores y el sonido de un micrófono seleccionado. Para la grabación se pueden elegir el dispositivo, el monitor y la duración.

</details>

<details>
<summary><b>📊 Procesos</b></summary>

<br>

<p align="center">
  <img src="resource/image/processmonitoring.png" width="400" align="top" alt="Monitorización de procesos">
  <img src="resource/image/checkprocess.png" width="400" align="top" alt="Administrador de procesos">
</p>

- **📊 Monitorización de procesos** — vigila el inicio de aplicaciones, usa una lista negra y recibe notificaciones sobre procesos detectados o desconocidos.
- **🗂️ Administrador de procesos** — consulta los procesos en ejecución, PID, carga, relaciones padre/hijo, usa la búsqueda y finaliza el proceso seleccionado.

</details>

<details>
<summary><b>🌐 Navegador y aplicaciones</b></summary>

<br>

<p align="center">
  <img src="resource/image/browsercontrol.png" width="275" align="top" alt="Control del navegador">
  <img src="resource/image/installerapp.png" width="275" align="top" alt="Instalación de programas">
  <img src="resource/image/myaplication.png" width="275" align="top" alt="Mis aplicaciones">
</p>

- **🌐 Control del navegador** — cambia de página, actualiza una pestaña, realiza búsquedas, abre pestañas nuevas, desplázate por la página y cierra pestañas o el navegador.
- **🔧 Instalación de programas** — instala aplicaciones mediante Chocolatey: elige categorías, usa la búsqueda, la instalación múltiple, actualiza paquetes obsoletos o introduce el nombre del programa manualmente.
- **🈸 Mis aplicaciones** — añade tus propios programas con nombre y ruta del archivo, y luego ejecútalos, modifícalos o elimínalos de la lista.

</details>

<details>
<summary><b>📂 Administrador de archivos</b></summary>

<br>

<p align="center">
  <img src="resource/image/filemanager.png" width="350" align="top" alt="Administrador de archivos">
  <img src="resource/image/Examplefilemanager.png" width="350" align="top" alt="Ejemplo de visualización de un archivo">
</p>

- **📂 Administrador de archivos** — consulta el directorio actual y el número de carpetas y archivos, muévete entre discos y directorios, vuelve atrás y gestiona archivos directamente desde Telegram.

</details>

<details>
<summary><b>🔘 Autoclicker, bromas y funciones peligrosas</b></summary>

<br>

<p align="center">
  <img src="resource/image/clicker.png" width="275" align="top" alt="Autoclicker">
  <img src="resource/image/jokemenu.png" width="275" align="top" alt="Menú de bromas">
  <img src="resource/image/scaryfunc.png" width="275" align="top" alt="Funciones peligrosas">
</p>

- **🔘 Autoclicker** — inicia pulsaciones automáticas del ratón o del teclado y ponlas en pausa directamente desde Telegram.
- **🤡 Menú de bromas** — señal sonora, avisos del sistema, movimiento caótico del ratón, congelación de la pantalla, reproducción de audio, lectura de texto en voz alta y sacudida de la ventana activa.
- **⚠️ Funciones peligrosas** — una sección aparte para acciones de riesgo elevado, incluido provocar una BSOD y finalizar un proceso a la fuerza.

</details>

---

## 📂 Gestión de archivos y carpetas

PCGuardControl permite trabajar con el sistema de archivos del ordenador sin acceso directo al escritorio.

| | Función | Descripción |
|:-:|:--|:--|
| 📁 | **Navegación por carpetas** | Muévete entre directorios y consulta su contenido. |
| 📂 | **Creación de carpetas** | Crea nuevos directorios en la ubicación elegida. |
| ✏️ | **Cambio de nombre** | Cambia los nombres de archivos y carpetas. |
| 🔍 | **Ver el contenido** | Obtén la lista de archivos y carpetas del directorio actual. |
| 📥 | **Subir al PC** | Envía archivos desde Telegram al ordenador. |
| 📤 | **Descargar del PC** | Recibe en Telegram los archivos que necesites del ordenador. |
| 🚀 | **Ejecutar archivos** | Abre archivos y programas del directorio elegido. |
| 🗑️ | **Eliminación** | Elimina los archivos y carpetas seleccionados. |
| 🔗 | **Descarga por enlace** | Descarga archivos al PC mediante un enlace directo. |

---

## 🛠️ Funciones adicionales

| | Función | Descripción |
|:-:|:--|:--|
| 💻 | **Consola** | Ejecuta comandos de Windows de forma remota. |
| ✍️ | **Entrada de texto** | Escribe texto en el ordenador a través de Telegram. |
| ⌨️ | **Combinaciones de teclas** | Envía atajos de teclado personalizados. |
| 📦 | **Portapapeles** | Consulta y modifica el contenido del portapapeles. |
| 👀 | **Monitorización del portapapeles** | Recibe notificaciones cuando cambie. |
| 🗣️ | **Mensajes de voz** | Envía audio para reproducirlo en el ordenador. |
| 🛡️ | **Cortafuegos** | Gestiona el estado del Firewall de Windows desde el bot. |
| 🖥️ | **Control del monitor** | Enciende o apaga el monitor. |
| ⌨️ | **Bloqueo de entrada** | Restringe el uso del ratón y del teclado. |
| 🪫 | **Control de la batería** | Vigila la carga del portátil y recibe notificaciones. |
| 🗂️ | **Reinicio del Explorador** | Reinicia el Explorador de Windows sin reiniciar el PC. |
| 🌐 | **Red y Wi‑Fi** | Gestiona las funciones de red y los parámetros de Wi‑Fi. |
| 👮 | **Protección antirrobo** | Activa un modo de protección que puede bloquear la pantalla al detectar actividad. |
| 🎥 | **Sensor de movimiento** | Usa la cámara para detectar movimiento. |
| 🧩 | **Módulos y plugins** | Amplía las capacidades del bot mediante módulos independientes y el administrador de plugins. |
| 🧹 | **Panel de limpieza** | Acceso rápido a las funciones de limpieza. |
| 🗓️ | **Programador de tareas** | Ejecuta tareas a una hora concreta, a diario o según un horario. |
| 💾 | **Copias de seguridad de la configuración** | Crea una copia de seguridad de la configuración y restáurala. |
| 🗃️ | **Importación y copias de plugins** | Importa plugins y crea copias de seguridad de ellos. |
| 🔌 | **Notificaciones de USB** | Recibe notificaciones al conectar y desconectar dispositivos USB. |
| 🔒 | **Bloqueo de unidades USB** | Bloquea el uso de unidades USB y supervísalo. |
| 📡 | **Monitorización en segundo plano** | Vigila la red y la actividad USB en segundo plano. |
| 🔁 | **Reinicio en BIOS/UEFI** | Reinicia el ordenador directamente en BIOS/UEFI. |
| ⚡ | **Plan de energía** | Elige un plan de energía de Windows. |
| ℹ️ | **Información del ordenador** | Consulta información del ordenador. |
| 🪟 | **Gestión de ventanas** | Gestiona las ventanas activas. |
| 🚫 | **Bloqueo de usuarios** | Bloquea usuarios y define mensajes individuales para los bloqueados. |
| 🎹 | **Registro de pulsaciones** | Registra las pulsaciones del teclado además de la entrada de texto habitual. |

---

## 🖼️ Gestión del fondo de pantalla

| | Función | Descripción |
|:-:|:--|:--|
| 📥 | **Subir imagen** | Guarda la imagen deseada en el ordenador. |
| 🎨 | **Establecer fondo** | Envía una imagen por Telegram y establécela como fondo del escritorio. |

---

## 💬 Notificaciones

| | Función | Descripción |
|:-:|:--|:--|
| 📝 | **Notificaciones del sistema** | Muestra mensajes en el ordenador. |
| 🔔 | **Notificaciones del bot** | Activa o desactiva las notificaciones desde el panel. |
| 🚀 | **Notificación de inicio** | Configura la notificación al iniciar el bot: aspecto, frecuencia, nivel de detalle y campos seleccionables. |
| 📢 | **Notificación de actualizaciones** | El bot puede avisar de la publicación de una nueva versión. |
| 💡 | **Sugerencias** | Si es necesario, se pueden activar sugerencias para funciones concretas. |

---

## 🤖 Configuración del bot

Desde Telegram se puede abrir un panel de configuración independiente y gestionar:

- **administradores** — añadir y eliminar administradores, y configurar por separado el acceso de cada uno a las funciones y secciones necesarias del bot;
- el token del bot de Telegram;
- el proxy;
- los usuarios;
- el directorio de configuración.

---

## 🖥️ Sistemas compatibles

| Sistema | Compatibilidad | Nota |
|:--|:-:|:--|
| Linux | ❌ | No compatible |
| macOS | ❌ | No compatible |
| Windows 7 | ✔️ | Para el inicio automático puede ser necesario activarlo manualmente mediante `msconfig` |
| Windows 8 | ✔️ | El inicio automático se puede comprobar en `Administrador de tareas → Inicio` |
| Windows 10 | ✔️ | Compatible |
| Windows 11 | ✔️ | Compatible |

---

## ⚠️ Información importante

> - El proyecto es **propietario** y no tiene código fuente abierto.
> - Las funciones de control remoto, de trabajo con procesos, entrada, archivos y sistema pueden llamar la atención de los antivirus.
> - Descarga el programa solo de una fuente en la que confíes.
> - No uses el mismo token de Telegram simultáneamente en varias instancias del programa.
> - Antes de usar funciones de la sección **Funciones peligrosas**, comprueba con atención la acción elegida.
> - Usa el programa solo en tu propio ordenador o en dispositivos que tengas permitido controlar.

### ¿Qué es `update.exe`?

`update.exe` se utiliza para actualizar PCGuardControl. Permite descargar e instalar una nueva versión sin una reinstalación manual completa.

### Sobre las detecciones de los antivirus

Algunos antivirus pueden reaccionar ante programas de control remoto debido a sus funciones de trabajo con el sistema, los procesos, los archivos, la entrada y la red.

Si el antivirus muestra una advertencia:

1. asegúrate de que el archivo procede de una fuente oficial o de confianza;
2. comprueba el archivo con las herramientas a tu alcance;
3. añádelo a las exclusiones solo si estás seguro del origen del archivo.

### 🚨 Descargo de responsabilidad

> **Los desarrolladores no se hacen responsables del uso ilegal o no autorizado del programa.**
>
> No uses PCGuardControl para acceder a dispositivos ajenos sin permiso, interferir en sistemas ajenos ni realizar acciones que infrinjan la ley y los derechos de otras personas.

---

## ⚙️ Configuración del script

Hay dos formas de realizar la configuración inicial.

### Opción 1 — automática

1. Ejecuta el programa.
2. Si falta `settings.ini`, se creará automáticamente.
3. Indica el token del bot de Telegram y el ID del administrador.

### Opción 2 — manual

Crea junto al programa el archivo `settings.ini`:

```ini
[BotConfig]
token = YOUR_BOT_TOKEN
admin_list = 123456789, 987654321

[Proxy]
use_proxy = False
proxy_type = http
proxy_url = ip:port
proxy_user =
proxy_pass =
```

> 💡 La sección `[Proxy]` es opcional. Si no usas proxy, deja `use_proxy = False`. Si es necesario, el programa puede crear automáticamente los parámetros que falten.

---

## 🌐 Configuración del proxy

Se puede usar un proxy si la conexión directa con Telegram no está disponible o si se necesita otra ruta de conexión.

<table>
<tr>
<td valign="top" width="50%">

**Con usuario y contraseña**

```ini
[Proxy]
use_proxy = True
proxy_type = http
proxy_url = 45.67.89.10:3128
proxy_user = mylogin
proxy_pass = mypassword
```

</td>
<td valign="top" width="50%">

**Sin autenticación**

```ini
[Proxy]
use_proxy = True
proxy_type = http
proxy_url = 45.67.89.10:3128
proxy_user =
proxy_pass =
```

</td>
</tr>
</table>

Tipos admitidos: `http`, `https`, `socks5`.

> ⚠️ Los proxies públicos gratuitos suelen ser inestables y pueden dejar de funcionar en cualquier momento.

Si el proxy no está disponible al iniciar, el bot realiza hasta **3 intentos de conexión**, después desactiva el proxy y se inicia con conexión directa. Si el proxy deja de funcionar durante el funcionamiento del bot, este también cambia a la conexión directa y envía una notificación a Telegram.

El proxy se puede configurar o cambiar directamente en el bot:

**Panel del bot → Configuración del bot → Proxy**

---

## 🔑 Cómo obtener los datos para el inicio

### 1. Token del bot de Telegram

1. Abre [@BotFather](https://t.me/BotFather).
2. Envía el comando `/newbot`.
3. Sigue las instrucciones de Telegram.
4. Copia el token recibido en el parámetro `token` del archivo `settings.ini`.

Ejemplo de formato:

```text
123456789:ABCDefghIJKLMNOPQRSTUVWXYZ
```

> 🔐 **No compartas con nadie el token real del bot.** Con él se puede obtener acceso al control del bot.

### 2. ID de Telegram del administrador

Puedes obtener tu ID de Telegram mediante bots informativos especiales, por ejemplo `@userinfobot`.

Añade el ID en:

```ini
admin_list = 123456789
```

Para varios administradores, indica los ID separados por comas:

```ini
admin_list = 123456789, 987654321
```

---

<div align="center">

⬆️ [Ir arriba](#️-pcguardcontrol)

</div>