# Infraestructura de Azure

## Requisitos del proyecto

- Suscripción Azure for Students con créditos disponibles.
- Ubuntu Server 24.04 y autenticación mediante llave SSH.
- B1s o el tamaño más pequeño disponible en la región.
- Solo puertos de entrada 22, 80 y 443; PostgreSQL no publica puertos.
- La imagen del backend se construye en el PC y se descarga en la VM.

## Restricciones encontradas

La política de la suscripción permite belgiumcentral, spaincentral, brazilsouth,
northcentralus y canadacentral. Se eligió Canadá Central para conservar la
IP pública estática ya reservada y el registro DNS entregado por el docente.

El intento con D2as_v7 falló porque la cuota de StandardDasv7Family es cero.
La familia Bpsv2 sí tiene cuota (10 vCPU), con 6 vCPU regionales disponibles.
La consulta de tamaños sin restricciones devolvió B2pts_v2 y otros tamaños ARM.
Con Ubuntu ARM64, B2pts_v2 aparece seleccionable: 2 vCPU, 1 GiB y estimado
mensual de cómputo USD 6.72, antes de beneficios. Disco e IP se facturan aparte.
La validación y la creación finalizaron correctamente el 30 de noviembre de 2026. La VM aparece en ejecución. Se comprobó por SSH Ubuntu 24.04.5 y arquitectura aarch64.

## Recursos creados

| Recurso | Valor |
|---|---|
| Grupo existente | proyecto-so-backend |
| Región | canadacentral |
| VM | proyecto-so-backend |
| Imagen | Ubuntu Server 24.04 LTS, ARM64, generación 2 |
| Tamaño | Standard_B2pts_v2 |
| Disco del SO | SSD estándar LRS, 30 GiB |
| Usuario | azureuser |
| IP existente | proyecto-so-backend-ip, 20.116.208.71 |
| DNS de la API | api-luismi.scaleautomatization.tech |

La VM se creó sin IP pública y después se asoció la IP existente a la interfaz `proyecto-so-backend107`, configuración `ipconfig1`. Azure confirmó la actualización. No eliminarla ni sustituirla:
el subdominio del docente ya apunta a ella. La red y la NIC deben quedar
en la misma región. No activar Spot, balanceadores ni servicios adicionales.

## Consultas usadas

```bash
az account show --query '{Suscripcion:name,Estado:state}' --output table
az policy assignment list --query '[].{Nombre:displayName,Parametros:parameters}' --output json
az vm list-usage --location canadacentral --query '[].{Familia:localName,Usados:currentValue,Limite:limit}' --output table
az vm list-skus --location canadacentral --resource-type virtualMachines --all --query '[?length(restrictions)==`0`].{Tamano:name,Familia:family}' --output table
```

Tener cuota no garantiza disponibilidad. Verificar ambas condiciones y la
arquitectura de la imagen antes de crear. No escoger máquinas grandes solo
porque aparezcan disponibles.

