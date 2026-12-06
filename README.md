# Docker Challenge + CI/CD Pipeline

**Estudiante:** Juan Pérez Arana
**Código:** [COMPLETAR]
**Repositorio:** https://github.com/juanperezarana-wq/docker-challenge-plantilla
**Servicio en producción (Render):** [URL al desplegar]

## Descripción

Aplicación Flask de lista de tareas con PostgreSQL, contenerizada con Docker y
desplegada mediante un pipeline de CI/CD: GitHub Actions ejecuta lint y pruebas,
construye la imagen, la publica en GitHub Container Registry (GHCR) y dispara el
despliegue en Render.

## Mi solución

### Dockerfile

- Imagen base `python:3.11-slim`, `WORKDIR /app`.
- Copia `requirements.txt` e instala dependencias con `pip`.
- Copia el código, expone el puerto `5000` y arranca con `python app.py`.
- `.dockerignore` excluye `.git`, `__pycache__` y archivos `.pyc`.

### Docker Compose

- Servicio `web`: construye desde el directorio actual, publica `5000:5000` y
  define `DATABASE_URL=postgresql://user:password@db:5432/tododb`.
- Servicio `db`: imagen oficial `postgres:15-alpine` con usuario, contraseña y
  base de datos, más un `healthcheck` con `pg_isready`.
- Volumen nombrado `postgres_data` montado en `/var/lib/postgresql/data`.

### ¿Por qué `DATABASE_URL` usa `db` y no `localhost`?

Docker Compose crea una red interna donde cada servicio es accesible por su
nombre. `localhost` dentro del contenedor `web` apuntaría al propio contenedor
web, no a PostgreSQL. El hostname `db` resuelve al contenedor de la base de
datos dentro de esa red.

### Persistencia

El volumen nombrado conserva los datos de PostgreSQL aunque los contenedores se
eliminen. `docker compose down` detiene y elimina los contenedores pero **no**
el volumen; al volver a levantar, los datos siguen ahí. `docker compose down -v`
sí elimina el volumen y, por tanto, los datos.

## Pipeline CI/CD (`.github/workflows/ci-cd.yml`)

1. **lint**: instala `flake8` y analiza `app.py`.
2. **test**: instala `pytest` y ejecuta las pruebas (`needs: lint`).
3. **build-and-push**: si lint y test pasan, inicia sesión en GHCR con
   `GITHUB_TOKEN`, genera etiquetas con `docker/metadata-action` y publica la
   imagen con `docker/build-push-action`.
4. **Trigger Render deploy**: en pushes a `main`, llama al Deploy Hook de Render
   guardado en el secreto `RENDER_DEPLOY_HOOK`.

Imagen publicada: `ghcr.io/juanperezarana-wq/docker-challenge-plantilla:main`

## Despliegue en Render

- Base de datos PostgreSQL (plan Free) en Render.
- Web Service a partir de la imagen existente de GHCR.
- Variable de entorno `DATABASE_URL` con la *Internal Database URL*.
- Secreto `RENDER_DEPLOY_HOOK` configurado en GitHub (Settings → Secrets and
  variables → Actions) para el despliegue automático.

> Nota: en el plan gratuito de Render el servicio se suspende tras 15 minutos
> de inactividad y tarda aproximadamente un minuto en despertar.

## Evidencias

### `docker compose config`

```text
[PEGAR SALIDA]
```

### `docker compose ps`

```text
[PEGAR SALIDA]
```

### `docker compose up` y `/health`

```text
[PEGAR SALIDA DE curl http://localhost:5000/health]
```

### Datos tras `docker compose down` y `docker compose up`

```text
[PEGAR SALIDA DE curl http://localhost:5000/tasks]
```

## Comandos útiles

```bash
docker compose config
docker compose up --build -d
docker compose ps
curl http://localhost:5000/health
curl -X POST http://localhost:5000/tasks -H "Content-Type: application/json" -d '{"title":"Mi primera tarea"}'
docker compose down      # conserva el volumen y los datos
docker compose down -v   # elimina también el volumen
```
