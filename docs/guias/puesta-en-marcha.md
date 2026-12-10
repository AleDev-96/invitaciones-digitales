# Puesta en marcha — cómo retomar este repositorio

Guía para una persona o una IA que abre este repositorio después de un tiempo sin tocarlo. Explica cómo usarlo, cómo volver a publicar todo desde cero, cómo reutilizar el diseño que ya existe y cómo armar uno nuevo.

No reemplaza al resto de la documentación: la ordena y enlaza el detalle.

## 1. En qué estado quedó

- El proyecto quedó **inactivo** desde el 2026-12-09: no hay sitio publicado ni base de datos, y la tarea `keepalive` está apagada. Se dieron de baja a propósito después de la primera invitación (un baby shower, spec 006), que salió bien.
- En el repositorio queda todo lo necesario para volver a levantarlo: la aplicación, la estructura de la base (`supabase/migrations/`), una plantilla (`baby-shower`) con un estilo (`sage-geese`) y la documentación.
- No quedan datos de personas ni credenciales. Los datos de cada invitación viven solo en Supabase y se borran al cerrar el evento.
- El sitio viejo (`invitaciones-digitales-bhi.pages.dev`) y el proyecto viejo de Supabase ya no existen. Al volver a publicar, la dirección del sitio, la URL de la base y la clave pública serán nuevas.

## 2. Qué es cada pieza

| Pieza | Qué es | Dónde está |
|---|---|---|
| Aplicación | Una sola aplicación web (React) que muestra todas las invitaciones. Cada invitación es una dirección `/<slug>` | `src/` |
| Plantilla | La estructura de un tipo de evento: qué secciones tiene y en qué orden | `src/templates/<tipo>/` |
| Estilo | El aspecto de una plantilla: colores, tipografías e ilustraciones | `src/templates/<tipo>/themes/<estilo>/` |
| Base de datos | Guarda las invitaciones, los regalos, las confirmaciones y las reservas. Es Postgres, alojado en Supabase | `supabase/migrations/` tiene los scripts que la crean |
| Hosting | Cloudflare Pages compila el repositorio y publica el resultado | Se configura en la pantalla de Cloudflare |
| Vista previa del link | Función que arma el título y la imagen que se ven al pegar el link en WhatsApp | `functions/[slug].ts` |
| Keepalive | Tarea de GitHub que consulta la base cada 2 días para que Supabase no la pause | `.github/workflows/keepalive.yml` |

La aplicación no tiene servidor propio ni datos dentro del código. Con la base vacía no muestra ninguna invitación.

## 3. Qué leer primero

1. [AGENTS.md](../../AGENTS.md): reglas, convenciones y forma de trabajar. Una IA lo lee siempre antes de empezar.
2. [MEMORY.md](../../MEMORY.md): estado, aprendizajes y decisiones.
3. Esta guía.
4. [docs/CONSTITUTION.md](../CONSTITUTION.md): los principios que ganan ante cualquier pedido.
5. Según la tarea:

| Quiero | Leo |
|---|---|
| Saber qué plantillas, estilos y funcionalidades hay | [templates.md](../product/templates.md) |
| Entender las tablas y qué puede hacer cada rol | [data-model.md](../architecture/data-model.md) |
| Entender capas, rutas y decisiones | [architecture.md](../architecture/architecture.md) |
| Saber qué va en cada carpeta | [project-structure.md](../architecture/project-structure.md) |
| Publicar | [deployment.md](../architecture/deployment.md) |
| Escribir una spec | [docs/specs/README.md](../specs/README.md) y la skill [`sdd`](../../.github/skills/sdd/SKILL.md) |
| Dar de alta una invitación | Skill [`create-invitation`](../../.github/skills/create-invitation/SKILL.md) |
| Agregar un estilo o una plantilla | Skill [`create-template`](../../.github/skills/create-template/SKILL.md) |

## 4. Usar el repositorio en una computadora

Hace falta Node 22.22 o superior (Cloudflare compila con la 24) y npm.

```bash
git clone https://github.com/AleDev-96/invitaciones-digitales.git
cd invitaciones-digitales
npm install
cp .env.example .env.local   # completar con la URL y la clave pública de Supabase
npm run dev                  # abre la aplicación en http://localhost:5173
```

`.env.local` no se sube al repositorio. Solo lleva la URL y la clave pública; nunca la clave `service_role`.

