# Despliegue

> **Estado: live.** La demo está publicada y verificada el 2026-11-30. Front en
> https://symphoniac-demo.vercel.app (Vercel) y API en
> https://symphoniac-api.onrender.com (Render, perfil `demo`) sobre Neon
> PostgreSQL 17. Lo que sigue describe el deploy en uso y sus límites.

## Objetivo

La demo publicada de solo lectura usa tres servicios:

| Pieza | Plataforma | Rol |
|---|---|---|
| Base de datos | Neon (PostgreSQL) | Datos del catálogo |
| Backend | Render (Docker) | API Spring Boot |
| Frontend | Vercel (Vite) | SPA estática |

El frontend queda en un dominio distinto del backend, así que CORS y las URLs
absolutas de API e imágenes son parte central de la configuración.

## Neon

Configuración en uso:

1. Proyecto con base `symphoniac` en PostgreSQL 17.
2. `backend/db/schema.sql` y `backend/db/seed.sql` aplicados. El backend usa
   `ddl-auto=validate` y no crea tablas.
3. Conexión pooled (`-pooler`) con `sslmode=require`.
4. `DB_URL`, `DB_USER` y `DB_PASSWORD` como variables del backend, nunca en el
   repo.

Límites observados:

- El plan free suspende la base por inactividad; el primer acceso puede tardar.
- La cadena directa y la pooled no son intercambiables sin probar.
- El seed es de demo; no hay migraciones incrementales.
- Conviene un backup o un dump antes de cambios de esquema.

## Render

Configuración en uso:

1. Web Service Docker desde el repositorio, con root `backend` y
   `backend/Dockerfile`.
2. Variables: `DB_URL`, `DB_USER`, `DB_PASSWORD`, `CORS_ALLOWED_ORIGINS`,
   `UPLOAD_DIR`, `SPRING_PROFILES_ACTIVE=demo` y `JAVA_OPTS`. No se fija `PORT`:
   Render lo inyecta.
3. Health check: `GET /api/instrumentos` (200).
4. El contenedor arranca con el esquema ya aplicado en Neon.

Límites observados:

- El plan free duerme el servicio; el cold start es aceptado y no se usa
  keep-warm.
- El filesystem es efímero: un upload se pierde en un redeploy. La demo ya
  deshabilita la subida, así que no es un requisito funcional; si se quisiera
  persistir, haría falta un disco o almacenamiento externo.
- El contenedor corre como usuario no root y escucha en el `PORT` inyectado.
- La memoria y el tiempo de build del plan free están acotados.

## Cold start, snapshot y logs

El backend free se suspende por inactividad y el primer request puede tardar
hasta ~60 segundos. El frontend espera 8 segundos; si la API no responde, usa el
snapshot estático de `frontend/src/data/demoSnapshot.json` (30 instrumentos y 5
categorías) y sus imágenes en `frontend/public/site/instruments/`. El snapshot
no se guarda en `localStorage` y se reemplaza automáticamente cuando el backend
conecta.

Logs esperables en la consola del navegador:

- `[symphoniac] Catálogo cargado desde el backend`: la API respondió.
- `[symphoniac] Backend no disponible; usando snapshot estático`: se activó el
  fallback tras 8 segundos o por error de red/HTTP/JSON.
- `[symphoniac] Backend conectado; catálogo actualizado desde el backend`: el
  backend despertó y reemplazó el snapshot.
- `[symphoniac] Error al conectar con el backend`: detalle del fallo; los
  reintentos siguen cada 15 segundos mientras se muestra el snapshot.

## Vercel

Configuración en uso:

1. Proyecto importado desde el repo con root en `frontend`.
2. Framework: Vite. Build: `npm run build`. Output: `dist`.
3. Variables de entorno de build:
   - `VITE_API_URL=https://symphoniac-api.onrender.com/api`
   - `VITE_IMAGES_URL=https://symphoniac-api.onrender.com/images`
   - `VITE_DEMO=true`
4. El rewrite de SPA ya está versionado en `frontend/vercel.json` para que
   `/productos`, `/admin` y `/instrumento/:id` no devuelvan 404 al refrescar:

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

5. Cada cambio de una `VITE_*` exige redeploy: se hornean en el bundle.

Límites observados:

- Sin rewrite, un refresh en una ruta interna devuelve 404.
- `VITE_DEMO=true` es lo que activa el overlay local; si falta, la demo intenta
  escribir contra el backend y recibe 405.
- El frontend estático no tiene SSR ni SEO de contenido; no es el objetivo.

## CORS

`CORS_ALLOWED_ORIGINS` del backend incluye el origen exacto de Vercel
(`https://symphoniac-demo.vercel.app`) y, si se agrega un dominio propio, también
ese. `WebConfig` habilita credenciales, así que no se puede usar `*`. El origen
de preview de Vercel cambia por deploy; si se prueba una preview, hay que
agregarla o usar el dominio estable.

## Límites de los planes free

| Servicio | Límite esperado | Impacto |
|---|---|---|
| Neon free | Suspensión por inactividad, conexiones limitadas | Primer request lento; cuidar el pool |
| Render free | Suspensión por inactividad, CPU/memoria acotadas | Cold start; sin keep-warm |
| Vercel Hobby | Builds y bandwidth acotados | Suficiente para una demo de portfolio |

Los valores exactos dependen del plan vigente. No se promete disponibilidad ni
rendimiento de producción.

## Rollback

- **Vercel:** promover un deployment anterior desde el panel.
- **Render:** volver a un deploy anterior de la imagen o al commit previo.
- **Neon:** restaurar desde un backup o aplicar un dump previo; el esquema y el
  seed están versionados en `backend/db/`.
- Después de un rollback, verificar health, `GET /api/instrumentos` (30),
  `/images/<archivo>` (200), CORS y refresh de una ruta interna.

## Checklist de verificación

- [x] Neon creado; `schema.sql` y `seed.sql` aplicados.
- [x] Backend en Render con variables y perfil `demo`.
- [x] `GET https://symphoniac-api.onrender.com/api/instrumentos` responde 200 con 30.
- [x] `GET https://symphoniac-api.onrender.com/images/acoustic-guitar.jpg` responde 200.
- [x] Frontend en Vercel con `VITE_*` absolutas y `VITE_DEMO=true`.
- [x] CORS permite el origen de Vercel.
- [x] Refresh de `/productos` y `/admin` no da 404.
- [x] Escritura directa a la API responde 405.
- [x] Chip "Demo" visible y cambios guardados en `localStorage`.
- [x] URL pública agregada al README y a la ficha del proyecto.
- [x] Verificación manual del deploy real (2026-11-30): front 200; API 200 con 30
  instrumentos y 5 categorías; `POST` 405.

La demo está publicada; el checklist combina la verificación del 2026-11-30
(front, API y `POST` 405) con la del 2026-11-27 (imágenes, CORS y rutas SPA). Ver
[configuration.md](configuration.md) para las variables y
[troubleshooting.md](troubleshooting.md) para los errores esperables.
