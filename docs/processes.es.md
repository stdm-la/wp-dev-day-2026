> Espejo en español de docs/processes.md. Fuente de verdad: la versión en inglés; si difieren, prevalece el inglés. Sincronizado en el commit este PR.

# Procesos

El inglés es la fuente de verdad. Espejo en español: este archivo (`processes.es.md`).

Este índice describe cómo está armado el repositorio `stdm-la/wp-dev-day-2026` y cómo su historial registra los cambios. No añade un flujo que el repositorio no haya usado.

## Propósito y alcance

STDM ([stdm-la.com](https://stdm-la.com), Costa Rica) trabaja en tres verticales: TI, Marketing Digital y Soporte Técnico. Este repositorio pertenece a la organización de GitHub `stdm-la`. Qué vertical es dueña es **TBD: pendiente de confirmación por STDM**.

En el árbol, el proyecto es el andamiaje de Create T3 App llamado `wp-dev-day-2026` (`ct3aMetadata.initVersion` `7.40.0`). La descripción en GitHub es `Repository builded on WordPress Dev Day 2026`. El objetivo del producto más allá de ese andamiaje es **TBD: pendiente de confirmación por STDM**. El [README raíz](../README.md) (espejo: [README.es.md](../README.es.md)) recoge el stack, el historial de un solo commit y los comandos que existen.

Estas notas de proceso cubren:

- Qué hay en el repositorio y cómo se instala un clon.
- Cómo han funcionado hasta ahora las ramas y los pull requests, según el historial de git y la configuración del repositorio en GitHub.
- Dónde vive cada proceso escrito.

No cubren un despliegue a producción, un pipeline de CI ni una suite de pruebas automatizadas. Eso no está configurado en el repositorio. Véase [Seguimientos conocidos](#seguimientos-conocidos).

## Preparación del repositorio

- Remoto canónico: `https://github.com/stdm-la/wp-dev-day-2026.git`
- Rama por defecto: `main`
- Visibilidad: pública. El repositorio no está archivado.
- Gestor de paquetes: `pnpm@10.29.3`, lockfile `pnpm-lock.yaml`
- Instalación local, archivo de entorno, scripts de base de datos, servidor de desarrollo, typecheck y Biome: [puesta en marcha local](processes/local-setup.md) (espejo: [local-setup.es.md](processes/local-setup.es.md))

`package.json` no declara `engines`. Next.js fijado en `15.5.12` declara `node: ^18.18.0 || ^19.8.0 || >= 20.0.0`. Una versión estándar de Node.js para STDM es **TBD: pendiente de confirmación por STDM**.

No hay directorio `.github/`, ni archivo `CONTRIBUTING`, ni plantilla de pull request, ni archivo `CODEOWNERS`.

## Flujo de ramas y pull requests

Observado en el historial de git y en el objeto del repositorio de GitHub (leído al escribir esta página):

- `main` es la rama por defecto y la única rama que existía antes de este conjunto de documentación. Su punta era `df99ec7` (`Initial commit`, Oscar Aleman `<oscar.aleman@stdm-la.com>`, 2026-02-21 10:32:52 -0600). Ese commit no tiene padre.
- GitHub, leído el 2026-12-08, informó `main` como no protegida. Las comprobaciones de estado requeridas estaban desactivadas. No había contextos de comprobación configurados.
- En esa lectura, los pull requests en estado `all` eran una lista vacía, y el conteo de issues del repositorio era 0.
- La configuración de merge que GitHub informó en esa lectura: se permiten squash, merge commit y rebase (`allow_squash_merge`, `allow_merge_commit` y `allow_rebase_merge` eran true). El auto-merge estaba desactivado. Borrar la rama de origen al fusionar estaba desactivado. `pull_request_creation_policy` era `all`.
- No hay flujos de GitHub Actions definidos (`total_count` 0 en esa lectura), así que un pull request no tiene un archivo de workflow en el repositorio que ejecutar.

El repositorio no registra un revisor obligatorio, un patrón de nombres de rama ni una regla de que los cambios deban pasar por un pull request. El único cambio en `main` se confirmó ahí de forma directa. La política continua de ramas y revisión es **TBD: pendiente de confirmación por STDM**.

## Mapa de procesos

| Proceso | Documento | En el repositorio |
| --- | --- | --- |
| Puesta en marcha local (instalación, entorno, scripts de base de datos, servidor de desarrollo, `typecheck`, Biome) | [processes/local-setup.md](processes/local-setup.md) | Scripts en `package.json`; entorno de ejemplo en `.env.example`; esquema en `src/env.js` |
| Integración continua | — | No hay archivos de workflow. `total_count` de GitHub Actions es 0. |
| Despliegue | — | No hay `Dockerfile`, `vercel.json`, `netlify.toml` ni otro manifiesto de deploy. `.gitignore` lista `.vercel`. Los comentarios de `next.config.js` mencionan `SKIP_ENV_VALIDATION` para builds de Docker. |
| Pruebas automatizadas | — | No hay script `test`. No hay archivos de prueba. No hay dependencia de runner de pruebas en `package.json`. |

`pnpm typecheck` y `pnpm check` son los scripts de verificación que existen y que no escriben archivos. Forman parte de la [puesta en marcha local](processes/local-setup.md).

## Seguimientos conocidos

Ningún documento de este repositorio estaba solo en español cuando se añadió este conjunto, así que ninguno quedó sin traducir. El `README.md` raíz anterior era el predeterminado en inglés de Create T3 App; se reemplazó por el README en inglés, y [README.es.md](../README.es.md) es el espejo del texto nuevo.

Puntos que el árbol no cierra:

- Propósito del producto, y qué vertical de STDM es dueña del repositorio. **TBD: pendiente de confirmación por STDM.**
- Cómo se relaciona la descripción de GitHub (`Repository builded on WordPress Dev Day 2026`) con el andamiaje de Create T3 App. El código no tiene archivos de WordPress. **TBD: pendiente de confirmación por STDM.**
- La política de ramas, revisión y merge a usar después del commit inicial. **TBD: pendiente de confirmación por STDM.**
- Una versión de Node.js a estandarizar, más allá del rango `engines` que declara Next.js `15.5.12` fijado en el lockfile. **TBD: pendiente de confirmación por STDM.**
- Dónde se emiten el client id y el secret de OAuth de GitHub, y qué lista de callback URLs de la app OAuth de GitHub es la autoritativa. El código fija `redirectURI` en `http://localhost:3000/api/auth/callback/github`. **TBD: pendiente de confirmación por STDM.**
- Qué comando de base de datos debe ejecutar un clon nuevo. Existen `db:generate`, `db:migrate`, `db:push` y `db:studio`. No hay un directorio de migraciones en el repositorio. **TBD: pendiente de confirmación por STDM.**
- Si `tablesFilter: ["wp-dev-day-2026_*"]` en `drizzle.config.ts` es intencional. Las tablas del esquema se llaman `post`, `user`, `account`, `session` y `verification`. `src/server/db/schema.ts` contiene el comentario `Multi-project schema prefix helper` y no define un helper de prefijo. **TBD: pendiente de confirmación por STDM.**
- Si `@auth/drizzle-adapter` debe permanecer en `dependencies`. Está declarado y no se importa bajo `src/`. **TBD: pendiente de confirmación por STDM.**
- `better-auth@1.4.18` en el lockfile declara un peer opcional `drizzle-kit: >=0.31.4`. La devDependency directa fija `drizzle-kit` en `0.30.6`. Si esa diferencia importa es **TBD: pendiente de confirmación por STDM.**
- Si el inicio de sesión con correo y contraseña forma parte del producto. `emailAndPassword.enabled` es `true` en `src/server/better-auth/config.ts`. `src/app/page.tsx` solo muestra el inicio de sesión con GitHub. **TBD: pendiente de confirmación por STDM.**
- Integración continua, un destino de despliegue y un runner de pruebas automatizadas. Ninguno está configurado. **TBD: pendiente de confirmación por STDM.**
- Una licencia. El objeto del repositorio en GitHub tiene `license: null`, y el árbol no tiene archivo de licencia. **TBD: pendiente de confirmación por STDM.**
- Cuándo ejecutar `pnpm check:write` o `pnpm check:unsafe`. Ambos pueden editar archivos. **TBD: pendiente de confirmación por STDM.**
