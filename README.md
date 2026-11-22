# Vino Nuevo 2026 · Conferencia de mujeres

Página del evento (5 de diciembre de 2026), publicada con GitHub Pages.

## Estructura

| Ruta | Qué va ahí |
|---|---|
| `index.html` | La página completa (imágenes del diseño incluidas) |
| `recursos/devocional.pdf` | Devocional del evento |
| `notas/mensaje-1.pdf` … `mensaje-4.pdf` | Notas de cada mensaje |
| `notas/todas-las-notas.pdf` | Todas las notas juntas |
| `galeria/` | Fotos del evento (`foto1.jpg`, `foto2.jpg`, …) |

Los nombres deben coincidir exactamente con los enlaces de `index.html`.

## Pendiente por completar en `index.html`

Busca `CAMBIA:` en el código:

- Lugar y hora del evento.
- Hora de inicio en el script (`EVENTO`, hora de Honduras).
- Título de cada mensaje.
- Fotos de la galería (reemplazar cada `<div class="ph">` por `<img src="galeria/fotoN.jpg" alt="Descripción">`).

## Probar el estado "después del evento"

Añade `?vista=despues` a la dirección. Con `?vista=antes` vuelve al estado previo.
