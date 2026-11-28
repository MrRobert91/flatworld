# Planilandia — versión Godot

Port completo del juego a **Godot 4.7** (renderizador Compatibility, para que funcione en WebGL 2 y en móviles),
con los modelos de Espaciolandia y el icono hechos en **Blender**.

## Ejecutar

```bash
godot --path godot              # abre el juego (o ábrelo desde el editor)
godot --path godot -- --touch   # fuerza los controles táctiles con el ratón
godot --path godot -- --ch=6    # salta al capítulo 6
```

## Exportar (web y Linux)

Con las plantillas de exportación de Godot 4.7 instaladas:

```bash
godot/tools/export.sh
# → godot/build/web/index.html          (sírvelo por HTTP: python3 -m http.server -d godot/build/web)
# → godot/build/linux/planilandia.x86_64
```

La exportación web es de un solo hilo: no necesita cabeceras COOP/COEP y se puede alojar en cualquier
servidor estático. En la web los parámetros van en la URL: `?ch=6`, `?touch`.

`godot/build/web/` y `godot/build/linux/` **se versionan**: la web es lo que despliega el Dockerfile y
`build/linux/planilandia.x86_64` es un ejecutable listo para descargar y lanzar (`chmod +x` si hace falta).
Tras cambiar el juego, vuelve a ejecutar `godot/tools/export.sh` y sube `build/web/` y `build/linux/` en el mismo commit.

## Docker y despliegue

La imagen sirve `build/web/` con nginx y precomprime el `.wasm` (39 MB → 10 MB en la red):

```bash
cd godot
docker compose up --build       # http://localhost:8080
# o bien
docker build -t planilandia-godot . && docker run --rm -p 8080:80 planilandia-godot
```

La imagen no compila nada: sólo copia la exportación ya versionada, así que el servicio de despliegue
no necesita Godot.

**Sliplane** (u otro servicio que construya desde el repositorio):

| Ajuste | Valor |
|---|---|
| Repositorio / rama | este repo, `main` |
| Dockerfile | `godot/Dockerfile` |
| Contexto de Docker | `godot` |
| Puerto | `80` (HTTP) |
| Comprobación de salud | `/` |

No hacen falta variables de entorno ni volúmenes: la partida se guarda en el navegador de cada jugador.

## Qué cambia respecto a la versión three.js

Mismas mecánicas, capítulos y texto. Además:

- **Linealandia:** el Rey y sus súbditos ya no giran para hablarte; no pueden salir de su Línea.
- **Movimiento:** palanca flotante analógica (aparece donde apoyas el pulgar; inclinar más es correr),
  aceleración suave, la cámara se adelanta al movimiento y queda una estela al correr.
- **Inventario:** el manuscrito, los saberes y la posición social se abren con un icono en la parte
  superior (o con J en teclado). El icono se oculta durante los diálogos.
- **Diálogos:** bloques breves en la parte inferior que se escriben letra a letra (un toque completa el
  texto). Un parlamento largo se parte solo en páginas de dos o tres líneas, por frases y, si hace falta,
  por incisos, medidas con la fuente y el ancho reales: nunca tapan la pantalla, sea cual sea el tamaño
  de letra. Las respuestas aparecen una tras otra bajo el bloque; si no caben con el último parlamento,
  éste se pliega, y si aún no caben, la lista se desliza con un aviso. Ninguna opción queda fuera.
- **Sin cargas:** los capítulos se encadenan en la misma escena; el rótulo de capítulo aparece sobre
  el mundo ya dibujado y se salta con un toque. Los cambios de escena son un fundido de papel que se
  empapa desde manchas con el borde a tinta.
- **Muros:** no se habla ni se interactúa a través de una pared o una puerta cerrada: hay que ver a la
  figura (su centro o un vértice) sin cruzar un muro. En vuelo, desde Arriba, no hay muro que tape nada.
- **Controles táctiles:** se ven exactamente cuando se puede andar (o un minijuego los pide), van siempre por
  encima del texto, de la venda y del negro, y el texto les deja sitio. Un dedo apoyado al cerrar un texto o
  al empezar un capítulo pasa a ser la palanca en cuanto se puede andar.
