# Estimación de Costos Mensuales

## Objetivo

Presentar una estimación referencial del costo mensual de la arquitectura propuesta para Comercial Nova. Los valores mostrados son referenciales y deben verificarse con la [AWS Pricing Calculator](https://calculator.aws) o con **AWS Cost Explorer** una vez desplegados los recursos reales, ya que varían según la región y las condiciones vigentes.

## Estimación mensual por servicio

| Servicio | Recurso | Cantidad | Uso mensual estimado | Costo unitario referencial (USD) | Costo mensual estimado (USD) | Observaciones |
|---|---|---|---|---|---|---|
| EC2 | Instancia `t3.micro` | 2 | 730 horas c/u (uso continuo) | ~$0.0104/hora | ~$15.18 | Puede reducirse con Auto Scaling si la demanda es baja |
| EBS | Volumen gp3 20 GB | 2 | 20 GB c/u | ~$0.08/GB-mes | ~$3.20 | Asociado a cada instancia EC2 |
| RDS | `db.t3.micro` (MySQL/MariaDB) | 1 | 730 horas | ~$0.017/hora | ~$12.41 | No incluye almacenamiento adicional ni Multi-AZ |
| RDS - Almacenamiento | Almacenamiento gp2 20 GB | 1 | 20 GB | ~$0.115/GB-mes | ~$2.30 | Escalable según necesidad real |
| S3 | Almacenamiento estándar | 1 bucket | ~5 GB | ~$0.023/GB-mes | ~$0.12 | Costo bajo en etapas iniciales del proyecto |
| ALB | Application Load Balancer | 1 | 730 horas + LCU estimadas | ~$0.0225/hora + LCU | ~$16.43 | Incluye costo base; LCU varía según tráfico real |
| CloudWatch | Métricas y alarmas básicas | Variable | Métricas estándar + 2-4 alarmas | Métricas básicas sin costo adicional relevante | ~$1.00 - $3.00 | Costo bajo salvo métricas personalizadas de alta frecuencia |
| Transferencia de datos | Salida a Internet | Variable | ~10 GB estimados | ~$0.09/GB (primeros 10 TB) | ~$0.90 | Depende del tráfico real del sitio |
| **Total estimado** | | | | | **≈ $51.54 USD/mes** | Valor referencial, sujeto a verificación |

## Consideraciones importantes

1. **Estos valores son referenciales** y corresponden a precios aproximados de la región `us-east-1` (N. Virginia) al momento de redactar este documento. Deben validarse con la calculadora oficial de AWS o con Cost Explorer una vez desplegado el entorno real.
2. **AWS Academy** puede operar bajo créditos de laboratorio con límites de presupuesto; se recomienda monitorear el consumo desde el panel del laboratorio, no solo desde Cost Explorer.
3. El costo del **Auto Scaling Group** no se contabiliza de forma independiente, ya que su costo real depende del número de instancias adicionales que se lancen durante los picos de demanda (cada instancia adicional se factura como una instancia EC2 más).

## Evidencia requerida

- `[CAPTURA_AQUI]` Estimación generada en AWS Pricing Calculator.
- `[CAPTURA_AQUI]` Vista de AWS Cost Explorer o del panel de presupuesto de AWS Academy.

## Referencias relacionadas

- [`estimacion_costos.csv`](estimacion_costos.csv)
- [`optimizacion_costos.md`](optimizacion_costos.md)
- [`comparacion_inicial_vs_optimizada.md`](comparacion_inicial_vs_optimizada.md)
