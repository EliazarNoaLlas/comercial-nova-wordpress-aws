# Evidencias por Servicio — EC2, S3, RDS, CloudWatch, ALB, Auto Scaling, IAM

## Objetivo

Proveer una plantilla organizada para documentar la evidencia de configuración y funcionamiento de cada servicio de AWS utilizado en el proyecto.

## Amazon EC2

- **Evidencia de instancias en ejecución:** `[CAPTURA_AQUI]`
- **Evidencia de Security Group asociado:** `[CAPTURA_AQUI]`
- **Evidencia de acceso SSH exitoso (terminal):** `[CAPTURA_AQUI]`

## Amazon S3

- **Evidencia del bucket creado con "Block Public Access" habilitado:** `[CAPTURA_AQUI]`
- **Evidencia de versionado habilitado:** `[CAPTURA_AQUI]`
- **Evidencia de carga y recuperación de un archivo de prueba:** `[CAPTURA_AQUI]`
- **Evidencia de la política de ciclo de vida configurada:** `[CAPTURA_AQUI]`

## Amazon RDS

- **Evidencia de la instancia en estado "available":** `[CAPTURA_AQUI]`
- **Evidencia de la configuración de red privada (sin acceso público):** `[CAPTURA_AQUI]`
- **Evidencia de la ventana de backup automático:** `[CAPTURA_AQUI]`
- **Evidencia de conexión exitosa desde EC2:** `[CAPTURA_AQUI]`

## Amazon CloudWatch

- **Evidencia del dashboard completo:** `[CAPTURA_AQUI]`
- **Evidencia de la alarma configurada y su umbral:** `[CAPTURA_AQUI]`
- **Evidencia del historial de estados de la alarma:** `[CAPTURA_AQUI]`

## Application Load Balancer

- **Evidencia del Target Group con instancias saludables:** `[CAPTURA_AQUI]`
- **Evidencia del listener configurado (puerto 80/443):** `[CAPTURA_AQUI]`

## Auto Scaling Group

- **Evidencia de la configuración de capacidad (mínimo, deseado, máximo):** `[CAPTURA_AQUI]`
- **Evidencia de la política de escalado por CPU:** `[CAPTURA_AQUI]`
- **Evidencia de un evento de escalado (si se generó carga de prueba):** `[CAPTURA_AQUI]`

## IAM

- **Evidencia del rol `role-ec2-wordpress` asignado a las instancias EC2:** `[CAPTURA_AQUI]`
- **Evidencia de la política JSON de mínimo privilegio:** `[CAPTURA_AQUI]`

## Registro consolidado de evidencias

| Servicio | Evidencia | Estudiante | Fecha y hora |
|---|---|---|---|
| EC2 | Instancias en ejecución | `[NOMBRE_ESTUDIANTE]` | `[FECHA]` |
| S3 | Bucket y versionado | `[NOMBRE_ESTUDIANTE]` | `[FECHA]` |
| RDS | Instancia disponible | `[NOMBRE_ESTUDIANTE]` | `[FECHA]` |
| CloudWatch | Dashboard y alarma | `[NOMBRE_ESTUDIANTE]` | `[FECHA]` |
| ALB | Target Group saludable | `[NOMBRE_ESTUDIANTE]` | `[FECHA]` |
| Auto Scaling | Configuración de capacidad | `[NOMBRE_ESTUDIANTE]` | `[FECHA]` |
| IAM | Rol y política | `[NOMBRE_ESTUDIANTE]` | `[FECHA]` |

## Referencias relacionadas

- [`inventario_recursos_aws.md`](inventario_recursos_aws.md)
- [`../evidencias/capturas_servicios/README.md`](../evidencias/capturas_servicios/README.md)
