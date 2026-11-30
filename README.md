# Proyecto final — Luis Miguel Giraldo Sánchez

## Despliegue del frontend en AWS

- Repositorio propio: https://github.com/Miguelgiral/so-proyecto-final
- Código base: https://github.com/cristiandGutierrezb/operative-system-final-project-202603
- Frontend: https://luismi.scaleautomatization.tech
- API prevista: https://api-luismi.scaleautomatization.tech
- EC2: Ubuntu 24.04, t3.micro, IP pública 54.160.245.232.
- Nginx instalado directamente en EC2, sin Docker.

Se instalaron `nginx`, `certbot` y `python3-certbot-nginx` con APT.
El archivo `frontend/config.js` apunta a la API HTTPS de Azure.
Los archivos de `frontend/` se copian a `/var/www/luismi/`, con permisos
755 para la carpeta y 644 para los archivos.

`nginx/frontend-http.conf` contiene el sitio inicial HTTP y
`nginx/frontend.conf` la configuración final generada con Certbot.
Se activa el sitio en `/etc/nginx/sites-enabled/luismi` y se desactiva
el enlace al sitio predeterminado. Antes de recargar se ejecuta:

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo certbot --nginx -d luismi.scaleautomatization.tech --redirect
```

Certbot configura la renovación automática. Para comprobar el resultado:

```bash
curl -I https://luismi.scaleautomatization.tech
curl https://luismi.scaleautomatization.tech/config.js
sudo nginx -t
systemctl list-timers certbot.timer
```

El 30/11/2026 el frontend respondió HTTP 200 mediante HTTPS.
La tabla permanece sin datos hasta desplegar la API y PostgreSQL en Azure.
La IP estática reservada para Azure es 20.116.208.71; la VM aún está pendiente.
No se incluyen claves SSH, contraseñas ni archivos `.env` reales.

### Incidencia resuelta: permisos de la llave SSH en Windows

OpenSSH rechazó la llave porque otros usuarios podían leerla.
Se usó una copia privada con lectura limitada al usuario actual mediante
una ACL de Windows. La llave original no se modificó ni se agregó al repositorio.

## Ramas y revisión

`develop` es la rama principal del repositorio. Los cambios se preparan en
ramas `feature/*` que salen de `develop`. Este bloque se desarrolla en
`feature/backend-docker`. No se hacen merges a `main`.

## Backend y PostgreSQL con Docker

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

La configuración HTTPS de la API y su despliegue en Azure siguen pendientes.

## Instrucciones originales del código base

# Trabajo final · Corte 3 · Sistemas Operativos 103027

Código base. **No hay que programar nada**: hay que desplegarlo y conectarlo.
El enunciado completo está en el documento del trabajo final.

```
frontend/          Parte 1 · AWS EC2 con Nginx (sin Docker)
  index.html       página que muestra la tabla
  config.js        ← aquí va la URL de tu API
backend/           Parte 2 · Azure con Docker
  app.py           API en Flask con 2 endpoints
  requirements.txt dependencias
  .env.example     variables que necesita (cópialo a .env)
db/
  init.sql         crea la tabla y carga los datos
```

Endpoints de la API:

| Ruta | Responde |
|---|---|
| `GET /api/salud` | `{"estado": "ok"}` si la base de datos contesta |
| `GET /api/sistemas` | la lista de sistemas operativos guardada en la base de datos |

Lo que te toca escribir a ti: el `Dockerfile` del backend, el `compose.yaml` de Azure
y la configuración de Nginx de cada servidor.

## Cómo levantarlo en local

Sirve para probar que todo funciona antes de desplegar. Necesitas **Docker** y **Python 3.10+**.
Abre tres terminales, todas en la raíz del proyecto.

**1. Base de datos (terminal 1)**

```bash
docker run --rm --name so-db -p 5432:5432 \
  -e POSTGRES_USER=so -e POSTGRES_PASSWORD=so -e POSTGRES_DB=so \
  -v "$PWD/db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro" \
  postgres:16
```

`init.sql` crea la tabla y carga los datos al arrancar. Como el contenedor no usa volumen,
cada vez que lo reinicias empieza desde cero.

**2. Backend (terminal 2)**

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

export DATABASE_URL=postgresql://so:so@localhost:5432/so
export ORIGEN_PERMITIDO=http://localhost:8080
flask --app app run --port 8000
```

Comprueba que responde:

```bash
curl http://localhost:8000/api/salud      # {"estado":"ok"}
curl http://localhost:8000/api/sistemas   # lista de sistemas operativos
```

> Flask no lee el archivo `.env` por sí solo, por eso en local se usan `export`.

**3. Frontend (terminal 3)**

Cambia temporalmente `frontend/config.js` para que apunte a tu API local:

```js
const API_URL = "http://localhost:8000";
```

Y sírvelo:

```bash
cd frontend
python3 -m http.server 8080
```

Abre <http://localhost:8080>: debe aparecer la tabla. Si sale vacía, abre la consola del
navegador (F12). Un error de CORS significa que `ORIGEN_PERMITIDO` no coincide exactamente
con `http://localhost:8080`.

> Antes de desplegar, vuelve a poner en `config.js` la URL pública de tu backend en Azure.

**Para apagar todo:** `Ctrl+C` en cada terminal. El contenedor de Postgres se borra solo (`--rm`).
