<a id="english"></a>

# 3dvision-play — 3D video player for NVIDIA 3D Vision glasses

**English** · [Español](#español)

Requires the 3D Vision driver for Linux: **[ArturViaderdev/Nvidia3dVisionLinux](https://github.com/ArturViaderdev/Nvidia3dVisionLinux)**.

Plays **side-by-side (SBS)** and **top-bottom** 3D movies on a 120 Hz monitor with 3D Vision shutter glasses: every refresh shows one eye, synchronised with the emitter.

- **Full SBS**: 3840x1080 (each eye 1920x1080 16:9), 5120x1440, 7680x2160 (each eye 4K)...
- **Half SBS**: 1920x1080 with each eye squeezed to 960x1080.
- **Top-bottom** (full 1920x2160 or half 1920x1080).
- Any resolution: scaled to the monitor (e.g. 2560x1440) keeping each eye's aspect ratio.

It uses **mpv** (NVDEC hardware decoding, every format, audio, seeking) and the [**3dvisionlinux**](https://github.com/ArturViaderdev/Nvidia3dVisionLinux) layer, which in this mode does not touch the geometry: it takes the left and right half of every frame and shows each to its eye.

Also: **3D Blu-ray** folders and ISOs without re-encoding, **MV-HEVC** 3D video (iPhone / Vision Pro spatial video, detected by itself), **YouTube 3D** and other web links, **DeoVR** (catalogue and login), whole folders, and a **window** to choose all that (`3dvision-gui`, the same one as VR Video Player without the VR options). VR videos (180° / 360°) need a VR headset: they are recognised and refused.

## Installation

```sh
sudo apt install mpv ffmpeg python3-tk python3-keyring
# in the 3dvisionlinux folder (https://github.com/ArturViaderdev/Nvidia3dVisionLinux) (the layer needs the version with the video mode):
./install.sh
# in this folder:
./install.sh
```

## Window

`3dvision-gui` (or **3D Vision Video Player** in the menu): choose a file, a folder, an ISO or a Blu-ray folder;
a folder shows its videos (double click to open a subfolder, **Play whole folder** plays them all in order).
**Web link…** opens a YouTube (or any yt-dlp site) link, taken from the clipboard if there is one; the window
says what it is (title, quality, 3D layout) before playing. **DeoVR…** opens the DeoVR catalogue (below).
Options: 3D format (automatic, full / half SBS, full / half top-bottom, 2D), swap eyes, online quality (4K,
1440p, 1080p) and **Update yt-dlp**, audio language, start time and subtitles. The log at the bottom shows
what the player says. Settings, recent files and the last folder are remembered
(`~/.config/3dvisionvideoplayer/gui.json`).

VR videos of 180° / 360° (by their name, `_180_LR`, `VR180`, `360x180`..., or by what the site says) are marked
`[VR]` and are not played: they need a VR headset (VR Video Player).

## Usage

```sh
3dvision-play movie.mkv                     # automatic format
3dvision-play --full movie.mkv              # force full SBS
3dvision-play --half movie.mkv              # force half SBS
3dvision-play --tab / --htab movie.mkv      # full / half top-bottom
3dvision-play --sub movie.en.srt movie.mkv  # external subtitles (.srt / .ass) in both eyes
3dvision-play --sub-track 0 movie.mkv       # embedded text subtitles (track 0, 1...)
3dvision-play --swap movie.mkv              # swap eyes
3dvision-play --2d video.mp4                # a normal (2D) video, without the 3D layer
3dvision-play /path/FOLDER                  # every video of the folder, in order (VR ones skipped)
3dvision-play "https://www.youtube.com/watch?v=..."   # online videos (needs a recent yt-dlp)
3dvision-play --quality 1080 URL            # maximum quality of online videos (2160 by default)
3dvision-play "https://deovr.com/..."       # DeoVR video link (or deovr://, or its JSON)
3dvision-play --start=00:30:00 --aid=2 movie.mkv   # any other option goes to mpv
```

Automatic format: first from the file name (`HSBS`, `H-SBS`, `Half-SBS`, `HOU`, `FSBS`...), otherwise from the frame size: 32:9 or wider → full SBS; nearly square or taller → full top-bottom; 16:9 → half SBS.

Before playing: monitor at 120 Hz (`tools/set-120hz.sh` from 3dvisionlinux) and desktop compositing off.

Online videos (YouTube and every site yt-dlp supports), also from a browser button: see **online3dvideoplayer**.

## 3D Blu-ray (MVC) without re-encoding

Plays decrypted 3D Blu-ray folders and ISOs directly, in full-resolution 3D and with the disc's original
audio: no need to convert them to SBS first.

    3dvision-play /path/MOVIE              # the decrypted disc folder (with BDMV)
    3dvision-play /path/DISC.iso           # or the ISO (mounted read-only by itself, needs udisks2)
    3dvision-play --start=1:02:30 /path/MOVIE
    3dvision-play --alang=eng /path/MOVIE  # audio language (default: your system language)
    3dvision-bd --list /path/MOVIE         # what it finds: title, clips, length, audio languages

- Both eyes of the H.264 MVC video are decoded at their full 1920x1080 by our own decoder (based on
  SyLC 3D Player's MVC edge264, GPLv3, ported to Linux).
- Finds the main 3D title by itself (skips anti-rip decoy playlists), handles movies split into several
  clips and discs whose base view is the right eye.
- Original audio (DTS-HD MA, TrueHD, Dolby Digital...), in sync; it starts in your system language and
  `#` switches track.
- Fast seeking with the disc's own index: left/right ±10 s, Shift ±5 s, up/down ±1 min, PgUp/PgDn ±10 min.
- No disc menus, extras or PGS subtitles.

Full details: [bluray/README.md](bluray/README.md). `install.sh` builds it (needs `g++`).

## MV-HEVC 3D video (two views)

MV-HEVC is the 3D format of Apple's spatial video (iPhone, Apple Vision Pro) and of gamestream recordings with
`record_3d = mvhevc`: the file holds the left eye and, as a second layer, the right eye, each at full resolution.
It is **detected by itself** (`.mov` / `.mp4` with an `lhvC` box, or the "Stereo 3D" metadata ffmpeg reads from it)
and played in real 3D: `3dvision-mvhevc` decodes both views with ffmpeg, puts them side by side and mpv shows them
with the file's audio through the 3dvisionlinux layer. Folders with such videos play them one by one.

    3dvision-play spatial.mov                  # detected by itself
    3dvision-mvhevc --check spatial.mov        # is it MV-HEVC, and can this ffmpeg decode both views?
    3dvision-mvhevc --start 0:05:00 spatial.mov

- Needs **ffmpeg 7.1 or newer** (the first one that decodes both views; Debian 13 has it). Another one:
  `NV3D_FFMPEG=/path/ffmpeg`.
- Decoding is done by the CPU (the GPU decoder only gives the first view): 2 x 1080p60 is easy, 2 x 1440p60
  needs a good processor (`--check` says how many frames per second it decodes).
- Seeking with the keys as in 3D Blu-ray (left/right ±10 s, up/down ±1 min, PgUp/PgDn ±10 min): it restarts the
  decoder at the new point. No subtitles. The eye of the first view is the left one (`--swap` if not).
- **YouTube**: YouTube converts MV-HEVC uploads to its own 3D format, top-bottom (below), so their YouTube
  link plays in 3D like any other YouTube 3D video. If a web link gives the MV-HEVC stream itself, the player
  detects it and plays it as above.

## Online videos: recent yt-dlp

`3dvision-play` plays web videos (YouTube and every site supported by **yt-dlp**) through mpv, which uses yt-dlp to get the video. YouTube changes its site often and old yt-dlp versions stop working (errors like *"Requested format is not available"*, *"Sign in to confirm"* or the video simply not starting). The version in Debian/Ubuntu packages is usually too old, so install the latest one in `~/.local/bin` (it takes priority over the system one):

```sh
mkdir -p ~/.local/bin
curl -L https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -o ~/.local/bin/yt-dlp
chmod +x ~/.local/bin/yt-dlp
yt-dlp --version        # check it is the new one (if not, ~/.local/bin is not in your PATH)
```

Update it from time to time, or whenever YouTube stops working: `yt-dlp -U`.

Quality: up to 4K by default (per eye); `--quality 1440` / `1080` (or the window's **Online quality**). A yt-dlp
format of your own: `NV3D_YTDL_FORMAT="bestvideo[height<=1080]+bestaudio" 3dvision-play URL`. Online videos are 3D
only when the video says so (YouTube's 3D metadata, or SBS / 3D / OU in the title or tags) or by its shape;
otherwise they play in 2D.

**YouTube 3D** now comes **top-bottom**, both eyes in a frame twice as tall: a 16:9 video in 3D arrives as an 8:9
frame (YouTube's "1080p" of such a video is 960x1080, each eye 960x540), often without 3D metadata. The player
recognises that shape and plays it as full top-bottom; MV-HEVC uploads (iPhone / Vision Pro spatial video,
gamestream's `record_3d = mvhevc`) come that way too. YouTube processes the higher resolutions later than the low
ones, and some formats need a JavaScript runtime for yt-dlp (deno: `curl -fsSL https://deno.land/install.sh | sh`).
The window's **Update yt-dlp** downloads it the first time and updates it later.

## DeoVR

In the window, **DeoVR…** opens the catalogue of **deovr.com** (or of any site with the DeoVR API: write its
address) with its categories and a search box; log in with your user to see your premium videos (**Remember**
keeps the password in the system keyring, never in a file; an account saved by VR Video Player works too).
Double click plays a video; you can also paste the link of a DeoVR video in the main window.

Only 3D movies and flat-screen videos can be watched with 3D Vision: VR videos (most of DeoVR: 180° / 360° /
fisheye) are recognised from the site's description and refused with a message. Command line:

```sh
3dvision-play "https://deovr.com/..."               # a DeoVR video
3dvision-play --deovr URL                           # a page of another DeoVR-compatible site
NV3D_DEOVR_LOGIN=user 3dvision-play URL             # logged in (password: NV3D_DEOVR_PASSWORD, keyring or asked)
3dvision-web --deovr-list https://deovr.com         # the catalogue (JSON)
3dvision-web --probe URL                            # what a link is (title, size, 3D layout, VR or not)
```

## Keys

mpv: **space** pause, **← →** ±5 s, **↑ ↓** ±1 min, **9 / 0** volume, **m** mute, **#** audio track, **q** quit. The OSD is hidden (it would be split between the two eyes).

Layer: **Ctrl+Shift+F7** swap eyes, **Ctrl+Shift+F8** 3D on/off, **Ctrl+Shift+End** shutter invert, **Ctrl+Shift+Insert/Delete** shutter delay (ghosting).

## Subtitles

mpv would draw subtitles over the double image (half the text in each eye), so its own subtitles are off. With `--sub` or `--sub-track` the player burns them into each eye (ffmpeg `subtitles` filter), on the screen plane. Text subtitles only (SRT/ASS); image subtitles (Blu-ray PGS) are not supported. With subtitles, hardware decoding switches to copy mode (a bit more CPU).

---

<a id="español"></a>

# 3dvision-play — reproductor de vídeo 3D para gafas NVIDIA 3D Vision

[English](#english) · **Español**

Necesita el driver 3D Vision para Linux: **[ArturViaderdev/Nvidia3dVisionLinux](https://github.com/ArturViaderdev/Nvidia3dVisionLinux)**.

Reproduce películas 3D **lado a lado (SBS)** y **arriba/abajo** en el monitor de 120 Hz con las gafas 3D Vision: cada refresco muestra un ojo, sincronizado con el emisor.

- **SBS completo**: 3840x1080 (cada ojo 1920x1080 16:9), 5120x1440, 7680x2160 (cada ojo 4K)...
- **Half SBS**: 1920x1080 con cada ojo comprimido a 960x1080.
- **Arriba/abajo** (completo 1920x2160 o half 1920x1080).
- Cualquier resolución: se escala al monitor (p. ej. 2560x1440) manteniendo la proporción de cada ojo.

Funciona con **mpv** (decodificación por hardware NVDEC, todos los formatos, audio, avance) y la capa [**3dvisionlinux**](https://github.com/ArturViaderdev/Nvidia3dVisionLinux), que en este modo no toca la geometría: coge la mitad izquierda y la derecha de cada imagen y las muestra a cada ojo.

Además: carpetas e ISOs de **Blu-ray 3D** sin recodificar, vídeo 3D **MV-HEVC** (vídeos espaciales de iPhone / Vision Pro, se detecta solo), enlaces de **YouTube 3D** y otras webs, **DeoVR** (catálogo e inicio de sesión), carpetas enteras y una **ventana** para elegir todo eso (`3dvision-gui`, la misma que la de VR Video Player sin las opciones de VR). Los vídeos VR (180° / 360°) necesitan un visor VR: se reconocen y no se reproducen.

## Instalación

```sh
sudo apt install mpv ffmpeg python3-tk python3-keyring
# en la carpeta 3dvisionlinux (https://github.com/ArturViaderdev/Nvidia3dVisionLinux) (la capa necesita la versión con el modo de vídeo):
./install.sh
# en esta carpeta:
./install.sh
```

## Ventana

`3dvision-gui` (o **3D Vision Video Player** en el menú): elige un archivo, una carpeta, una ISO o la carpeta de un
Blu-ray; una carpeta muestra sus vídeos (doble clic para entrar en una subcarpeta, **Reproducir carpeta entera**
los pone todos en orden). **Enlace web…** abre un enlace de YouTube (o de cualquier web de yt-dlp), cogido del
portapapeles si lo hay; la ventana dice qué es (título, calidad, formato 3D) antes de reproducirlo. **DeoVR…**
abre el catálogo de DeoVR (más abajo). Opciones: formato 3D (automático, SBS completo / half, arriba/abajo
completo / half, 2D), invertir ojos, calidad online (4K, 1440p, 1080p) y **Actualizar yt-dlp**, idioma del audio,
punto de inicio y subtítulos. El registro de abajo muestra lo que dice el reproductor. Recuerda las opciones, los
recientes y la última carpeta (`~/.config/3dvisionvideoplayer/gui.json`).

Los vídeos VR de 180° / 360° (por el nombre, `_180_LR`, `VR180`, `360x180`..., o por lo que dice la web) salen
marcados `[VR]` y no se reproducen: necesitan un visor VR (VR Video Player).

## Uso

```sh
3dvision-play pelicula.mkv                  # formato automático
3dvision-play --full pelicula.mkv           # forzar SBS completo
3dvision-play --half pelicula.mkv           # forzar half SBS
3dvision-play --tab / --htab pelicula.mkv   # arriba/abajo completo / half
3dvision-play --sub peli.es.srt peli.mkv    # subtítulos externos (.srt / .ass) en los dos ojos
3dvision-play --sub-track 0 peli.mkv        # subtítulos internos de texto (pista 0, 1...)
3dvision-play --swap peli.mkv               # invertir ojos
3dvision-play --2d video.mp4                # un vídeo normal (2D), sin la capa 3D
3dvision-play /ruta/CARPETA                 # todos los vídeos de la carpeta, en orden (sin los VR)
3dvision-play "https://www.youtube.com/watch?v=..."   # vídeos online (necesita un yt-dlp reciente)
3dvision-play --quality 1080 URL            # calidad máxima de los vídeos online (2160 por defecto)
3dvision-play "https://deovr.com/..."       # enlace de un vídeo de DeoVR (o deovr://, o su JSON)
3dvision-play --start=00:30:00 --aid=2 peli.mkv   # cualquier otra opción va a mpv
```

Formato automático: primero por el nombre (`HSBS`, `H-SBS`, `Half-SBS`, `HOU`, `FSBS`...) y si no, por el tamaño: 32:9 o más ancho → SBS completo; casi cuadrado o más alto → arriba/abajo completo; 16:9 → half SBS.

Antes de reproducir: monitor a 120 Hz (`tools/set-120hz.sh` de 3dvisionlinux) y compositor desactivado.

Vídeos online (YouTube y todas las webs que admita yt-dlp), también con un botón en el navegador: ver **online3dvideoplayer**.

## Blu-ray 3D (MVC) sin recodificar

Reproduce directamente carpetas e ISOs de Blu-ray 3D desencriptados, en 3D a resolución completa y con el
audio original del disco: ya no hace falta convertirlos antes a SBS.

    3dvision-play /ruta/PELICULA              # la carpeta del disco desencriptado (con BDMV)
    3dvision-play /ruta/DISCO.iso             # o la ISO (se monta sola en solo lectura, necesita udisks2)
    3dvision-play --start=1:02:30 /ruta/PELICULA
    3dvision-play --alang=eng /ruta/PELICULA  # idioma del audio (por defecto el de tu sistema)
    3dvision-bd --list /ruta/PELICULA         # qué encuentra: título, clips, duración, idiomas de audio

- Los dos ojos del vídeo H.264 MVC se decodifican a 1920x1080 completos con nuestro propio decodificador
  (basado en el edge264 MVC de SyLC 3D Player, GPLv3, portado a Linux).
- Encuentra solo el título 3D principal (descarta las playlists señuelo anticopia), admite películas
  partidas en varios clips y discos cuya vista base es el ojo derecho.
- Audio original (DTS-HD MA, TrueHD, Dolby Digital...), sincronizado; empieza en el idioma de tu sistema
  y `#` cambia de pista.
- Saltos rápidos con el propio índice del disco: izq/der ±10 s, Mayús ±5 s, arriba/abajo ±1 min,
  RePág/AvPág ±10 min.
- Sin menús del disco, extras ni subtítulos PGS.

Todos los detalles: [bluray/README.md](bluray/README.md). `install.sh` lo compila (necesita `g++`).

## Vídeo 3D MV-HEVC (dos vistas)

MV-HEVC es el formato 3D de los vídeos espaciales de Apple (iPhone, Apple Vision Pro) y de las grabaciones de
gamestream con `record_3d = mvhevc`: el archivo lleva el ojo izquierdo y, como segunda capa, el derecho, cada uno a
resolución completa. **Se detecta solo** (`.mov` / `.mp4` con caja `lhvC`, o los metadatos "Stereo 3D" que lee
ffmpeg) y se ve en 3D de verdad: `3dvision-mvhevc` decodifica las dos vistas con ffmpeg, las pone lado a lado y mpv
las muestra con el audio del archivo a través de la capa 3dvisionlinux. Las carpetas con estos vídeos los ponen
uno a uno.

    3dvision-play espacial.mov                 # se detecta solo
    3dvision-mvhevc --check espacial.mov       # ¿es MV-HEVC, y este ffmpeg decodifica las dos vistas?
    3dvision-mvhevc --start 0:05:00 espacial.mov

- Necesita **ffmpeg 7.1 o más nuevo** (el primero que decodifica las dos vistas; Debian 13 lo trae). Otro:
  `NV3D_FFMPEG=/ruta/ffmpeg`.
- La decodificación la hace el procesador (el decodificador de la gráfica solo da la primera vista): 2 x 1080p60
  va sobrado, 2 x 1440p60 necesita un buen procesador (`--check` dice cuántos fotogramas por segundo decodifica).
- Avance con las teclas como en el Blu-ray 3D (izq/der ±10 s, arriba/abajo ±1 min, RePag/AvPag ±10 min): vuelve a
  arrancar el decodificador en el nuevo punto. Sin subtítulos. El ojo de la primera vista es el izquierdo (`--swap`
  si no).
- **YouTube**: YouTube convierte los vídeos MV-HEVC a su propio formato 3D, arriba/abajo (más abajo), así que su
  enlace de YouTube se ve en 3D como cualquier otro vídeo 3D de YouTube. Si un enlace web da el propio vídeo
  MV-HEVC, el reproductor lo detecta y lo pone como arriba.

## Vídeos online: yt-dlp reciente

`3dvision-play` reproduce vídeos de internet (YouTube y todas las webs que admita **yt-dlp**) a través de mpv, que usa yt-dlp para obtener el vídeo. YouTube cambia su web a menudo y las versiones viejas de yt-dlp dejan de funcionar (errores como *"Requested format is not available"*, *"Sign in to confirm"* o simplemente el vídeo no arranca). La versión de los paquetes de Debian/Ubuntu suele estar demasiado vieja, así que instala la última en `~/.local/bin` (tiene prioridad sobre la del sistema):

```sh
mkdir -p ~/.local/bin
curl -L https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -o ~/.local/bin/yt-dlp
chmod +x ~/.local/bin/yt-dlp
yt-dlp --version        # comprueba que es la nueva (si no, ~/.local/bin no está en tu PATH)
```

Actualízalo de vez en cuando, o cuando YouTube deje de funcionar: `yt-dlp -U`.

Calidad: hasta 4K por defecto; `--quality 1440` / `1080` (o **Calidad online** en la ventana). Un formato de
yt-dlp propio: `NV3D_YTDL_FORMAT="bestvideo[height<=1080]+bestaudio" 3dvision-play URL`. Los vídeos online son 3D
solo si el vídeo lo dice (metadatos 3D de YouTube, o SBS / 3D / OU en el título o las etiquetas) o por su forma; si
no, se ven en 2D. La calidad es la de cada ojo.

**El 3D de YouTube** llega ahora **arriba/abajo**, los dos ojos en una imagen el doble de alta: un vídeo 16:9 en 3D
llega como una imagen 8:9 (el "1080p" de YouTube de un vídeo así es 960x1080, cada ojo 960x540), muchas veces sin
metadatos 3D. El reproductor reconoce esa forma y lo pone como arriba/abajo completo; los vídeos MV-HEVC (vídeo
espacial de iPhone / Vision Pro, `record_3d = mvhevc` de gamestream) llegan también así. YouTube procesa las
resoluciones altas más tarde que las bajas, y algunos formatos necesitan un motor de JavaScript para yt-dlp (deno:
`curl -fsSL https://deno.land/install.sh | sh`). **Actualizar yt-dlp** de la ventana lo descarga la primera vez y lo actualiza después.

## DeoVR

En la ventana, **DeoVR…** abre el catálogo de **deovr.com** (o de cualquier web con la API de DeoVR: escribe su
dirección) con sus categorías y un buscador; inicia sesión con tu usuario para ver tus vídeos premium
(**Recordar** guarda la contraseña en el llavero del sistema, nunca en un archivo; también vale una cuenta
guardada por VR Video Player). Doble clic reproduce un vídeo; también puedes pegar el enlace de un vídeo de
DeoVR en la ventana principal.

Con 3D Vision solo se pueden ver películas 3D y vídeos de pantalla plana: los vídeos VR (la mayoría de DeoVR:
180° / 360° / ojo de pez) se reconocen por la descripción de la web y no se reproducen (sale un aviso). Línea de
comandos:

```sh
3dvision-play "https://deovr.com/..."               # un vídeo de DeoVR
3dvision-play --deovr URL                           # una página de otra web compatible con DeoVR
NV3D_DEOVR_LOGIN=usuario 3dvision-play URL          # con sesión (contraseña: NV3D_DEOVR_PASSWORD, llavero o se pregunta)
3dvision-web --deovr-list https://deovr.com         # el catálogo (JSON)
3dvision-web --probe URL                            # qué es un enlace (título, tamaño, formato 3D, si es VR)
```

## Teclas

Las de mpv: **espacio** pausa, **← →** ±5 s, **↑ ↓** ±1 min, **9 / 0** volumen, **m** silencio, **#** pista de audio, **q** salir. No se muestra el OSD (saldría partido entre los dos ojos).

Las de la capa: **Ctrl+Shift+F7** invertir ojos, **Ctrl+Shift+F8** 3D sí/no, **Ctrl+Shift+Fin** invertir obturador, **Ctrl+Shift+Insert/Supr** retardo del obturador (fantasma).

## Subtítulos

mpv dibujaría los subtítulos sobre la imagen doble (medio texto en cada ojo), así que los suyos están desactivados. Con `--sub` o `--sub-track` el reproductor los graba dentro de cada ojo (filtro `subtitles` de ffmpeg), en el plano de la pantalla. Solo subtítulos de texto (SRT/ASS); los de imagen (PGS de Blu-ray) no. Con subtítulos la decodificación por hardware pasa a modo copia (algo más de CPU).
