# Implementación de WordPress en AWS — Caso de Estudio Comercial Nova

**Universidad Peruana Unión**
**Escuela Profesional de Ingeniería de Sistemas**
**Curso:** Virtualización de Servicios Tecnológicos
**Caso de Estudio Final:** Implementación de WordPress en AWS

## Datos generales

| Campo | Valor |
|---|---|
| Empresa del caso de estudio | Comercial Nova |
| Región de AWS utilizada | `[REGION_AWS]` |
| Fecha de entrega | `[FECHA]` |
| Repositorio | `[URL_REPOSITORIO_GITHUB]` |

## Integrantes y roles

| Nombre | Código | Rol en el proyecto |
|---|---|---|
| `[NOMBRE_ESTUDIANTE]` | `[CODIGO]` | `[COMPLETAR: por ejemplo, arquitectura y seguridad]` |
| `[NOMBRE_ESTUDIANTE]` | `[CODIGO]` | `[COMPLETAR: por ejemplo, cómputo y base de datos]` |
| `[NOMBRE_ESTUDIANTE]` | `[CODIGO]` | `[COMPLETAR: por ejemplo, monitoreo y costos]` |

## Problema planteado

Comercial Nova, una empresa en crecimiento, necesita implementar su nuevo portal web corporativo y de contenidos en la nube usando WordPress, buscando mejorar disponibilidad, seguridad, escalabilidad y control de costos. Este repositorio documenta la solución de infraestructura propuesta e implementada en AWS para atender dicha necesidad.

## Alcance

El proyecto cubre el diseño, implementación y validación de una arquitectura de WordPress en AWS que incluye cómputo (EC2), red (VPC, subredes, Security Groups), almacenamiento (S3), base de datos (RDS), alta disponibilidad y escalabilidad (ALB, Auto Scaling), seguridad (IAM, hardening), monitoreo (CloudWatch) y análisis de costos, desplegada sobre el entorno de laboratorio de AWS Academy.

## Arquitectura propuesta (resumen)

La solución distribuye dos instancias EC2 con WordPress en distintas zonas de disponibilidad, detrás de un Application Load Balancer y gestionadas por un Auto Scaling Group. La base de datos reside en Amazon RDS (MySQL/MariaDB) en una subred privada, sin acceso público. Los medios y respaldos se almacenan en Amazon S3, y CloudWatch centraliza el monitoreo de toda la solución.

Ver el diagrama completo y su descripción en [`arquitectura/diagrama_arquitectura.md`](arquitectura/diagrama_arquitectura.md).

## Servicios AWS utilizados y justificación

| Servicio | Función principal |
|---|---|
| Amazon VPC | Segmentación de red en subredes públicas y privadas |
| Amazon EC2 | Cómputo para el stack de WordPress (Apache/Nginx + PHP) |
| Amazon RDS | Base de datos MySQL/MariaDB gestionada |
| Amazon S3 | Almacenamiento de medios, respaldos y logs |
| Application Load Balancer | Distribución de tráfico entre instancias EC2 |
| Auto Scaling Group | Escalabilidad automática por CPU |
| IAM | Control de acceso con mínimo privilegio |
| CloudWatch | Monitoreo y alertamiento operacional |

Justificación técnica detallada en [`arquitectura/justificacion_arquitectura.md`](arquitectura/justificacion_arquitectura.md).

## Pasos para desplegar o reproducir

1. Revisar la arquitectura propuesta: [`arquitectura/`](arquitectura/).
2. Aprovisionar los recursos de red, cómputo, base de datos y almacenamiento siguiendo [`infraestructura/aprovisionamiento_manual.md`](infraestructura/aprovisionamiento_manual.md).
3. Instalar y configurar WordPress según [`wordpress/instalacion_configuracion.md`](wordpress/instalacion_configuracion.md) y [`wordpress/configuracion_wp_rds.md`](wordpress/configuracion_wp_rds.md).
4. Aplicar las configuraciones de seguridad descritas en [`seguridad/`](seguridad/).
5. Configurar el monitoreo según [`monitoreo/`](monitoreo/).
6. Registrar la estimación y optimización de costos en [`costos/`](costos/).
7. Completar las evidencias en [`evidencias/`](evidencias/) y el inventario en [`aws/inventario_recursos_aws.md`](aws/inventario_recursos_aws.md).

