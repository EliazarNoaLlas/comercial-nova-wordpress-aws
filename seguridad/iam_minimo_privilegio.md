# IAM y Principio de Mínimo Privilegio

## Objetivo

Explicar la aplicación del principio de mínimo privilegio en la gestión de identidades y accesos (IAM) dentro del proyecto, y proveer un ejemplo de política JSON que restringe el acceso al bucket S3 exclusivamente a lo necesario.

## ¿Qué es el principio de mínimo privilegio?

El principio de mínimo privilegio establece que cada identidad (usuario, rol o servicio) debe contar únicamente con los permisos estrictamente necesarios para realizar su función, y nada más. Esto reduce la superficie de ataque: si una credencial se ve comprometida, el daño potencial queda acotado a los permisos explícitamente otorgados.

En el contexto de este proyecto, se aplica de la siguiente manera:

- Las instancias EC2 no utilizan credenciales de usuario root ni Access Keys embebidas; en su lugar, se les asigna un **rol IAM de instancia** con permisos acotados.
- El rol de instancia solo permite operaciones sobre el bucket S3 específico del proyecto (`[NOMBRE_BUCKET]`), no sobre todos los buckets de la cuenta.
- No se otorgan permisos de administración de IAM, EC2 o RDS a los roles de aplicación.

## Advertencia sobre el uso de credenciales root

> **No se debe utilizar el usuario root de AWS ni las credenciales root para tareas operativas diarias.** El usuario root debe reservarse únicamente para tareas administrativas iniciales de la cuenta. En AWS Academy, el laboratorio ya restringe el acceso root; se debe operar siempre a través del rol de laboratorio asignado.

## Ejemplo de política JSON — acceso limitado a un bucket S3 específico

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AccesoListarBucketEspecifico",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::[NOMBRE_BUCKET]"
      ]
    },
    {
      "Sid": "AccesoObjetosBucketEspecifico",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": [
        "arn:aws:s3:::[NOMBRE_BUCKET]/*"
      ]
    }
  ]
}
```

### Explicación de la política

- El primer bloque (`Sid: AccesoListarBucketEspecifico`) permite listar el contenido únicamente del bucket `[NOMBRE_BUCKET]`, no de otros buckets de la cuenta.
- El segundo bloque (`Sid: AccesoObjetosBucketEspecifico`) permite leer (`GetObject`) y escribir (`PutObject`) objetos dentro de ese bucket, sin otorgar permisos de eliminación (`DeleteObject`) ni de administración de políticas del bucket.
- No se incluyen acciones como `s3:*` ni `Resource: "*"`, evitando el acceso amplio e innecesario.

## Rol IAM sugerido para las instancias EC2

- **Nombre del rol:** `role-ec2-wordpress`
- **Política adjunta:** la política JSON anterior, personalizada con el nombre real del bucket.
- **Trust relationship:** el rol debe estar configurado para ser asumido por el servicio `ec2.amazonaws.com`.

## Evidencia requerida

- `[CAPTURA_AQUI]` Rol IAM `role-ec2-wordpress` asignado a las instancias EC2.
- `[CAPTURA_AQUI]` Política JSON visible en la consola de IAM.
