# MEMORY.md — Invitaciones Digitales

Memoria del proyecto entre sesiones. Máximo unas 50 líneas: resumir o eliminar lo que ya no aporte.

## Estado actual — v0.1, proyecto inactivo

**Inactivo desde el 2026-12-09:** la primera invitación (spec 006) salió bien y se dio de baja. Se borraron el sitio de Cloudflare Pages (`invitaciones-digitales-bhi.pages.dev`) y el proyecto de Supabase, y se apagó la tarea `keepalive`. No hay nada publicado. Para retomar: `docs/guias/puesta-en-marcha.md`.

Spec 001 (arquitectura base) implementada: aplicación React con rutas `/<slug>`, tabla `invitations` con acceso por funciones, vista previa del link y keepalive. Spec 002 (plantilla `baby-shower` + estilo `sage-geese`) implementada; ilustraciones finales con la 006. Spec 003 (confirmación de asistencia, tabla `rsvps`) implementada. Spec 004 (lista de regalos en `/<slug>/regalos`, tablas `gifts` y `gift_reservations`) implementada. Spec 006 (primera invitación) implementada y dada de baja. Spec 005 (pantalla de los dueños en `/<slug>/papis`, palabra clave por invitación) implementada.

## Aprendizajes y errores a evitar

- Las migraciones se aplican pegándolas en el SQL Editor de Supabase; una aplicada no se edita.
- La tarea `keepalive` solo se puede lanzar a mano cuando está en `main`. Lee Variables del repo (no Secrets); `KEEPALIVE_UNTIL` va hasta la fecha de baja.
- `seed.sql` usa `on conflict do nothing`: para cambiar la `demo` ya cargada hace falta un `update`.
- Las funciones de la base se prueban con `tests/support/rsvp-checks.sql`, `gifts-checks.sql` y `owners-checks.sql` sobre un Supabase local (`npx supabase start` y `db reset`).
- Las ilustraciones de Gemini llegan en JPG con fondo blanco: se limpian con ImageMagick (relleno desde la esquina y `-trim`) y se pasan a WebP.
- La portada recuerda en el navegador que el sobre ya se abrió: para volver a verla, usar una ventana de incógnito.
- En Cloudflare, el sitio se crea desde "Workers & Pages" → "Create" → pestaña "Pages". El asistente de Workers pide "API Token" y no sirve para este proyecto.

## Decisiones

El detalle está en `docs/architecture/architecture.md`.

- Costo 0: todo en planes gratuitos (Supabase y Cloudflare Pages).
- Un solo repositorio y una sola aplicación para todas las invitaciones.
- Cada invitación usa una plantilla (`template_key`, la estructura) y un estilo (`theme_key`, el aspecto). Una plantilla puede tener varios estilos.
- Varias invitaciones pueden estar publicadas a la vez y compartir plantilla y estilo; sus datos no se mezclan.
- Las funcionalidades son opcionales por invitación y solo se agrega una nueva cuando una invitación la necesita.
- Pantalla de los dueños en `/<slug>/papis` con palabra clave (huella `crypt`, bloqueo tras 5 fallos). Invitaciones, regalos y claves se cargan desde Supabase.
- La aplicación no genera PDF: se usa la función de imprimir del navegador.
- Al terminar el evento se despublica la invitación y se borran los datos de invitados, previa entrega de la lista a quien la encargó.
- Las capturas de diseños de terceros no se suben al repositorio; la guía de estilo las describe con texto.
- Estructura de carpetas según la convención habitual del responsable (`.github/`, `assets/`, `docs/`, `src/`, `tests/`); detalle en `docs/architecture/project-structure.md`.
- Los 6 principios innegociables están en `docs/CONSTITUTION.md` y ganan ante cualquier spec o skill.
- Los datos reales de una invitación se cargan directo en Supabase, nunca en `seed.sql` ni en otro archivo del repo.
- Orden de trabajo: spec aprobada, armar, validar, testear y recién después el pull request.

## Próximos pasos

Ninguno pendiente. Al retomar: crear proyecto de Supabase y sitio de Cloudflare nuevos (sección 5 de la guía) y cargar la URL y la clave nuevas en Cloudflare y en las Variables del repositorio.
