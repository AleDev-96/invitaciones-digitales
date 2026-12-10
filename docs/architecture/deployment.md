# Despliegue

**Estado:** inactivo desde el 2026-12-09. El sitio `invitaciones-digitales-bhi.pages.dev` y el proyecto de Supabase se borraron al cerrar la primera invitación, y la tarea `keepalive` está apagada. Este documento describe la configuración que se usó; el paso a paso para volver a publicar está en [puesta-en-marcha.md](../guias/puesta-en-marcha.md).

## Variables de entorno

| Variable | Uso |
|---|---|
| `VITE_SUPABASE_URL` | URL del proyecto de Supabase |
| `VITE_SUPABASE_ANON_KEY` | Clave pública de cliente |

- En local van en `.env.local`, que no se sube al repositorio.
- En producción se cargan en Cloudflare Pages.
- La clave `service_role` nunca va en una variable `VITE_*` ni en el frontend. La clave pública solo es segura con las políticas RLS bien configuradas.

## Frontend en Cloudflare Pages

Se publica desde GitHub con la integración de Cloudflare Pages.

- **Project name:** `invitaciones-digitales`. Cloudflare le agregó `-bhi` porque el nombre estaba tomado: el sitio era `invitaciones-digitales-bhi.pages.dev`. Un sitio nuevo puede recibir otro sufijo.
- **Framework preset:** Vite.
- **Build command:** `npm run build`.
- **Build output directory:** `dist`.
- **Production branch:** `main`.
- **Variables de entorno:** las dos de la tabla anterior, más `NODE_VERSION` = `24`. Valen para producción y para vista previa.

Cada cambio en `main` publica el sitio. Cada rama subida genera además un enlace de vista previa propio, que se puede abrir desde un celular.

La carpeta `functions/` la publica Cloudflare sola: `functions/[slug].ts` arma la vista previa del link de cada invitación con las mismas dos variables. Sin variables o con la base caída, devuelve la vista previa genérica.

Se puede sumar otro sitio de Cloudflare sobre el mismo repositorio si hace falta un nombre distinto; todos leen la misma base.

## Supabase

- El esquema se crea pegando cada migración de `supabase/migrations/`, en orden, en el "SQL Editor" de Supabase. Una migración aplicada no se edita: los cambios van en una nueva.
- `supabase/seed.sql` carga invitaciones inventadas de demostración (`demo`, `demo-cerrada`, `demo-borrador`, `demo-baja`, `demo-error`). La `demo` tiene la palabra clave de prueba `Gansito Demo`.
- Para la pantalla de los dueños de una invitación real, quien administra corre en el SQL Editor `select public.set_owner_key('<slug>', '<palabra clave>');` y les pasa la palabra clave por un canal privado. Volver a correrla la cambia y desbloquea la pantalla.

### Pausa del plan gratuito

Supabase puede pausar un proyecto gratuito tras 7 días de poca actividad. Para evitarlo, `.github/workflows/keepalive.yml` hace una consulta mínima cada 2 días. Usa tres variables del repositorio (Settings → Secrets and variables → Actions → Variables):

| Variable | Valor |
|---|---|
| `KEEPALIVE_UNTIL` | Fecha AAAA-MM-DD de baja de la última invitación publicada. Pasada esa fecha, la tarea no consulta la base |
| `SUPABASE_URL` | URL del proyecto |
| `SUPABASE_ANON_KEY` | Clave pública. Nunca la `service_role` |

- Se lanza a mano desde la pestaña Actions → keepalive → "Run workflow", y se apaga con "Disable workflow".
- Si la consulta falla, la ejecución queda en rojo y GitHub avisa por correo.
- En un repositorio público, GitHub desactiva las tareas programadas tras 60 días sin actividad. Se reactivan con "Enable workflow".
- Si el proyecto igual se pausa, no pierde datos: se reactiva desde la pantalla de Supabase durante un tiempo limitado (1 año según su documentación a diciembre de 2026).
- El plan gratuito sirve para validar el MVP y un evento chico, pero no garantiza disponibilidad. Revisar sus límites antes de usarlo en eventos pagos.

## Verificación antes de compartir una invitación

1. Abrir el link público desde un celular.
2. Entrar directo a la URL de la invitación y recargar la página: la ruta tiene que seguir funcionando.
3. Probar sin sesión que no se pueden leer respuestas ni reservas ajenas.
4. Recorrer el flujo completo con usuarios de prueba: confirmar, modificar, reservar regalo, cambiar regalo.