- **Zona segura del móvil:** en Android (pantalla completa inmersiva) los botones, la palanca, el HUD, el texto
  y el inventario se apartan de la muesca, las esquinas redondeadas y la barra de gestos. En escritorio se
  simula con `--safe=izq,arr,der,abj` (en puntos).
- **Tipografía:** una sola familia en todo el juego, Cormorant Garamond, con sus variantes (redonda, cursiva,
  negrita y versalitas reales con `smcp`), también en los rótulos del mapa y en la mesa del lector. Cada función
  tiene un cuerpo (`UIRoot`): texto corrido `BODY` (22; 20 en pantallas pequeñas), texto secundario `FS_SMALL`
  (18), rótulos en versalitas `FS_LABEL` (14, siempre en mayúsculas), botones `FS_BTN` (15) y cabeceras
  `FS_HEAD` (30). Un tema de ventana evita que ningún control caiga en la letra de sistema.
- **Vista 1D en la GPU:** el trazado de rayos de «el ojo» es un sombreador, no un bucle por fotograma.

## Aspecto: el cuaderno de dibujo técnico

Todo el mundo está dibujado a tinta sobre papel milimetrado: fibra y grano de papel, cuadrícula fina y
maestra, rayado de sección en figuras y edificios, y los trazos de construcción de un delineante
(circunferencias circunscritas, centros, lados prolongados más allá del vértice, el marco de la lámina).
Cada mundo es una lámina distinta: papel crema (Planilandia), papel de calco (el sueño de Linealandia),
papel de acuarela (el tiempo de los colores), papel gris (la celda) y un cianotipo (Espaciolandia).

## Interfaz y accesibilidad

- La interfaz se mide en puntos del dispositivo (`App.fit`), no en píxeles: en un móvil de alta densidad
  el texto y los botones tienen el tamaño de cualquier aplicación nativa (botones de 48 puntos o más).
- Texto oscuro sobre cartelas de papel, con contraste alto; los colores de cada personaje se oscurecen
  para leerse sobre papel.
- Panel de **Ajustes** (menú y pausa): tamaño de interfaz, pantalla completa, velocidad del texto (lenta,
  normal, rápida, instantánea), avance automático, subtítulos de sonido, reducir movimiento (sin sacudidas
  ni latidos de cámara, barridos más lentos), sensibilidad del stick derecho y **reasignación de teclas**.
  Se guardan en `user://planilandia_cfg.json`.
- Menú de pausa (botón ☰, Esc o Vista/Share en el mando) con acceso al manuscrito, al historial y salida al menú.
- **Mando** (Xbox, PlayStation, Nintendo, Steam Deck): todo el juego, los menús y las respuestas se manejan
  con él. Los textos que nombran un control (`{act}`, `{view}`, `{move}`…) muestran el glifo del último
  dispositivo usado (`scripts/ui/glyphs.gd`). Las acciones se registran en `scripts/sys/keys.gd`.

  | Acción | Teclado | Mando |
  |---|---|---|
  | Mover · girar en el ojo | WASD / flechas (Mayús corre) | stick izquierdo (inclinar más es correr) |
  | Interactuar · palpar · continuar | E · Espacio / Intro | A |
  | Cambiar de vista | V / Tab | Y |
  | Inventario (pestañas con Q / Tab) | J | Menú (LB / RB) |
  | Pausa | Esc | Vista |
  | Subir / bajar (Espacio) | R / F | RB / LB (o gatillos) |
  | Mirar (Espacio) | ratón | stick derecho |
  | Historial | H | R3 |
  | Saltar lo ya leído (mantener) | Ctrl | B |

- **Lectura:** historial de las últimas 200 intervenciones (pestaña del inventario, H o la pausa); las líneas
  ya leídas en cualquier partida se saltan manteniendo Ctrl / B; las respuestas ya elegidas alguna vez
  llevan un punto de tinta.
- **Tres partidas** (`user://slot_<n>.json`) y un perfil por instalación (`user://profile.json`: capítulos
  desbloqueados, líneas leídas, opciones elegidas). La partida antigua (`planilandia.json`) se migra sola
  al hueco 1 y se conserva como `planilandia.v1.bak`.
