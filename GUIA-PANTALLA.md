# Guía: pantalla vertical del lobby

Dos páginas nuevas:
- **`/pantalla`**: la que se ve en el televisor (sin botones, para dejarla a pantalla completa).
- **`/control`**: el panel desde donde se maneja todo (celular o laptop; entra con Google, igual que `/admin`).

## Pasos de una sola vez
1. **Reglas de Firestore**: en Firebase → Firestore → Reglas, pega **todo** el contenido nuevo de `reglas-firestore.txt` (cambia los 2 correos de ejemplo por los 3 correos reales: ministeriomedia2021@gmail.com, reneraudales2@gmail.com, alexamedina711@gmail.com) → **Publicar**. Sin esto el panel no puede guardar.
2. Sube a GitHub: `pantalla.html`, `control.html`, la carpeta `media/` y las reglas/guías. Cloudflare los publica solo.
3. Los dominios autorizados no cambian (es el mismo sitio).

## En la laptop del lobby (HDMI)
1. Conecta la laptop al televisor y en la configuración de pantalla elige **Duplicar** o **Solo pantalla externa**.
2. Abre `https://congreso-vino-nuevo.ministeriomedia.workers.dev/pantalla` en Chrome y pulsa **F11** (pantalla completa).
3. Si el TV está girado físicamente en vertical pero la laptop manda imagen horizontal, gira la imagen en Windows/macOS (Orientación: vertical), **o** agrega `?rotar=90` (o `?rotar=270`) a la dirección y la página la gira sola.
4. Haz un clic en la pantalla una vez (permite el sonido de los videos).
5. Desactiva el reposo/suspensión de la laptop mientras dure el evento.

## Usar el panel (`/control`)
- **Mostrar / Ocultar**: oculta la pantalla con un fondo morado (o negro, si marcas la casilla).
- **Automático / Fijo**: en automático las escenas marcadas «En rotación» pasan solas; en fijo se queda la que elijas con «Poner ahora».
- **Escenas**: Arte oficial, Bienvenida, Timer, Devocional (con código QR), Menú, Fotos y frases, Video, Mensaje.
- **Segundos por escena / por foto** y **animación** de las fotos (zoom, fundido, deslizar, subir o mezcla). Las fotos cambian una a una con transición suave.
- **Timer**: escribe minutos (o una hora, ej. 8:00) → Iniciar, Pausar, Reiniciar, ±1 min.
- **Menú**: una línea por elemento; una línea que empieza con `#` es un subtítulo.
- **Video**: elige uno de la lista o pega un enlace de YouTube → Reproducir / Pausar / Detener y salir.
- **Mensaje**: texto grande de una línea.

## Fotos y videos (cuando los tengas)
1. Sube las fotos a `media/fotos/` y los videos MP4 a `media/videos/`.
2. Edita `media/lista.js` y escríbelos ahí (hay ejemplos comentados). Fotos verticales 1080×1920 se ven mejor.
3. Las frases se escriben en el panel (una por línea) o directamente por foto en `lista.js`.

## ProPresenter (después)
El timer se guarda en Firestore (`pantalla/estado`, campo `timer`: `resta` en segundos, `corriendo`, `t0`). Cuando tengas los datos de la API de ProPresenter, un pequeño puente puede escribir ahí y el timer del lobby seguirá al de ProPresenter.

## Notas
- Si la pantalla pierde internet sigue rotando las escenas automáticas; al volver se sincroniza.
- Uso gratis de Firebase: este panel genera muy pocas lecturas/escrituras.