Comprobaciones que tienen que pasar antes de cada commit:

| Comando | Qué comprueba |
|---|---|
| `npm run typecheck` | Tipos de TypeScript |
| `npm run lint` | Reglas de código |
| `npm run format:check` | Formato; `npm run format` lo corrige |
| `npm test` | Pruebas de `tests/unit/` |
| `npm run build` | Compilación de producción en `dist/` |

Para probar sin crear un proyecto en Supabase se puede levantar una base local con Docker: `npx supabase start` y `npx supabase db reset` aplican las migraciones y el `seed.sql`. Los archivos de `tests/support/*.sql` comprueban las funciones de la base.

## 5. Volver a publicar desde cero

El orden importa: primero la base, después el sitio, al final el keepalive. Los nombres de los menús de Supabase y Cloudflare pueden haber cambiado; lo que no cambia es qué hay que cargar.

### 5.1. Base de datos en Supabase

1. Entrar a [supabase.com](https://supabase.com) y crear un proyecto nuevo en el plan gratuito. Elegir la región más cercana a los invitados y guardar la contraseña de la base en un lugar privado.
2. Abrir el "SQL Editor" y pegar, **de a una y en este orden**, las migraciones de `supabase/migrations/`. El orden es el del nombre del archivo:

   | Orden | Archivo | Crea |
   |---|---|---|
   | 1 | `20261124000000_invitations.sql` | Tabla `invitations` y su acceso público |
   | 2 | `20261124000001_takedown_follows_event.sql` | Recalcula la fecha de baja si cambia el evento |
   | 3 | `20261124000002_rsvps.sql` | Confirmaciones de asistencia |
   | 4 | `20261124000003_gifts.sql` | Regalos y reservas |
   | 5 | `20261125000000_owners.sql` | Pantalla de los dueños y palabra clave |

   Si después se agregaron migraciones, van a continuación, siempre por orden de nombre.
3. Opcional: pegar `supabase/seed.sql` para tener invitaciones inventadas de prueba (`demo`, `demo-cerrada`, `demo-borrador`, `demo-baja`, `demo-error`). Conviene borrarlas antes de compartir una invitación real: `delete from public.invitations where slug in ('demo', 'demo-cerrada', 'demo-borrador', 'demo-baja', 'demo-error');`. Se nombran una por una para no borrar una invitación real cuyo slug empiece con `demo`.
4. Copiar de la configuración del proyecto la **URL** (`https://xxxx.supabase.co`) y la **clave pública** (empieza con `sb_publishable_`). Son los dos valores que usan la aplicación, Cloudflare y el keepalive.
5. Comprobar: en el SQL Editor, `select public.get_invitation('demo');` devuelve los datos de la demo si se cargó el seed.

Reglas:

- Una migración ya aplicada no se edita. Un cambio de estructura va en un archivo nuevo, con fecha posterior.
- La clave `service_role` (o "secret") no se copia a ningún lado.
- La palabra clave de los dueños usa la extensión `pgcrypto`, que Supabase trae activa. Si `set_owner_key` falla porque no encuentra `crypt`, activarla en la sección de extensiones de la base.

### 5.2. Sitio en Cloudflare Pages

1. Entrar a [dash.cloudflare.com](https://dash.cloudflare.com) → "Workers & Pages" → "Create" → pestaña **"Pages"** → conectar con GitHub y elegir este repositorio. El asistente de "Workers" pide un "API Token" y no sirve para este proyecto.
2. Cargar:

   | Campo | Valor |
   |---|---|
   | Project name | `invitaciones-digitales` (si está tomado, Cloudflare le agrega un sufijo) |
   | Production branch | `main` |
   | Framework preset | Vite |
   | Build command | `npm run build` |
   | Build output directory | `dist` |

3. En las variables de entorno, para producción y para vista previa:

   | Variable | Valor |
   |---|---|
   | `VITE_SUPABASE_URL` | URL del proyecto de Supabase |
   | `VITE_SUPABASE_ANON_KEY` | Clave pública |
   | `NODE_VERSION` | `24` |

4. Guardar y esperar el primer despliegue. La dirección queda como `https://<project-name>.pages.dev`.
5. Comprobar desde un celular: `/demo` muestra la invitación de prueba, y recargar la página en `/demo/regalos` sigue funcionando.

Desde ese momento, cada cambio integrado en `main` vuelve a publicar el sitio y cada rama subida genera su propio enlace de vista previa. Si se cambian las variables de entorno, hay que volver a desplegar para que tomen efecto.

### 5.3. Keepalive

Supabase pausa los proyectos gratuitos con poca actividad durante 7 días. La tarea `keepalive` lo evita mientras haya una invitación publicada.

1. En GitHub → Settings → Secrets and variables → Actions → pestaña **Variables** (no Secrets), cargar:

   | Variable | Valor |
   |---|---|
   | `SUPABASE_URL` | URL del proyecto nuevo |
   | `SUPABASE_ANON_KEY` | Clave pública nueva |
   | `KEEPALIVE_UNTIL` | Fecha `AAAA-MM-DD` de baja de la última invitación publicada |

2. En la pestaña Actions → `keepalive`: "Enable workflow" si está apagada, y "Run workflow" para probarla. Tiene que terminar en verde.

Pasada la fecha `KEEPALIVE_UNTIL`, la tarea deja de consultar la base y Supabase la pausa sola. Un proyecto pausado se puede reactivar desde la pantalla de Supabase durante un tiempo limitado (1 año según su documentación al cerrar este repositorio); después solo se puede descargar el respaldo.

## 6. Reutilizar el diseño que ya existe

Otra invitación de baby shower con el estilo `sage-geese` **no necesita código nuevo**: se cargan sus datos en Supabase. Los pasos completos están en la skill [`create-invitation`](../../.github/skills/create-invitation/SKILL.md). En resumen:

1. Escribir la spec de invitación con el molde [`invitation.md`](../specs/_templates/invitation.md) y aprobarla.
2. Armar un archivo SQL **fuera del repositorio** con los datos reales y pegarlo en el SQL Editor. El modelo es `supabase/seed.sql`:

   ```sql
   insert into public.invitations (
     slug, template_key, theme_key, status, event_at, timezone,
     rsvp_closes_at, expected_guests,
     preview_title, preview_description, preview_image_url, content, features
   ) values (
     'mi-evento', 'baby-shower', 'sage-geese', 'draft',
     '2027-06-12 16:00:00-03', 'America/Argentina/Buenos_Aires',
     '2027-06-11 23:59:00-03', 40,
     'Título del link', 'Descripción corta', '/og/sage-geese-frame.jpg',
     '{"babyName": "...", "hosts": "...", "message": "...", "endTime": "18:30",
       "closing": "...",
       "location": {"address": "...", "mapsUrl": "...", "notes": ["..."]},
       "rsvp": {"closedMessage": "...", "contactMessage": "..."},
       "gifts": {"intro": "..."}}',
     '{countdown,map,gifts,rsvp}'
   );

   insert into public.gifts (invitation_id, position, name, description, max_reservations)
   select i.id, g.position, g.name, g.description, g.max_reservations
   from public.invitations i,
     (values
       (1, 'Manta de algodón', null, 1),
       (2, 'Pañales', 'Talle P', 5)
     ) as g (position, name, description, max_reservations)
   where i.slug = 'mi-evento';
   ```

   Los campos de `content` que entiende cada plantilla están en [templates.md](../product/templates.md). Los que faltan no se muestran.
3. Cargar la palabra clave de los dueños: `select public.set_owner_key('mi-evento', '<palabra clave>');`, reemplazando `<palabra clave>` por una propia de esta invitación (no copiar la del ejemplo ni la de la demo). Se les pasa por un canal privado.
4. Probarla. Un borrador no se ve desde la web: para revisarla hay que pasarla a `published` con un slug que todavía no se haya compartido, o probar en una base local.
5. Probar con invitados de prueba (confirmar, elegir y quitar regalos), borrar esas pruebas y publicar: `update public.invitations set status = 'published' where slug = 'mi-evento';`.
6. Actualizar `KEEPALIVE_UNTIL` a la fecha de baja de esta invitación solo si es posterior al valor actual (si no, otra invitación publicada se quedaría sin keepalive) y anotar la invitación en el índice de [docs/specs/README.md](../specs/README.md).

Qué se puede cambiar solo con datos: textos, fecha y horario, ubicación, regalos y sus cupos, regalos por persona, fechas de cierre, funcionalidades activas, aporte en dinero y la vista previa del link.

## 7. Armar un diseño nuevo

Primero decidir qué es, porque cambia el tamaño del trabajo:

| Pedido | Qué es | Trabajo |
|---|---|---|
| Mismo tipo de evento con otro aspecto (otros colores, otras ilustraciones) | Un **estilo** nuevo | Chico: no toca estructura ni lógica |
| Otro tipo de evento u otra estructura de secciones | Una **plantilla** nueva con su primer estilo | Grande: componentes nuevos |

Los dos casos llevan spec larga y siguen la skill [`create-template`](../../.github/skills/create-template/SKILL.md). Antes de escribir código se registran en [templates.md](../product/templates.md).

### 7.1. Un estilo nuevo para `baby-shower`

Tomando `sage-geese` como modelo, para un estilo `<estilo>`:

| Paso | Archivo |
|---|---|
| Guía de estilo: paleta, tipografía, ilustraciones | `docs/guias/baby-shower/<estilo>.md` (modelo: [sage-geese.md](baby-shower/sage-geese.md)) |
| Colores y tipografías como variables CSS bajo `[data-theme='<estilo>']` | `src/templates/baby-shower/themes/<estilo>/theme.css` |
| Tipografías que se cargan | `src/templates/baby-shower/themes/<estilo>/fonts.ts` |
| Ilustraciones como componentes | `src/templates/baby-shower/themes/<estilo>/illustrations.tsx` |
| Imágenes finales, en WebP | `assets/images/templates/baby-shower/<estilo>/` |
| Origen y licencia de cada imagen y tipografía | [ASSET_SOURCES.md](ASSET_SOURCES.md) |
| Registrar las 6 ilustraciones del estilo | `src/templates/baby-shower/themes/index.ts` |
| Habilitar el `theme_key` | Lista `themes` de `baby-shower` en `src/templates/registry.ts` |
| Imagen para la vista previa del link | `public/og/` |

El estilo tiene que definir las mismas variables CSS que `sage-geese` y las mismas 6 ilustraciones (`coverArt`, `presentationArt`, `titleFrame`, `giftsArt`, `fundArt`, `closingArt`). Una combinación que no esté en `registry.ts` muestra un mensaje de error, no otra plantilla.

Al terminar, comprobar que `sage-geese` sigue viéndose igual.

### 7.2. Una plantilla nueva

1. Crear `src/templates/<tipo>/` con su componente principal, sus secciones, su lector de datos (modelo: `src/templates/baby-shower/content.ts`) y su carpeta `themes/`.
2. Usar las funcionalidades que ya existen en `src/features/` (confirmación, regalos, cuenta regresiva, ubicación). La plantilla solo compone la parte visual y no consulta Supabase.
3. Registrarla en `src/templates/registry.ts` con su `template_key`, sus estilos y, si tiene regalos, su pantalla `giftsPage`.
4. Agregar su primer estilo con los pasos de 7.1.
5. Documentar sus campos de `content` en [templates.md](../product/templates.md) y actualizar [project-structure.md](../architecture/project-structure.md).

La base de datos no cambia: `template_key` y `theme_key` son texto libre y `content` es un JSON. Solo hace falta una migración nueva si la plantilla necesita una funcionalidad que hoy no existe.

### 7.3. Ilustraciones

- Las de `sage-geese` se generaron con IA (Gemini). Llegan en JPG con fondo blanco: se limpian con ImageMagick (relleno desde la esquina y `-trim`) y se pasan a WebP.
- Ningún recurso entra al repositorio sin figurar en [ASSET_SOURCES.md](ASSET_SOURCES.md) con su licencia.
- No se suben capturas de diseños de terceros: el repositorio es público. La referencia se describe con texto en la guía de estilo.

## 8. Cerrar un evento

Se hace después del evento. Desde la fecha de baja (`takedown_on`, 7 días después del evento si no se cargó otra) la invitación ya muestra sola "Esta invitación ya no está disponible", pero los datos de invitados siguen en la base hasta borrarlos a mano.

1. **Sacar la lista para los dueños**, en el SQL Editor (el resultado se puede descargar como CSV):

   ```sql
   -- Confirmaciones
   select r.guest_name as nombre,
          case when r.attending then 'Asiste' else 'No asiste' end as respuesta
   from public.rsvps r
   join public.invitations i on i.id = r.invitation_id
   where i.slug = '<slug>'
   order by r.attending desc, r.guest_name;

   -- Regalos y quién los eligió
   select g.name as regalo, g.description as detalle,
          coalesce(r.guest_name, gr.giver_name) as quien
   from public.gifts g
   join public.invitations i on i.id = g.invitation_id
   left join public.gift_reservations gr on gr.gift_id = g.id
   left join public.rsvps r on r.id = gr.rsvp_id
   where i.slug = '<slug>'
   order by g.position, quien;
   ```

2. **Dar de baja y borrar los datos de invitados:**

   ```sql
   update public.invitations set status = 'archived' where slug = '<slug>';

   delete from public.rsvps
   where invitation_id = (select id from public.invitations where slug = '<slug>');

   delete from public.gift_reservations
   where gift_id in (
     select g.id from public.gifts g
     join public.invitations i on i.id = g.invitation_id
     where i.slug = '<slug>'
   );
   ```

   Para borrar la invitación entera con sus regalos: `delete from public.invitations where slug = '<slug>';`.
3. Marcar la invitación como "dada de baja" en el índice de [docs/specs/README.md](../specs/README.md).

### Apagar todo

Si el proyecto se va a dejar quieto. Borrar el proyecto de Supabase borra **todas** las invitaciones, incluidos los borradores de otros eventos: antes, comprobar con `select slug, status from public.invitations;` que no quede ninguna que haga falta, o guardar sus datos fuera del repositorio.

1. **GitHub:** Actions → `keepalive` → "Disable workflow".
2. **Cloudflare:** "Workers & Pages" → el proyecto → Settings → "Delete project". Borra el sitio y todos sus despliegues.
3. **Supabase:** configuración del proyecto → General → "Delete project". Borra la base con todos sus datos y respaldos; no se puede deshacer.
4. Anotar el cierre en [MEMORY.md](../../MEMORY.md) y en [deployment.md](../architecture/deployment.md).

Borrar todo no pierde nada que no se pueda rehacer con la sección 5. Lo único irrecuperable son los datos, y por eso la lista del paso 1 se saca antes.

## 9. Cosas a tener en cuenta al volver

- **Las dependencias van a estar viejas.** Antes de cambiar nada, comprobar que el repositorio compila tal cual (`npm install`, `npm test`, `npm run build`). Actualizar versiones es un trabajo aparte, en su propia rama.
- **Los planes gratuitos cambian.** Revisar los límites vigentes de Supabase y de Cloudflare Pages antes de prometer una fecha. El plan gratuito de Supabase limita la cantidad de proyectos activos y no garantiza disponibilidad.
- **Los links viejos no vuelven.** Las invitaciones ya compartidas apuntaban al sitio anterior. Si importa mantener una dirección estable, hace falta un dominio propio, que tiene costo y por lo tanto se consulta antes.
- **Los navegadores de los invitados recuerdan cosas.** La portada recuerda que el sobre ya se abrió y el formulario recuerda la respuesta. Para probar como invitado nuevo, usar una ventana de incógnito.
- **Datos reales, siempre fuera del repositorio.** Nombres, direcciones, slugs reales y palabras clave se cargan directo en Supabase. El repositorio es público.
- **La seguridad está en la base.** Las tablas no tienen permisos para el público: todo pasa por funciones que validan. Una función nueva tiene que seguir el mismo criterio y probarse sin sesión.
- **Un cambio en lo compartido afecta a todas las invitaciones publicadas.** Va en su propio pull request.
- **GitHub apaga las tareas programadas** de un repositorio público tras 60 días sin actividad. Al volver, revisar que `keepalive` esté encendida.
- **Zona horaria.** Las fechas de las invitaciones se cargan con su desfase (`-03`) y su `timezone`; los cierres automáticos se calculan con esa zona.
- **Costo 0.** Cualquier servicio, dependencia o dominio que pueda generar un gasto se consulta antes.

## 10. Lista rápida para retomar

- [ ] Leer `AGENTS.md`, `MEMORY.md` y esta guía.
- [ ] `npm install`, `npm test` y `npm run build` pasan.
- [ ] Proyecto nuevo en Supabase con las migraciones aplicadas en orden.
- [ ] Sitio nuevo en Cloudflare Pages con sus tres variables.
- [ ] `/demo` se ve bien desde un celular.
- [ ] Variables del keepalive actualizadas y tarea encendida.
- [ ] `deployment.md` y `MEMORY.md` con la dirección nueva del sitio.
- [ ] Spec de la invitación o del diseño nuevo aprobada antes de escribir código.
