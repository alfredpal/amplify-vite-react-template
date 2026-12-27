# Documentación

Aplicación de lista de tareas (Todo) hecha con React + Vite y AWS Amplify Gen2.

- **Login:** Amazon Cognito, con inicio de sesión por email.
- **Datos:** AWS AppSync (GraphQL) y DynamoDB, con un modelo `Todo`.
- **Funciones:** crear, listar y borrar tareas.
- **Deploy:** AWS Amplify Hosting con CI/CD desde GitHub.

## Partes de una aplicación full stack

Una aplicación full stack se divide en bloques: autenticación, front end, back end, base de datos, almacenamiento y otros servicios (redes, seguridad, colas, notificaciones).

![Ejemplo de aplicación full stack](images/FullStackApp.png)

## Full stack en AWS

Cada bloque corresponde a un servicio de AWS:

| Bloque | Servicio de AWS |
|---|---|
| Autenticación | Amazon Cognito |
| Front end | Amazon S3 |
| API | Amazon API Gateway |
| Back end | AWS Lambda |
| Base de datos | Amazon DynamoDB |
| Almacenamiento | Amazon S3 |

![Full stack en AWS](images/AWSFullStackApp.png)

En este proyecto, Amplify Gen2 crea y conecta estos servicios automáticamente. Hay dos diferencias con el diagrama: el front end se publica con **Amplify Hosting** y la API es **AppSync (GraphQL)** en lugar de API Gateway + Lambda.
