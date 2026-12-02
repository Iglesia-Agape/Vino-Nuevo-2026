# Guía: activar los testimonios (Firebase)

GitHub Pages solo muestra archivos fijos, así que los testimonios se guardan en **Firebase** (de Google), que es gratis para este uso. Se configura una sola vez, unos 15 minutos. Usa la cuenta de Google **de la iglesia**, no una personal, para no perder el acceso.

## Cómo funciona

- Cualquier persona escribe su testimonio en la página, **sin nombre** (anónimo).
- Cada testimonio llega como **pendiente** y no se ve públicamente.
- Una persona del equipo entra a `tu-pagina/admin.html`, inicia sesión con Google y **aprueba** o **elimina**. Solo los aprobados aparecen en la página.

## Pasos

### 1. Crear el proyecto
1. Entra a https://console.firebase.google.com con la cuenta de Google de la iglesia.
2. **Crear un proyecto** → nómbralo (por ejemplo `vino-nuevo-2026`) → puedes desactivar Google Analytics → **Crear**.

### 2. Crear la base de datos
1. Menú izquierdo: **Compilación → Firestore Database → Crear base de datos**.
2. Elige una ubicación cercana (por ejemplo `nam5 (us-central)`) y **modo de producción**.

### 3. Pegar las reglas de seguridad
1. En Firestore, pestaña **Reglas**.
2. Borra lo que haya y pega el contenido de `reglas-firestore.txt`.
3. En la lista de correos, escribe los de las personas que administrarán (cuentas de Google).
4. **Publicar**.

### 4. Activar el inicio de sesión con Google (para admin.html)
1. **Compilación → Authentication → Comenzar → Google → Habilitar** → elige un correo de soporte → **Guardar**.
2. En Authentication → pestaña **Configuración → Dominios autorizados → Agregar dominio**: escribe `TU-USUARIO.github.io` (sin `https://` ni ruta).

### 5. Copiar la configuración a la página
1. Engranaje ⚙ → **Configuración del proyecto** → sección **Tus apps** → icono **</>** (Web) → ponle un nombre → **Registrar app**.
2. Copia los valores de `firebaseConfig` (apiKey, authDomain, projectId, etc.).
3. Pégalos en `firebase-config.js` reemplazando cada `PEGA_AQUI`.
4. Sube `firebase-config.js` a GitHub (reemplaza el archivo).

Esos valores no son secretos: lo que protege la base de datos son las reglas del paso 3.

### 6. Probar
1. Abre tu página con `?vista=despues` al final de la dirección y envía un testimonio de prueba.
2. Entra a `admin.html`, inicia sesión y apruébalo.
3. Recarga la página: debe aparecer en "Testimonios".

## Uso diario
- Revisa `admin.html` durante los primeros días después del evento. Verás los pendientes arriba.
- **Aprobar** lo publica. **Quitar de la página** lo regresa a pendiente. **Eliminar** lo borra para siempre.
- El enlace `admin.html` no aparece en la página pública, pero cualquiera que conozca la dirección verá la pantalla de inicio de sesión; solo las cuentas de la lista de reglas pueden entrar.

## Límites y costos
El plan gratuito (Spark) permite unas 20 000 escrituras y 50 000 lecturas al día, mucho más de lo que necesita un evento.

## Protecciones contra spam
- Límite de 300 caracteres (también impuesto por las reglas).
- Campo oculto que atrapa bots y un comentario por persona cada 2 minutos.
- Nada se publica sin aprobación.

Si algún día recibes demasiado spam pendiente, se puede añadir Firebase App Check (verificación adicional); no hace falta para empezar.

## Privacidad
No se guarda nombre, correo ni ningún dato personal; solo el texto y la fecha. Aun así, avisa a las asistentes que lo que escriban será público una vez aprobado, y evita aprobar mensajes con nombres, teléfonos o datos de terceros.
