# Vino Nuevo 2026 · Conferencia de mujeres..

Página del evento (5 de diciembre de 2026), publicada con GitHub Pages.

## Estructura

| Ruta | Qué va ahí |
|---|---|
| `index.html` | La página completa (imágenes del diseño incluidas) |
| `recursos/` | (Opcional) PDF de cada día del devocional |
| `notas/mensaje-1.pdf` … `mensaje-4.pdf` | Notas de cada mensaje |
| `notas/todas-las-notas.pdf` | Todas las notas juntas |
| `galeria/` | Fotos del evento (`foto1.jpg`, `foto2.jpg`, …) |
| `admin.html` | Panel para aprobar o eliminar testimonios (solo administradoras) |
| `firebase-config.js` | Datos de conexión a Firebase |
| `reglas-firestore.txt` | Reglas de seguridad para pegar en Firebase |
| `GUIA-TESTIMONIOS.md` | Paso a paso para activar los testimonios |

Los nombres deben coincidir exactamente con los enlaces de `index.html`.

## Pendiente por completar en `index.html`

Busca `CAMBIA:` en el código:

- Lugar y hora del evento.
- Hora de inicio en el script (`EVENTO`, hora de Honduras).
- Título de cada mensaje.
- Configurar Firebase para los testimonios (ver `GUIA-TESTIMONIOS.md`).
- Fotos de la galería (reemplazar cada `<div class="ph">` por `<img src="galeria/fotoN.jpg" alt="Descripción">`).

## Probar el estado "después del evento"

Añade `?vista=despues` a la dirección. Con `?vista=antes` vuelve al estado previo.

## Devocional de 7 días

En `index.html`, busca `var DEVOCIONAL`. Cada día tiene:

- `fecha`: el día en que se desbloquea (a las 12:00 a. m., hora de Honduras). Va del 7 al 13 de diciembre de 2026.
- `titulo`, `cita` (versículo) y `texto` (reflexión).
- `video`: el enlace de YouTube o Vimeo, o solo el ID del video de YouTube. Si está vacío, se muestra "El video se publicará pronto".
- `pdf`: (opcional) ruta de un PDF del día, por ejemplo `recursos/devocional-dia-1.pdf`.

Cada día queda bloqueado hasta su fecha. La hora se toma del servidor, así que cambiar el reloj del teléfono no lo desbloquea.

**Importante:** el bloqueo es visual. Los enlaces de los videos están dentro del código de la página, y alguien con conocimientos técnicos podría verlos antes de tiempo. Para que un día no se pueda ver antes de su fecha, hay dos opciones:

1. Subir el video a YouTube como **estreno programado** para esa fecha, y/o
2. Pegar el enlace del video en `index.html` el mismo día que se desbloquea.

Para probar fechas: añade `?fecha=2026-12-09` a la dirección de la página (cualquier fecha).
