# SexyPool - Infraestructura

Servicios compartidos de SexyPool: base de datos, storage de archivos y gateway. Las aplicaciones están en sus propios repos:

| Repo | Qué es | Desarrollo | Docker |
|---|---|---|---|
| **SexyPool-Infrastructure** (este) | PostgreSQL, storage S3 (SeaweedFS) y gateway nginx | — | `docker compose up -d` |
| **SexyPool-Backend** | API en Node + Express (`/api`) | `npm run dev` → :3000 | `sexypool-backend` |
| **SexyPool-Frontend** | Sitio en HTML + CSS + JS vanilla | `npm run dev` → :5173 | `sexypool-frontend` |

Los tres se clonan uno al lado del otro (`SexyPool-Backend`, `SexyPool-Frontend` y `SexyPool-Infrastructure` en la misma carpeta).

## Arquitectura

```
                 navegador
          ┌──────────┴───────────┐
          │ mismo origen         │ imágenes públicas, URLs firmadas
          ▼                      │ y subida de contenido en partes
   ┌──────────────┐              │
   │   gateway    │ :8080        │
   │   (nginx)    │              │
   └──┬────────┬──┘              │
  /api/        │ el resto        │
      ▼        ▼                 ▼
 ┌─────────┐ ┌──────────┐   ┌──────────┐
 │ backend │ │ frontend │   │ storage  │ :8333 (S3)
 │  :3000  │ │ (nginx)  │   │SeaweedFS │
 └──┬───┬──┘ └──────────┘   └──────────┘
    │   └──────────────────────────▲
    ▼
 ┌──────────┐
 │    db    │ :5433
 │ Postgres │
 └──────────┘
```

El sitio y la API se publican bajo **el mismo origen** para que la cookie de sesión (httpOnly) funcione sin CORS.
En Docker lo hace el gateway; en desarrollo, el `dev-server.js` del front (reenvía `/api` a la API).

## Desarrollo (lo habitual)

Requisitos: Docker Desktop y Node 20 o superior.

```bash
# 1. Base + storage
cd SexyPool-Infrastructure
docker compose up -d

# 2. API
cd ../SexyPool-Backend
npm install
npm run seed        # la primera vez: tablas + datos ficticios (borra lo que haya)
npm run dev         # http://localhost:3000/api

# 3. Sitio
cd ../SexyPool-Frontend
npm run dev         # http://localhost:5173  ← abrir este
```

## Todo en Docker

```bash
cd SexyPool-Infrastructure && docker compose --profile gateway up -d
cd ../SexyPool-Backend     && docker compose up -d --build
cd ../SexyPool-Frontend    && docker compose up -d --build
# http://localhost:8080
```

Para cargar los datos ficticios con la API en Docker: `docker exec sexypool-backend node src/seed.js`.

## Servicios

| Servicio | Contenedor | Puerto | Notas |
|---|---|---|---|
| PostgreSQL 16 | `sexypool-db` | 5433 | Usuario, clave y base: `sexypool`. Volumen `sexypool_sexypool-data`. |
| Storage S3 (SeaweedFS) | `sexypool-storage` | 8333 | Credenciales y permisos en [`storage/s3.json`](storage/s3.json). Volumen `sexypool_sexypool-storage`. |
| Gateway (nginx) | `sexypool-gateway` | 8080 | Solo con `--profile gateway`. Config en [`nginx/nginx.conf`](nginx/nginx.conf). |

Todos comparten la red `sexypool-network`, que crea este compose: hay que levantarlo **antes** que los de Backend y Frontend.

### Storage

Tres buckets, cada uno con una sola forma de acceso (los crea la API al arrancar):

| Bucket | Qué guarda | Acceso |
|---|---|---|
| `sexypool-public` | Portadas, banners y vistas previas ya difuminadas | Lectura anónima, sin listado |
| `sexypool-content` | Fotos y videos de los pools | Privado: la API chequea el acceso y redirige a una URL firmada de 15 min |
| `sexypool-kyc` | DNI y selfie de creadoras, cifrados en la API | Privado, con credenciales propias |

Si se cambian las credenciales de `storage/s3.json`, cambiarlas también en las variables `S3_*` de SexyPool-Backend y
reiniciar el storage (`docker compose restart storage`). En producción el storage se reemplaza por S3 o Cloudflare R2.

## Variables

`cp .env.example .env` para cambiar puertos o credenciales de la base. Sin `.env` se usan los valores de desarrollo.

## Datos

- `docker compose down` conserva la base y los archivos; `docker compose down -v` los **borra**.
- El proyecto de Compose se llama `sexypool` (el mismo que el repo único anterior), así que reutiliza sus volúmenes.
