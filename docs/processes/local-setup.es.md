> Espejo en español de docs/processes/local-setup.md. Fuente de verdad: la versión en inglés; si difieren, prevalece el inglés. Sincronizado en el commit este PR.

# Puesta en marcha local

El inglés es la fuente de verdad. Espejo en español: este archivo (`local-setup.es.md`).

Esta página lista los comandos de instalación, ejecución y comprobación que define `package.json`, y las variables de entorno que definen `.env.example` y `src/env.js`. No añade un comando de pruebas. No hay script `test`.

STDM ([stdm-la.com](https://stdm-la.com), Costa Rica) es dueña de la organización `stdm-la` que aloja este repositorio. Qué vertical (TI, Marketing Digital o Soporte Técnico) es dueña del estándar de puesta en marcha local es **TBD: pendiente de confirmación por STDM**.

## Requisitos

- Git.
- pnpm `10.29.3`, el valor de `packageManager` en `package.json`. El lockfile es `pnpm-lock.yaml`. No hay `package-lock.json` ni `yarn.lock`.
- Una versión de Node.js aceptada por Next.js fijado en `15.5.12`: `^18.18.0 || ^19.8.0 || >= 20.0.0` (`engines` de `next@15.5.12` en `pnpm-lock.yaml`). `package.json` no fija `engines`. La versión que STDM quiere que usen quienes contribuyen es **TBD: pendiente de confirmación por STDM**.

## Clon e instalación

```bash
git clone https://github.com/stdm-la/wp-dev-day-2026.git
cd wp-dev-day-2026
pnpm install
```

`pnpm install` es el paso de instalación que corresponde al lockfile confirmado. No es una entrada con nombre en `scripts`.

## Archivo de entorno

`.env.example` indica copiarlo a un `.env` ignorado por git y mantener los secretos fuera del archivo de ejemplo. `.gitignore` ignora `.env` y `.env*.local`.

Nombres en `.env.example`, y las reglas en `src/env.js`:

| Variable | Regla en `src/env.js` | Valor en `.env.example` |
| --- | --- | --- |
| `BETTER_AUTH_SECRET` | String obligatorio cuando `NODE_ENV` es `production`. Opcional en los demás casos. | vacío |
| `BETTER_AUTH_GITHUB_CLIENT_ID` | String obligatorio. | vacío |
| `BETTER_AUTH_GITHUB_CLIENT_SECRET` | String obligatorio. | vacío |
| `DATABASE_URL` | String de URL obligatorio (`z.string().url()`). | `file:./db.sqlite` |
| `NODE_ENV` | `development`, `test` o `production`. Valor por defecto `development`. | no figura en `.env.example` |

`emptyStringAsUndefined` es `true`, así que una cadena vacía no satisface un string obligatorio. `SKIP_ENV_VALIDATION` omite ese esquema cuando está definida (`src/env.js`). `next.config.js` importa `./src/env.js` y su comentario dice ejecutar `build` o `dev` con `SKIP_ENV_VALIDATION` para omitir la validación de entorno; el caso que ese comentario señala son los builds de Docker. No hay un Dockerfile en el repositorio.

`src/server/better-auth/config.ts` fija el `redirectURI` del proveedor de GitHub en `http://localhost:3000/api/auth/callback/github`. De dónde salen el client id y el secret de OAuth es **TBD: pendiente de confirmación por STDM**.

`emailAndPassword.enabled` es `true` en esa misma configuración. La página de inicio no muestra un formulario de correo y contraseña. Si esa bandera es intencional es **TBD: pendiente de confirmación por STDM**.

## Scripts de base de datos

`package.json` define:

```bash
pnpm db:generate  # drizzle-kit generate
pnpm db:migrate   # drizzle-kit migrate
pnpm db:push      # drizzle-kit push
pnpm db:studio    # drizzle-kit studio
```

`drizzle.config.ts` lee `env.DATABASE_URL`, usa el dialecto `sqlite` y apunta `schema` a `./src/server/db/schema.ts`. Fija `tablesFilter` en `["wp-dev-day-2026_*"]`. Las tablas de ese archivo de esquema son `post`, `user`, `account`, `session` y `verification`.

No hay un directorio de migraciones de Drizzle en el repositorio. `.gitignore` ignora `db.sqlite` (y `db.sqlite` bajo `prisma/`). El repositorio no dice cuál de los cuatro scripts debe ejecutar un clon nuevo. **TBD: pendiente de confirmación por STDM.**

## Servidor de desarrollo y scripts de producción

```bash
pnpm dev       # next dev --turbo
pnpm build     # next build
pnpm start     # next start
pnpm preview   # next build && next start
```

`dev` no pasa un puerto. El callback de GitHub en `src/server/better-auth/config.ts` usa el puerto `3000` en `localhost`.

`src/server/api/trpc.ts` aplica un middleware de tiempo en cada procedure. En desarrollo (`t._config.isDev`) ese middleware espera `Math.floor(Math.random() * 400) + 100` milisegundos antes de continuar, y escribe en el log `[TRPC] <path> took <ms>ms to execute`.

Rutas definidas en el código:

- `/` — `src/app/page.tsx`
- `/api/trpc/*` — `src/app/api/trpc/[trpc]/route.ts`
- `/api/auth/*` — `src/app/api/auth/[...all]/route.ts`

Esta documentación se escribió a partir del código. No es el registro de una ejecución local exitosa.

## Comprobaciones que existen

No hay script `pnpm test`, ni un archivo de pruebas en el repositorio, ni una dependencia de Jest, Vitest o Playwright en `package.json`. El lockfile nombra `vitest` solo como rango de peer opcional de `better-auth`, y `@playwright/test` solo como rango de peer opcional de `next`. Ninguno está registrado como paquete instalado en el lockfile.

```bash
pnpm typecheck   # tsc --noEmit
pnpm check       # biome check .
```

`pnpm check:write` y `pnpm check:unsafe` ejecutan Biome con `--write` (la variante unsafe también pasa `--unsafe`). Pueden modificar archivos. El repositorio no dice cuándo usarlos. **TBD: pendiente de confirmación por STDM.**

La configuración de Biome es `biome.jsonc` (formatter y reglas recomendadas del linter activas, incluida la regla de nursery `useSortedClasses` en nivel warn). `typecheck` usa `tsc --noEmit` con las opciones de `tsconfig.json` (`strict`, `noUncheckedIndexedAccess`, `checkJs`).
