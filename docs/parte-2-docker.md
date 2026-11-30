# Parte 2 — Imagen y Compose


`backend/Dockerfile` usa `python:3.12-slim`, instala las dependencias originales
y ejecuta Gunicorn en `0.0.0.0:8000` con un usuario sin privilegios.
El código original de la API y los datos SQL no se modifican.

La imagen se construye **en el PC**, para las dos arquitecturas posibles:

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t miguelgiral26/so-backend:1.0 --load ./backend
```

Después de las pruebas, para publicarla desde el PC:

```bash
docker login --username miguelgiral26
docker push miguelgiral26/so-backend:1.0
```

En la raíz, copiar `.env.example` como `.env` y sustituir las dos apariciones
de `REEMPLAZAR_CON_CLAVE_ALEATORIA` por la misma clave aleatoria. El `.env`
real está excluido de Git. El hostname de PostgreSQL dentro de Compose es
**`db`**, el nombre del servicio; no es `localhost` ni la IP pública.

```bash
docker compose config --quiet
docker compose up -d --wait
docker compose ps
curl http://127.0.0.1:8000/api/salud
curl http://127.0.0.1:8000/api/sistemas
```

El mismo Compose sirve para la prueba local y Azure. Usa `image:`, sin
`build:`. En Azure se ejecutará `docker compose pull` para descargar la imagen
ya publicada: no se construye en la VM.

- PostgreSQL 16 conserva sus datos en el volumen `postgres_data`.
- `db/init.sql` se monta como solo lectura en `docker-entrypoint-initdb.d`.
  Solo se ejecuta cuando se inicializa un volumen vacío.
- La base de datos no publica puertos al host ni a Internet.
- El backend solo publica `127.0.0.1:8000`; Nginx en Azure será el punto HTTPS.
- El backend espera a que PostgreSQL esté saludable antes de arrancar.
- Ambos servicios tienen política de reinicio `unless-stopped`.
- CORS permite el origen `https://luismi.scaleautomatization.tech`.

Para detener los servicios conservando los datos: `docker compose down`.
No usar `down -v` en el despliegue: eliminaría el volumen de la base de datos.

### Validación en el PC (30/11/2026)

Se probó Compose en `linux/amd64`: ambos servicios saludables, `/api/salud`
con estado `ok` y `/api/sistemas` con los ocho registros originales en orden.
Se comprobó el encabezado CORS, el usuario sin privilegios, el puerto del
backend limitado a loopback y la base sin puertos publicados y con volumen.

También se ejecutó la variante `linux/arm64` mediante emulación del PC:
el cliente de prueba de Flask consultó ambos endpoints contra PostgreSQL
y verificó los ocho registros y CORS. Python reportó arquitectura `aarch64`.
Esto prueba la imagen ARM en emulación; todavía no es una prueba en Azure.

La primera construcción falló por un timeout de descarga en PyPI.
Se aumentó el timeout de pip a 120 segundos y se configuraron cinco reintentos;
la siguiente construcción completó ambas arquitecturas.

La configuración HTTPS y la prueba real en Azure se documentan en [Despliegue de la API](despliegue-api.md).


