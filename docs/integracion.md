# Integración comprobada

El 30 de noviembre de 2026 se abrió en Chrome
https://luismi.scaleautomatization.tech y se recargó la página.
La tabla mostró los ocho registros originales: UNIX, MS-DOS, Mac OS,
Linux, Windows NT, FreeRTOS, iOS y Android.

En DevTools > Network, después de recargar, se seleccionó `sistemas`.
Headers mostró la URL `https://api-luismi.scaleautomatization.tech/api/sistemas`,
método GET y estado `200 OK`. El tipo de petición fue `fetch`.
Esto comprueba que el navegador consulta directamente a Azure.

La prueba HTTPS independiente devolvió salud `ok`, ocho registros y
`Access-Control-Allow-Origin: https://luismi.scaleautomatization.tech`.
El encabezado usa un origen fijo; el navegador compara ese valor con su
propio origen y rechaza la lectura desde otro sitio.

Guardar las capturas de la tabla y de Network con la URL y el estado visibles.
La base de datos sigue dentro de la red de Compose, sin puerto publicado.
