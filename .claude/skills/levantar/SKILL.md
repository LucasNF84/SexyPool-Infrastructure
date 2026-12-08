---
name: levantar
description: Cómo levantar SexyPool en local (base PostgreSQL + storage S3 en Docker desde SexyPool-Infrastructure, la API de SexyPool-Backend y el sitio de SexyPool-Frontend) y resolver los errores típicos al arrancar. Usar cuando pidan levantar, correr, arrancar o reiniciar el sitio, la API o el servidor, probar un cambio en el navegador, cuando `npm run dev` falle con "No se pudo arrancar", cuando el sitio diga que la API no responde, o cuando no carguen las portadas, fotos o videos.
---

# Levantar SexyPool en local

Son tres repos, uno al lado del otro:

| Repo | Qué levanta | Dirección |
|---|---|---|
| `SexyPool-Infrastructure` | Base (`sexypool-db`, PostgreSQL, :5433) y storage (`sexypool-storage`, SeaweedFS con API S3, :8333) | — |
| `SexyPool-Backend` | API (Node + Express) | http://localhost:3000/api |
| `SexyPool-Frontend` | Sitio + proxy de `/api` a la API | **http://localhost:5173** ← la que se abre |
| `SexyPool-NotificationService` | Notificaciones: campana, emails y push (NestJS, esquema `notifier`, colas en Redis) | http://localhost:3200/api/v1 |

La API no arranca sin la base y el storage. El sitio arranca solo, pero sin la API no muestra nada (ni las reglas de
negocio: vienen de `/api/config.js`).

El notificador también es opcional: sin él el sitio funciona, la campana responde 503 y los avisos esperan en
`notification_outbox` hasta que arranque (`npm install && npm run dev` en SexyPool-NotificationService). Los emails no
salen a internet: se ven en Mailpit, **http://localhost:8025**. Infrastructure levanta Redis (:6381) y Mailpit con
el mismo `docker compose up -d`.

## Pasos (desarrollo)

```bash
cd SexyPool-Infrastructure
docker compose up -d          # base + storage (si ya estaban, no hace nada)

cd ../SexyPool-Backend
npm install                   # solo la primera vez o si cambió package.json
npm run seed                  # opcional: vuelve la base a los datos ficticios (borra lo que haya)
npm run dev                   # API en :3000, se reinicia al cambiar código

cd ../SexyPool-Frontend
npm run dev                   # sitio en :5173 (sin npm install: no tiene dependencias)
```

Al arrancar bien, la API muestra `API de SexyPool en http://localhost:3000/api` (la primera vez también
`Bucket creado: …` para `sexypool-public`, `sexypool-content` y `sexypool-kyc`) y el front
`Sitio de SexyPool en http://localhost:5173 (API: http://localhost:3000)`.

Para correrlo desde Claude Code sin pisar lo que tenga abierto el usuario: API con `PORT=3100 node src/index.js` y
front con `PORT=5174 API_URL=http://localhost:3100 node dev-server.js`, los dos en segundo plano, y apagarlos al terminar.

## Todo en Docker

```bash
cd SexyPool-Infrastructure && docker compose --profile gateway up -d
cd ../SexyPool-Backend     && docker compose up -d --build
cd ../SexyPool-Frontend    && docker compose up -d --build
```

Sitio y API en http://localhost:8080 (gateway). Seed con la API en Docker: `docker exec sexypool-backend node src/seed.js`.
Después de cambiar código hay que volver a hacer `docker compose up -d --build` en ese repo.

## Cuentas de demo

Contraseña `demo1234`: `fan.demo`, `fan.oro`, `valentina.rose` (creadora) y `admin.demo` (administración: ve los
documentos KYC por `/api/admin/creators/:id/kyc`). Creadoras y admin piden 2FA: el código viene en la respuesta de
`/api/auth/login` como `devCode` y sale en la consola de la API. Si `admin.demo` no existe, la base es vieja: `npm run seed`.

## Si algo falla

| Síntoma | Causa y arreglo |
|---|---|
| `No se pudo arrancar. ¿Están corriendo la base y el storage…?` | Falta un contenedor. En SexyPool-Infrastructure: `docker compose up -d` y `docker ps` (tienen que estar `sexypool-db` y `sexypool-storage`). Si Docker Desktop está cerrado, abrirlo primero. |
| El sitio muestra error o `/api/...` da 502 "La API no responde" | La API no está corriendo, o corre en otro puerto: levantarla, o arrancar el front con `API_URL=http://localhost:<puerto>`. |
| `TOKEN_PACKS is not defined` (u otra constante de config) en la consola del navegador | Mismo caso: `/api/config.js` no cargó porque la API no responde. |
| `No se pudo conectar al storage (http://localhost:8333)` | El storage no está o todavía está arrancando (la API reintenta ~10 s). `docker logs sexypool-storage`. |
| `AccessDenied` al subir o al crear buckets | Las credenciales no coinciden con `SexyPool-Infrastructure/storage/s3.json`. Si se editó ese archivo: `docker compose restart storage`. |
| `network sexypool-network declared as external, but could not be found` | Se levantó Backend o Frontend en Docker antes que Infrastructure: primero `docker compose up -d` en Infrastructure. |
| `container name "/sexypool-db" is already in use` | Hay contenedores de otro proyecto de Compose con ese nombre. `docker rm -f sexypool-db sexypool-storage` (los datos están en los volúmenes, no se pierden) y volver a levantar. |
| Puerto 3000 o 5173 ocupado | Ya hay uno corriendo: usarlo, o levantar otro con `PORT=…` (y en el front `API_URL`). |
| No se ven las portadas o el contenido | Abrir en el navegador la URL de la imagen (`http://localhost:8333/sexypool-public/…`). Si da 404, el archivo no está en el storage: datos viejos → `npm run storage:import`, o `npm run seed`. Con la API en Docker, `S3_PUBLIC_URL` tiene que ser una dirección que vea el navegador (por defecto `http://localhost:8333`). |
| La campana dice "Las notificaciones no están disponibles" | El notificador no está corriendo (:3200). Levantarlo; los avisos pendientes salen solos. |
| No llegan emails | Mirar Mailpit (http://localhost:8025) y `GET /api/v1/admin/deliveries` del notificador (columna `reason`). Si dice `channel_not_configured`, falta `SMTP_HOST`. |
| Archivo queda en "processing" | La cola corre en el mismo proceso de la API: mirar su consola (`No se pudo procesar…`). Al reiniciarla se retoman los pendientes. |
| La subida de un archivo falla en el navegador | El navegador sube directo a `localhost:8333`: el storage tiene que estar levantado. Volver a elegir el mismo archivo retoma desde donde quedó. |
| Contenido del pool da 404 | `/api/media/:id` devuelve 404 si el usuario no tiene acceso al pool (es intencional). Probar con la creadora dueña. |

## Datos

- Base: volumen `sexypool_sexypool-data`. Storage: volumen `sexypool_sexypool-storage`. `docker compose down` los
  conserva; `docker compose down -v` los **borra** (preguntar antes de usarlo).
- `npm run seed` vacía la base pero no el storage: quedan archivos huérfanos, no molestan.
- Variables de la API (`S3_*`, `DATABASE_URL`, `PORT`, `KYC_ENC_KEY`): `SexyPool-Backend/.env.example`.