- **Sin avisos por elección:** la herejía y las reputaciones cuentan por dentro; las decisiones dejan
  anotaciones en un expediente (`g.note`) que se leerá en el juicio, y siete personas recuerdan cómo las
  trataste (`g.rel`, pestaña «Personas» del inventario).
- **Idiomas:** el texto español es el msgid de gettext; la interfaz traduce por dentro (`I18n.t`).
  `python3 godot/tools/extract_strings.py` genera `data/i18n/planilandia.pot` y actualiza `en.po`
  (`--check` falla si queda un texto con formato sin `tr()`). `--lang=en` arranca en inglés.
- Para probar un móvil en escritorio: `godot -- --touch --dpr=2.6` con una ventana de 2280×820.

## La visión del ojo

Sigue siendo la línea que describe el libro, y la niebla sigue siendo lo que permite leerla, pero ahora:

- la claridad cae deprisa dentro de cada figura desde su punto más cercano (un ángulo agudo se pierde
  al instante; un Pentágono, con suavidad), en vez de depender sólo de la distancia absoluta;
- cada lado se sombrea un poco según su inclinación respecto a la mirada, y los vértices dejan una marca leve;
- una figura delante de otra queda separada por un corte fino; los muros llevan un rayado y las figuras no;
- bajo la línea hay una regla graduada cada 5°, y el perfil de claridad cuando se aprende el
  Reconocimiento por la Vista.

## Vida de las escenas

- **Quién habla:** la figura que habla late y emite ondas de color; las que están cerca se vuelven hacia
  ella y la cámara se desliza a medio camino (también desde el Espacio). Cuando habla «la multitud», late toda.
- **Paseantes con recado:** la gente de la calle va de puerta en puerta (`ai = {type = "stroll", pts = [...]}`),
  arranca y frena con suavidad, y se detiene a saludarse al cruzarse.
- **La matanza del Color:** las mujeres retroceden de punta, los presos rematan, los artesanos se apartan;
  cada caído gira, se encoge y deja una marca en el papel (`World.slay`).
- **Lluvia:** gotas que caen del Norte y rompen contra tejados, muros y figuras; dentro de las casas no llueve.
- **Pinchazos:** chocar de frente con la punta de una Mujer o de un Isósceles hiere (retroceso, sacudida,
  destello); con un vértice de Equilátero o de Cuadrado la reacción es menor; con más lados no pincha.
  Para probarlo: `godot -- --ch=2 --prick=iso` (o `mujer`, `tri`, `cuad`, `penta`).
- **Espaciolandia:** la misma lámina de Planilandia vista desde Arriba, con el Norte arriba.

## Música y sonido

- **Música generativa** (`scripts/audio.gd`): un secuenciador toca instrumentos muestreados (arpa, colchón,
  órgano, campana, celesta, flauta, cuerdas, bajo, cristal) siguiendo el ánimo de cada escena: tonalidad,
  modo, tempo, progresión e instrumentación propios para la calle, la casa, el templo, el sueño de
  Linealandia, Espaciolandia, el tiempo de los colores y la celda. Hay una melodía que se repite con
  variaciones, arpegios y conducción de voces en los acordes; nunca suena dos veces igual.
- **Tensión** (`Snd.tension(0..1)` y golpes con `Snd.spike`): con la escena en peligro entra un latido,
  el bajo insiste en negras y luego en corcheas, suenan timbales, la armonía pasa a su versión oscura y
  la melodía calla. Los martillazos, los pinchazos y las caídas aprietan un momento por sí solos.
- **Efectos** muestreados con reverberación (fragmento del manuscrito, saberes, heraldo, mazo, Esfera,
  ascenso, caída…), murmullo de voz mientras se escribe cada parlamento, rumor de lluvia continuo y la
  música amortiguada en la vista del plano. Un limitador en la salida evita la saturación.
- Las muestras (`assets/audio/*.ogg`, menos de 1 MB) se generan con
  `python3 godot/tools/make_audio.py` (numpy, scipy y ffmpeg).

## Animación y cámara

