# Métricas Recomendadas y su Importancia

## Objetivo

Explicar el significado y la relevancia de cada métrica monitoreada dentro de la arquitectura, de modo que el equipo comprenda por qué se seleccionaron y cómo interpretarlas.

## EC2

### CPUUtilization

Representa el porcentaje de uso del procesador de la instancia. Es la métrica principal para decisiones de escalado, ya que un uso sostenido y elevado indica que la instancia está cerca de su capacidad máxima de procesamiento.

### NetworkIn / NetworkOut

Miden el volumen de datos que entra y sale de la instancia. Permiten detectar patrones anómalos de tráfico, como picos repentinos que podrían indicar una campaña exitosa o, en el peor caso, un intento de ataque.

### StatusCheckFailed

Indica si la instancia falló en las verificaciones de estado del sistema o de la instancia (hardware/hipervisor). Un valor distinto de cero requiere atención inmediata, ya que la instancia podría no estar respondiendo.

## RDS

### CPUUtilization (RDS)

Similar a la métrica de EC2, pero aplicada al motor de base de datos. Un uso elevado y sostenido puede indicar consultas ineficientes o la necesidad de una instancia de mayor capacidad.

### FreeStorageSpace

Mide el espacio de almacenamiento disponible en la instancia de base de datos. Es crítica porque, si el almacenamiento se agota, la base de datos deja de aceptar escrituras, afectando directamente la disponibilidad del sitio.

### DatabaseConnections

Indica cuántas conexiones activas existen hacia la base de datos. Un crecimiento descontrolado puede señalar fugas de conexión en la aplicación o un aumento genuino de la demanda.

## Application Load Balancer

### RequestCount

Cuenta el número total de solicitudes recibidas por el balanceador. Es un indicador directo del volumen de tráfico del portal.

### TargetResponseTime

Mide el tiempo que tardan las instancias backend en responder al ALB. Un incremento sostenido puede anticipar problemas de rendimiento antes de que se conviertan en una caída del servicio.

### HTTPCode_Target_5XX_Count

Cuenta la cantidad de respuestas con error de servidor (5XX). Es la métrica más directa para detectar fallos de la aplicación WordPress o de su conexión con la base de datos.

## Relación entre métricas y decisiones operativas

| Métrica | Decisión que habilita |
|---|---|
| `CPUUtilization` (EC2) | Escalar horizontalmente mediante Auto Scaling |
| `FreeStorageSpace` (RDS) | Ampliar el almacenamiento de la base de datos o depurar datos |
| `HTTPCode_Target_5XX_Count` | Investigar errores de aplicación o de conexión a base de datos |
| `StatusCheckFailed` | Reemplazar instancia no saludable |
| `DatabaseConnections` | Revisar el pool de conexiones de la aplicación |

## Referencias relacionadas

- [`dashboard_metricas.md`](dashboard_metricas.md)
- [`alertas_configuradas.md`](alertas_configuradas.md)
