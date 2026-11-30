# Entrega y evidencias

Fecha limite: 30 de noviembre de 2026, 8:00 p. m. de Colombia.

| Captura | Contenido | Entorno |
|---|---|---|
| 01-nginx-validado | sudo nginx -t sin errores | AWS |
| 02-frontend-https | Pagina y conexion segura | Navegador / AWS |
| 03-imagen-dockerhub | Usuario, repositorio y etiqueta 1.0 | Docker Hub |
| 04-compose-azure | docker compose ps con backend y db activos | Azure, no PC |
| 05-api-json | curl HTTPS a /api/sistemas con JSON | API Azure |
| 06-integracion-tabla | Pagina con las ocho filas | Navegador |
| 07-integracion-network | Peticion HTTPS a la API y respuesta | F12 / Network |
| 08-error-solucion | Error real y su correccion | Segun la incidencia |

Las pruebas locales no sustituyen las capturas de Azure. Ocultar claves,
contrasenas y contenido del .env.

## Entregar

- Repositorio propio con codigo base, Dockerfile, Compose, Nginx de ambos
  servidores, .env.example y README con pasos realmente ejecutados.
- Enlace a Docker Hub y las dos URL funcionando hasta la sustentacion.
- Informe PDF con capturas y respuestas. La guia pide Apellido1_Apellido2_Corte3.pdf;
  confirmar con el docente el nombre para una entrega individual.

## Preguntas

1. Ventaja y desventaja observadas con Nginx directo y Docker.
2. Quien pide los datos a la API y como se comprobo.
3. Que es CORS y que origen se configuro.
4. Por que PostgreSQL no debe publicar su puerto a Internet.

## Costos

- Comprobar los creditos de Azure for Students.
- Crear y comprobar Zero spend budget en AWS Billing / Budgets.
- Usar maquinas pequenas. Construir imagenes en el PC, no en las VM.
- Limpiar los recursos despues de recibir la nota.

### Comprobacion del 30/11/2026

Se creo en AWS Budgets el presupuesto `proyecto-so-gasto-cero` con la
plantilla de gasto cero, para todos los servicios. AWS confirmo la creacion
y mostro el estado `En buen estado`. El correo personal autorizado recibe
la notificacion cuando los gastos superen USD 0.01. Esta alerta informa;
no apaga automaticamente los recursos ni impone un limite de gasto.

En la revision, AWS mostro USD 119.97 en creditos y Azure Education USD 100
disponibles, con vencimiento el 30/11/2027. Los saldos pueden actualizarse
con retraso. Guardar la captura adicional `09-presupuesto-aws`.
