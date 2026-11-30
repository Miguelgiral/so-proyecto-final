# API en Azure

## Acceso y preparación

VM `proyecto-so-backend`, Ubuntu 24.04 ARM64, B2pts v2 en Canadá Central.
La IP estática existente `20.116.208.71` se asoció a `ipconfig1` de
`proyecto-so-backend107`. El DNS del docente se conserva.

```bash
ssh -i proyecto-so-backend_key.pem azureuser@20.116.208.71
curl -fsSL https://get.docker.com -o /tmp/get-docker.sh
sudo sh /tmp/get-docker.sh
sudo apt-get update
sudo apt-get install -y nginx certbot python3-certbot-nginx
git clone --branch develop https://github.com/Miguelgiral/so-proyecto-final.git
cd so-proyecto-final
```

Crear `.env` a partir de `.env.example` con una contraseña aleatoria propia;
usar la misma en `POSTGRES_PASSWORD` y `DATABASE_URL`. No guardar la clave en Git.
El origen permitido es `https://luismi.scaleautomatization.tech`.

```bash
chmod 600 .env
sudo docker compose pull
sudo docker compose up -d --wait --wait-timeout 180
sudo docker compose ps
curl http://127.0.0.1:8000/api/salud
curl http://127.0.0.1:8000/api/sistemas
```

La imagen ya se construyó y publicó desde el PC. No ejecutar `docker build`
en esta VM. Compose selecciona automáticamente la variante ARM64.

## Nginx y certificado

Aplicar primero la configuración HTTP, que permite emitir el certificado:

```bash
sudo install -m 644 nginx/backend-http.conf /etc/nginx/sites-available/api-luismi
sudo ln -sfn /etc/nginx/sites-available/api-luismi /etc/nginx/sites-enabled/api-luismi
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
sudo certbot --nginx -d api-luismi.scaleautomatization.tech --non-interactive --agree-tos --register-unsafely-without-email --redirect
```

El certificado se registra sin correo de recuperación. La renovación depende
del temporizador `certbot.timer`. El archivo `nginx/backend.conf` conserva la
configuración final emitida por Certbot y requiere que el certificado exista.

```bash
sudo nginx -t
systemctl is-active certbot.timer
curl https://api-luismi.scaleautomatization.tech/api/salud
curl https://api-luismi.scaleautomatization.tech/api/sistemas
curl -I -H 'Origin: https://luismi.scaleautomatization.tech' https://api-luismi.scaleautomatization.tech/api/sistemas
```

Nginx recibe las conexiones públicas en 80 y 443. Gunicorn se publica solo
en `127.0.0.1:8000`; PostgreSQL no publica puertos. No abrir 8000 ni 5432.
El volumen conserva los datos aunque se reinicien los contenedores.

## Validacion ejecutada el 30/11/2026

Ambos servicios saludables en Azure; imagen arm64. HTTPS devuelve salud ok y ocho registros. HTTP redirige con 301 a HTTPS. Nginx valida correctamente y certbot.timer esta activo. El certificado vence el 28/02/2027. La API devuelve Access-Control-Allow-Origin con el dominio exacto del frontend; un navegador con otro origen no obtiene permiso de lectura.

