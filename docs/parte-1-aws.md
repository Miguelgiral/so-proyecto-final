# Parte 1 — Frontend en AWS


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

