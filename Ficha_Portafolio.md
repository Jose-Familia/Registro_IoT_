# Sistema de asistencia estudiantil IoT en AWS

**Tipo:** proyecto académico de arquitectura de soluciones.  
**Rol:** diseño y documentación.  
**Estado:** sin implementación ni despliegue.

Diseñé una propuesta de arquitectura cloud para registrar entrada y salida de estudiantes mediante carnet, conservar la información en MongoDB y consultar la asistencia desde un portal, con reportes Excel generados en paralelo de forma asíncrona.

La reconstrucción documenta autenticación de terminales, validación de sesiones, deduplicación, operación offline, exportación recuperable y acceso por roles. Incluye seis diagramas, modelo de datos, decisiones técnicas y un plan de validación pendiente de ejecución.

**Tecnologías propuestas en esta versión:** AWS IoT Core, SQS, Lambda, EventBridge, API Gateway, Cognito, S3, CloudFront y MongoDB Atlas. RFID/NFC es una suposición sobre el tipo de carnet.

**Entregables:** documento de arquitectura, diagramas editables y requisitos de consulta. No hay métricas de funcionamiento ni resultados de producción.

**Nota de autoría y alcance:** reconstruido desde la descripción del autor. Las decisiones nuevas deben confirmarse antes de atribuirlas al diseño universitario original.