## URL o evidencia del WordPress desplegado

- URL del sitio: `[URL_WORDPRESS]`
- DNS del balanceador: `[DNS_ALB]`

## Evidencias de funcionamiento

Ver el detalle completo en [`evidencias/pruebas_funcionamiento.md`](evidencias/pruebas_funcionamiento.md) y [`wordpress/evidencia_publicacion_contenido.md`](wordpress/evidencia_publicacion_contenido.md).

## Estrategia de seguridad

Aplicación del principio de mínimo privilegio en IAM, segmentación de red mediante VPC, reglas restrictivas de Security Groups, ausencia de acceso público en S3 y RDS, y medidas básicas de hardening. Ver detalle en [`seguridad/`](seguridad/).

## Estrategia de monitoreo

Dashboard centralizado en CloudWatch con métricas de EC2, RDS y ALB, junto con al menos una alarma operacional configurada sobre uso de CPU. Ver detalle en [`monitoreo/`](monitoreo/).

## Estrategia de costos

Estimación mensual de la arquitectura, identificación de componentes de mayor costo y propuesta de al menos tres acciones de optimización (rightsizing, ciclo de vida en S3, apagado programado en pruebas). Ver detalle en [`costos/`](costos/).

## Evidencias específicas de AWS

- VPC y subredes: [`aws/inventario_recursos_aws.md`](aws/inventario_recursos_aws.md)
- EC2, S3, RDS, CloudWatch: [`aws/evidencias_ec2_s3_rds_cloudwatch.md`](aws/evidencias_ec2_s3_rds_cloudwatch.md)
- IAM: [`seguridad/iam_minimo_privilegio.md`](seguridad/iam_minimo_privilegio.md)

## Limitaciones conocidas

Ver el detalle completo en [`aws/limitaciones_aws_academy.md`](aws/limitaciones_aws_academy.md), donde se documentan las restricciones propias del entorno de AWS Academy que afectaron o condicionaron el diseño.

## Mejoras futuras

- Incorporar un dominio propio y certificado SSL/TLS mediante Route 53 y ACM.
- Configurar RDS en modalidad Multi-AZ para mayor resiliencia.
- Implementar un pipeline de CI/CD para el despliegue automatizado de actualizaciones de WordPress.
- Incorporar un WAF (Web Application Firewall) para reforzar la seguridad perimetral.

## Lecciones aprendidas

Ver el detalle completo en [`informe/lecciones_aprendidas.md`](informe/lecciones_aprendidas.md).

## Checklist de entrega

- [ ] Repositorio GitHub estructurado y documentado.
- [ ] README completo con enlaces funcionales.
- [ ] Evidencias de EC2, S3, RDS y CloudWatch documentadas.
- [ ] WordPress funcional: instalación, panel de administración y entrada publicada.
- [ ] Seguridad aplicada: IAM, Security Groups, hardening.
- [ ] Alta disponibilidad y escalabilidad evidenciadas (ALB y Auto Scaling).
- [ ] Monitoreo configurado: dashboard y alarma.
- [ ] Estimación y optimización de costos documentada.
- [ ] Informe final en Markdown/PDF completado.
- [ ] Lecciones aprendidas redactadas.

Ver el checklist detallado orientado a AWS Academy en [`aws/checklist_aws_academy.md`](aws/checklist_aws_academy.md).

## Estructura del repositorio

```
/
|- README.md
|- arquitectura/
|- wordpress/
|- infraestructura/
|  |- scripts/
|- seguridad/
|- monitoreo/
|- costos/
|- aws/
|- evidencias/
|  |- capturas_servicios/
|- informe/
|- .gitignore
```

## Enlaces internos a carpetas del repositorio

- [Arquitectura](arquitectura/)
- [WordPress](wordpress/)
- [Infraestructura](infraestructura/)
- [Seguridad](seguridad/)
- [Monitoreo](monitoreo/)
- [Costos](costos/)
- [AWS](aws/)
- [Evidencias](evidencias/)
- [Informe](informe/)
