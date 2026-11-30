# Proyecto final - Sistemas Operativos, Corte 3

**Integrante:** Luis Miguel Giraldo Sanchez. Universidad Autonoma de Manizales.

Frontend estatico en AWS EC2 con Nginx instalado directamente. API Flask y
PostgreSQL en Azure mediante Docker Compose. El navegador consulta la API
por HTTPS; EC2 sirve los archivos del frontend.

## Enlaces

| Recurso | Direccion |
|---|---|
| Frontend AWS | https://luismi.scaleautomatization.tech |
| API Azure | https://api-luismi.scaleautomatization.tech |
| Imagen, etiqueta 1.0 | https://hub.docker.com/r/miguelgiral26/so-backend/tags |
| Codigo original del docente | https://github.com/cristiandGutierrezb/operative-system-final-project-202603 |

## Estado verificable

| Etapa | Estado |
|---|---|
| AWS: Ubuntu 24.04, t3.micro, Nginx y HTTPS | Desplegado y comprobado |
| Imagen propia para x64 y ARM64 | Construida en el PC y publicada |
| Compose, datos y CORS | Probados en el PC; 8 registros originales |
| Azure: VM, Docker y API HTTPS | Desplegado y comprobado; 8 registros por HTTPS |
| Integracion desde el navegador | Comprobada: 8 filas y GET a la API con 200 OK |
| Capturas e informe PDF | Pendientes de completar |

## Guias por etapa

1. [Parte 1: AWS y Nginx](docs/parte-1-aws.md).
2. [Parte 2: construir y probar Docker en el PC](docs/parte-2-docker.md).
3. [Infraestructura de Azure](docs/azure-infraestructura.md).
4. [Despliegue de la API y HTTPS](docs/despliegue-api.md).
5. [Evidencias y entrega](docs/entrega.md).
6. [Instrucciones originales del codigo base](docs/codigo-base.md).

## Estructura

- `frontend/`: HTML original y URL de la API en config.js.
- `backend/`: API original, dependencias, Dockerfile y .dockerignore.
- `db/init.sql`: esquema y datos originales.
- `nginx/`: sitios HTTP iniciales y configuraciones HTTPS de AWS y Azure.
- `docs/`: guias y requisitos de entrega.
- `compose.yaml`: backend de Docker Hub y PostgreSQL con volumen.
- `.env.example`: variables de ejemplo, sin credenciales reales.

## Ramas

`develop` es la rama principal y de integracion. Cada tarea sale de ella en
una rama `feature/*` o `docs/*` y vuelve mediante un PR. No se hacen merges a `main`.

La primera configuracion AWS quedo en el commit `6f3f74a`, antes de adoptar
este flujo. Su documentacion se organiza en un PR posterior. El historial
conserva el orden real del trabajo.

## Costo y credenciales

Usar las maquinas pequenas disponibles y los beneficios de AWS y Azure for
Students. Verificar region, arquitectura, disponibilidad y cuota antes de crear
la VM. Construir imagenes solo en el PC; descargarlas de Docker Hub en Azure.

No subir claves SSH ni `.env` reales. Mantener las URL hasta la sustentacion.
Despues de recibir la nota, terminar EC2 y eliminar el grupo de recursos Azure.