- La cámara llega al Espacio con un barrido desde lo alto girando alrededor de la figura; al pasar a la
  vista del plano el objetivo «respira» con un golpe de gran angular y un soplo de aire.
- Las figuras proyectan una sombra dura sobre el papel, aparecen con un pequeño rebote y se estiran al
  correr. Al recuperar una sección del manuscrito hay un destello dorado, ondas de tinta y un latido de
  cámara.
- **Nadie atraviesa a nadie:** cada figura choca con su forma real (las Mujeres son una línea de punta a
  punta; los Isósceles, un huso), los paseantes se esquivan con antelación y, tras cada paso, se separan
  las parejas que se solapan. Para comprobarlo: `godot -- --overlap` informa del mayor solape cada segundo.

## Estructura

```
project.godot · main.tscn · export_presets.cfg
Dockerfile · docker-compose.yml · docker/nginx.conf   imagen de la exportación web
build/web/             exportación web (versionada)
scripts/main.gd        arranque, menú y huecos de partida, cadena de capítulos
scripts/game.gd        bucle, entrada, guardado, utilidades de guion
scripts/world.gd       mundo plano: mapa, muros, colisiones, cámara
scripts/entity.gd      figuras · geo.gd  mallas
scripts/eye.gd         la vista 1D · shaders/eye_*.gdshader
scripts/ui.gd          HUD, diálogos, inventario, menú · pad.gd  controles táctiles
scripts/audio.gd       música generativa y efectos · space.gd  objetos de Espaciolandia
scripts/content/       ch.gd (base y minijuegos) · ch_a…ch_d.gd (capítulos)
scripts/sys/           profile.gd (autoload Profile: perfil y huecos) · keys.gd (acciones de entrada)
                       i18n.gd (traducciones) · cine.gd (raíles de cámara)
scripts/ui/            glyphs.gd · letterbox.gd (franjas de cine) · settings_panel.gd
data/book.es.json      las 22 secciones, los saberes, el expediente y las personas
data/i18n/             planilandia.pot · en.po
tests/run.gd           pruebas unitarias
assets/models/         espacio.glb (generado con Blender)
assets/audio/          instrumentos (m_*) y efectos (s_*) generados con tools/make_audio.py
tools/                 blender_assets.py · espacio.blend · export.sh · make_audio.py
```

Para regenerar los modelos y el icono: `blender --background --python godot/tools/blender_assets.py`.

## Pruebas

```bash
godot --headless --path godot -- --auto --ch=0 --quit --log   # recorre todo el guion sin interfaz
godot --headless --path godot -- --auto --ch=0 --quit --log --script=heretic    # elige siempre la herejía
godot --headless --path godot -- --auto --ch=0 --quit --log --script=orthodox   # … o la ortodoxia
godot --headless --path godot -- --auto --ch=0 --quit --log --lang=en           # cuenta lo que falta traducir
godot --headless --path godot -- --test                         # pruebas unitarias (tests/run.gd)
python3 godot/tools/extract_strings.py --check                  # textos y traducciones al día
godot --path godot -- --bot --speed=5 --ch=0 --quit --log     # un autómata juega con la interfaz real
```

Para probar un tramo: `--ch=1 --until=3` juega del capítulo I al III; `--botdt=0.7` ralentiza el autómata (para
`--shots`); `--noframe` se salta la mesa del lector.

`--auto` empieza siempre de cero y no toca las partidas del jugador. Al terminar imprime
`FIN OK frags=22 margins=… record=…` y, con `--log`, las anotaciones de más peso del expediente.

Para probar el mando sin mando: `--inject=1.2:joy:12,2.0:joy:0` simula pulsaciones (segundo:joy:botón,
segundo:axis:eje:valor o segundo:key:J), y `--shots=dir --every=1` guarda capturas. `--cinetest` prueba los
raíles de cámara (órbita y plano con franjas).

El autómata salta a los objetivos y elige al azar; no prueba los minijuegos que piden entrada manual
(palpar un ángulo, la lección del nieto, la primera pregunta del juicio).

La fuente (Cormorant Garamond, la única del juego) se distribuye bajo SIL OFL; la licencia está en
`assets/fonts/`.
