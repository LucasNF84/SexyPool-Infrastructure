# SexyPool - Infrastructure

Servicios compartidos en Docker: PostgreSQL (`sexypool-db`, :5433), storage S3 SeaweedFS (`sexypool-storage`, :8333),
Redis (`sexypool-redis`, :6381, colas BullMQ del notificador), Mailpit (`sexypool-mailpit`, SMTP :1025, bandeja
http://localhost:8025; solo desarrollo) y gateway nginx (`sexypool-gateway`, :8080, solo con `--profile gateway`). Red `sexypool-network`, la crea este compose.
Las apps están en los repos hermanos `../SexyPool-Backend` (API) y `../SexyPool-Frontend` (sitio). Cómo levantar todo:
skill `levantar` (`.claude/skills/levantar/SKILL.md`).

- El proyecto de Compose se llama `sexypool` a propósito: los volúmenes `sexypool_sexypool-data` y
  `sexypool_sexypool-storage` tienen los datos. No renombrarlo sin migrar los volúmenes.
- Las credenciales de `storage/s3.json` tienen que coincidir con las variables `S3_*` de SexyPool-Backend.
- El gateway manda `/api/` a `sexypool-backend:3000` y el resto a `sexypool-frontend:80`. Sitio y API en el mismo
  origen es lo que permite la cookie de sesión sin CORS: no separarlos en dominios distintos sin cambiar eso en la API.
- `docker compose down -v` borra la base y los archivos: preguntar antes.
