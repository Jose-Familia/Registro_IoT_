> Reconstrucción documental de un proyecto académico. Estado: diseño propuesto, sin desarrollo ni despliegue.

El estudiante presenta su carnet al iniciar y finalizar la clase. Un terminal IoT envía las lecturas a AWS; la solución conserva la evidencia en MongoDB y prepara archivos Excel para consulta y seguimiento académico.

Vista de contexto. RFID/NFC es una suposición de reconstrucción. Vista ampliada en el anexo horizontal.

![Vista de contexto. RFID/NFC es una suposición de reconstrucción.](diagramas/01_contexto.svg)

# Registro estudiantil y control de asistencia IoT en AWS

**Autor:** José René Familia Quintano. **Contexto:** proyecto académico, UNAPEC. **Versión:** 1.1. **Fecha de reconstrucción:** 3 de diciembre de 2026.

**Estado:** diseño propuesto; sin desarrollo ni despliegue. La fecha original del proyecto no fue indicada.

## 01 / Resumen, alcance y supuestos

Se reconstruye una arquitectura para registrar la asistencia mediante carnet, conservar los registros en MongoDB y producir una copia Excel. Esta versión traduce la idea recordada a un diseño documentado; no reproduce diagramas originales que no fueron aportados.

| Origen | Qué se conserva o se propone |
| --- | --- |
| Recordado por el autor | AWS, sistema de estudiantes, carnet al inicio y final de clase, enfoque IoT, MongoDB, interfaz de consulta y registros también en Excel. Solo diagramas y documentación. |
| Supuestos de reconstrucción | Carnet RFID/NFC; terminal con modo explícito de entrada/salida; MongoDB Atlas sobre AWS; XLSX en S3; portal para docentes y coordinación. |
| Decisiones nuevas de este documento | IoT Core, SQS, Lambda, Cognito, API Gateway, exportación con outbox, red privada, reglas de asistencia, metas operativas y pruebas propuestas. |

### Objetivo y límites

Diseñar una solución trazable y tolerante a fallos que relacione cada lectura con un estudiante y una sesión de clase. El resultado debe poder consultarse en un portal y exportarse sin bloquear la captura de asistencia.

- Incluye: captura, validación, almacenamiento, reportes, autorización, manejo de fallos y criterios para una futura validación.
- No se desarrollan aplicaciones, firmware, funciones Lambda ni infraestructura como código. Tampoco se compran equipos ni se crean recursos cloud.
- La lectura del carnet acredita una interacción con el terminal; por sí sola no demuestra identidad física, permanencia continua ni aprendizaje.

### Mapa del documento

| Bloque | Contenido |
| --- | --- |
| 02-07 | Requisitos, diagramas AWS, portal, flujo y estados. |
| 08-13 | Datos, contrato, Excel, pantallas, seguridad y operación. |
| 14-18 | Capacidad, decisiones, validación, ficha de portafolio y fuentes. |

## 02 / Requisitos y trazabilidad

| ID | Necesidad | Respuesta del diseño |
| --- | --- | --- |
| RF-01 | Identificar carnet y estudiante | Relación vigente cards → students; baja y reemplazo auditados. |
| RF-02 | Registrar inicio y final de clase | Acción ENTRADA/SALIDA, sesión, aula y horas por lectura. |
| RF-03 | Validar la asistencia | Comprobar matrícula activa, sesión, lector asignado y ventanas horarias. |
| RF-04 | Guardar registros en MongoDB | Eventos durables y resumen por estudiante/sesión. |
| RF-05 | Mantener Excel en paralelo | Outbox y exportación independiente por lotes; manifiesto de corte. |
| RF-06 | Consultar desde una interfaz | Portal con filtros por fecha, sección, estudiante y estado. |
| RF-07 | Resolver excepciones | Revisión y corrección con actor, motivo y auditoría. |
| RF-08 | Tolerar cortes de conectividad | Buffer persistente y reenvío con el mismo event_id. |
| RF-09 | Administrar datos académicos | Carga inicial y mantenimiento de estudiantes, secciones, matrículas y sesiones. |

### Metas no funcionales propuestas, pendientes de medición

| ID | Meta inicial | Condición |
| --- | --- | --- |
| RNF-01 | 99.5% de disponibilidad mensual | Captura online y consulta; depende de campus, AWS y Atlas. |
| RNF-02 | p95 de confirmación ≤ 5 s | Desde lectura hasta ACK de aplicación, con red disponible. |
| RNF-03 | p95 de exportación ≤ 2 min | Desde commit hasta Excel publicado, en operación normal. |
| RNF-04 | Un efecto lógico por event_id | Entregas repetidas deben conservar un único resultado. |
| RNF-05 | Autorización por sección | Docente limitado a sus secciones; coordinación según alcance. |

Estas cifras son objetivos de diseño. No representan SLA contratado ni resultados de pruebas realizadas.

## 03 / Captura física e IoT

Diagrama 1. Actores y límites funcionales. Vista ampliada en el anexo horizontal.

![Diagrama 1. Actores y límites funcionales.](diagramas/01_contexto.svg)

| Elemento | Función prevista |
| --- | --- |
| Carnet RFID/NFC | Porta una credencial asociada al estudiante. La tecnología exacta depende de los carnets de la institución. |
| Terminal por aula | Lector + controlador + reloj sincronizado + almacenamiento local + LED/pantalla; conexión Wi-Fi o Ethernet. |
| Modo de lectura | Terminal con modo ENTRADA o SALIDA visible, habilitado por docente para la sesión. Alternativa: dos lectores con función fija. |
| Sesión de clase | Instancia fechada de una sección: aula, docente, comienzo y fin. Se asigna al terminal antes de registrar. |
| Confirmación | Amarillo: pendiente local; verde: confirmación durable en cloud; rojo: rechazo; revisión: advertencia diferenciada. |

El terminal debe guardar el evento antes de transmitir. Reutiliza su identificador en cada reintento y conserva el evento hasta recibir un resultado de aplicación durable. El acuse MQTT no basta para marcar una asistencia como registrada.

Supuesto de hardware: lector compatible con el carnet y controlador capaz de TLS y almacenamiento persistente. No se fija un modelo comercial sin verificar la tecnología de las tarjetas. Identificación por UID simple requeriría aceptar el riesgo de clonación.

## 04 / Arquitectura AWS: captura y Excel

Diagrama 2. Servicios lógicos. La ubicación de red se detalla en el diagrama 3. Vista ampliada en el anexo horizontal.

![Diagrama 2. Servicios lógicos. La ubicación de red se detalla en el diagrama 3.](diagramas/02_arquitectura_aws.svg)

IoT Core autentica el terminal. La regla envía las lecturas a SQS Standard; Lambda valida y guarda evento, asistencia y trabajo de exportación en una transacción de MongoDB. Otro proceso genera el Excel sin detener nuevas lecturas. EventBridge también activa una Lambda de sesiones para inicializar la lista de matriculados y cerrar ausencias e incompletas; estos cambios generan outbox.

La acción SQS de IoT Core no admite colas FIFO ni asegura orden [S1]. Se diseña para mensajes repetidos o fuera de orden: ID único, acción explícita y recálculo de la asistencia. El ACK de aplicación se publica después del resultado durable, mediante IoT Core [S2, S3].

MongoDB Atlas es un servicio gestionado por MongoDB, alojado en AWS y con su propia frontera operativa. El manifiesto es una colección de la misma base de datos, no otro motor. CloudWatch, IAM y cifrado aplican transversalmente.

## 05 / Portal, datos y límites de red

Diagrama 3. Canal web y separación entre la VPC de aplicación y Atlas. Vista ampliada en el anexo horizontal.

![Diagrama 3. Canal web y separación entre la VPC de aplicación y Atlas.](diagramas/03_portal_red.svg)

El portal estático se sirve por CloudFront desde un bucket S3 privado mediante OAC [S8]. Cognito entrega tokens; API Gateway HTTP API valida JWT y scopes. La Lambda de consulta aplica además el permiso por docente y sección [S7].

Las funciones que consultan MongoDB usan subredes privadas en dos zonas de disponibilidad. Atlas se conecta mediante PrivateLink y DNS apropiado para su endpoint. Este diseño requiere un clúster dedicado compatible; la documentación consultada sitúa los endpoints privados desde M10 [S5].

| Ruta desde la VPC | Conectividad prevista |
| --- | --- |
| MongoDB Atlas | Interface endpoint de Atlas en dos AZ; TLS y permisos de red mínimos. |
| S3 y secretos | S3 gateway endpoint; interface endpoint de Secrets Manager. |
| ACK por IoT Core | Interface endpoint IoT data y zona DNS privada configurada expresamente [S10]. |
| SQS → Lambda / EventBridge → Lambda | Invocaciones por los servicios AWS; no suponer que requieren un servidor dentro de la subred. |

No se presupone salida a Internet desde una subred privada. Si se agregan dependencias externas, se deben diseñar endpoints o NAT y su costo [S9]. Región us-east-1 propuesta, sujeta a validación institucional y de servicios.

## 06 / Flujo de una lectura y confirmación

Diagrama 4. Registro, deduplicación y exportación independiente. Vista ampliada en el anexo horizontal.

![Diagrama 4. Registro, deduplicación y exportación independiente.](diagramas/04_flujo_registro.svg)

### Resultado durable antes de confirmar

Una lectura nueva válida crea el evento y actualiza la asistencia; también deja un trabajo de exportación pendiente. Un reintento con el mismo event_id devuelve el resultado ya almacenado. Si el ACK se pierde después del commit, el terminal reenvía y obtiene el mismo resultado, sin otra marca.

Un rechazo por carnet inválido o falta de matrícula se guarda como resultado rechazado y se confirma al terminal. Los fallos transitorios de red o base de datos se reintentan. Una lectura sin sesión inequívoca queda en revisión, conservando la evidencia sin atribuir asistencia automáticamente.

El diagrama muestra una secuencia de cinco participantes; también se incluye una fuente Mermaid. MQTT QoS 1 se usa como transporte; la confirmación del sistema depende del commit, no del PUBACK [S2].

## 07 / Reglas de asistencia y estados

Diagrama 5. Estados de la evidencia por estudiante y sesión. Vista ampliada en el anexo horizontal.

![Diagrama 5. Estados de la evidencia por estudiante y sesión.](diagramas/05_estados_asistencia.svg)

| Regla propuesta | Tratamiento |
| --- | --- |
| Determinar sesión | Usar asignación activa del terminal a una sesión. Validar sección, aula y horario en el servidor; no confiar en el session_id recibido. |
| Ventanas de ejemplo | Entrada: desde 15 min antes hasta el fin de clase. Puntualidad: tolerancia de 10 min. Salida: durante clase y hasta 30 min después. |
| Sin inversión automática | Dos ENTRADAS no equivalen a entrada y salida. Mantener primera entrada válida; una SALIDA solo completa si es coherente con ella. |
| Orden y cierre | Ordenar por hora del evento y desempatar con secuencia/ID. Salida anterior a entrada queda en revisión; recalcular si llega la entrada offline. |
| Ausencia e incompleta | Al cerrar sesión más 30 min de gracia: sin entrada → ausente; entrada sin salida → incompleta. Lecturas tardías válidas generan nueva revisión. |
| Calificación de asistencia | PAR COMPLETO es evidencia, no aprobación automática. Propuesta: presente si duración dentro del horario de clase ≥ 80%; tardanza como indicador separado. |

Valores académicos ilustrativos, sujetos a aprobación del docente o institución. Una salida temprana se conserva. Reingresos y múltiples intervalos quedan fuera del alcance base y se gestionan por revisión.

## 08 / Modelo lógico en MongoDB

Diagrama 6. Colecciones y relaciones conceptuales; las flechas no son claves foráneas. Vista ampliada en el anexo horizontal.

![Diagrama 6. Colecciones y relaciones conceptuales; las flechas no son claves foráneas.](diagramas/06_modelo_datos.svg)

| Colección | Información y restricciones principales |
| --- | --- |
| students / cards | Identidad académica y credencial tokenizada. Matrícula única; card_token único; vigencias y estado de la tarjeta. |
| sections / enrollments / sessions | Sección, matrícula activa y clase fechada; lista de matriculados al abrir la sesión. Unicidad estudiante+sección+período; sesión con ID estable. |
| devices / scan_events | Dispositivo, certificado, aula y modo; evento inmutable con event_id único, tipo, horas, origen y resultado. |
| attendance | Único por student_id + session_id; primera entrada, salida válida, estado, minutos, tardanza y revision. |
| export_outbox / reports | Trabajo único por asistencia+revisión; lease de sesión con vencimiento; lote estable, export_id, secuencia, clave S3, checksum y corte. |
| audit_log | Cambios de asistencia y catálogo con actor, razón, antes/después y correlación. Sin borrar el evento original. |

Índices de consulta: scan_events(session_id, occurred_at), attendance(session_id, estado) y attendance(student_id, session_id). Las unicidades deben materializarse como índices. La consistencia entre colecciones la valida la aplicación; MongoDB permite transacciones multidocumento [S4].

## 09 / Contrato de lectura y semántica temporal

Contrato documental para una futura implementación. Se describe la información, sin firmware, API desarrollada ni configuración ejecutable.

| Campo | Regla de diseño |
| --- | --- |
| schema_version | Versión del contrato. Comenzar por 1; cambios incompatibles requieren nueva versión. |
| event_id | Identificador aleatorio generado y persistido una vez en el terminal; globalmente único en el sistema. |
| device_id / boot_id / sequence | Dispositivo y reinicio; secuencia creciente por arranque para diagnóstico. Vincular device_id a identidad IoT autenticada. |
| card_token | Referencia opaca al carnet; sin nombre, correo o matrícula en el mensaje. Tokenizar o proteger el identificador del medio. |
| action / session_hint | ENTRADA o SALIDA explícita. La sesión recibida es orientativa y se verifica contra la asignación administrada. |
| occurred_at / received_at | Hora UTC de lectura y recepción cloud. Presentación en America/Santo_Domingo; conservar ambas para auditoría. |
| clock_quality / offline | Hora sincronizada, estimada o no confiable; marca de lectura offline. Lecturas ambiguas pasan a revisión. |
| trusted_device / trusted_ingress_at | Enriquecimiento de la regla IoT a partir del contexto autenticado y hora cloud. El terminal no define su propia identidad de confianza. |

### Canales y respuestas, a nivel de diseño

Publicación: campus/{campus_id}/devices/{device_id}/scans. Respuesta: campus/{campus_id}/devices/{device_id}/acks. La política IoT limita cada terminal a sus propios canales y al clientId vinculado con su identidad. Registrar la identidad autenticada y comprobar coincidencia con tópico y catálogo.

| Resultado | Efecto en el terminal |
| --- | --- |
| CONFIRMADO | Evento durable y válido; mostrar confirmación y retirar del buffer. |
| RECHAZADO | Resultado durable con motivo; informar y retirar del buffer. |
| EN_REVISION | Evidencia durable sin asistencia definitiva; advertir y retirar del buffer. |
| Sin respuesta / fallo técnico | Conservar evento y reintentar con retroceso y variación aleatoria. |

Propuesta temporal: reloj con desfase mayor a 2 min o lectura offline de más de 24 h → revisión. Una sesión no puede inferirse solo por la hora de recepción de un evento retrasado.

## 10 / Excel paralelo y consistencia

> MongoDB conserva la fuente principal. El Excel es una copia derivada con corte visible; ambas salidas progresan de forma asíncrona, sin una transacción distribuida entre MongoDB y Excel.

Diseño propuesto: aplicar el patrón outbox para no perder la intención de exportar. El registro y su trabajo pendiente se guardan juntos; la publicación del archivo ocurre después. Esta adaptación usa transacciones de MongoDB y el principio documentado de outbox [S4, S6].

| Paso | Comportamiento previsto |
| --- | --- |
| 1. Commit de ingesta | Insertar scan_event, actualizar attendance con revision creciente e insertar export_outbox en una misma transacción. |
| 2. Ciclo independiente | EventBridge activa un exportador cada minuto. Adquirir lease exclusivo por sesión, con token de control; recuperar si vence. Asignar secuencia creciente al lote. |
| 3. Conjunto estable | Guardar export_id, IDs de trabajos, corte, filas y revisiones inmutables del lote en reports, estado preparado. Usar lectura consistente de MongoDB; generar XLSX fuera de la transacción. |
| 4. Publicar | Generar XLSX determinista desde el lote guardado, con metadatos fijos; guardar checksum antes del PUT. Clave S3 por export_id. Si ya existe, verificar el objeto; no anexar filas a un libro compartido. |
| 5. Confirmar | Tras PUT exitoso: transacción con manifiesto y trabajos cubiertos; verificar el token del lease. El puntero al último reporte solo avanza de secuencia. Nuevos cambios siguen pendientes. |
| 6. Recuperar | Si S3 se escribió y falló la confirmación, reanudar el mismo export_id y validar checksum; no marcar trabajo completado antes del archivo. El portal publica solo manifiestos confirmados. |

### Contenido y reconciliación

Hojas propuestas: Asistencia, Lecturas e Información del reporte. Columnas de asistencia: matrícula, nombre autorizado, asignatura, sección, fecha, entrada, salida, minutos, estado, tardanza y revisión. Metadatos: export_id, fecha de generación, punto de corte, filas, revisiones incluidas y checksum.

El portal muestra “Último Excel generado” y “Cambios pendientes”. Un proceso diario verifica registros/revisiones frente al manifiesto y solicita regeneración cuando difieren. Correcciones posteriores crean otra versión; los libros ya descargados no se actualizan solos.

Alcance: archivos .xlsx almacenados en S3, descargables con Microsoft Excel. No se presupone sincronización con un libro abierto en OneDrive ni integración con Microsoft Graph. Texto externo se exporta como texto, evitando fórmulas no previstas.

## 11 / Interfaz de consulta: especificación

Se propone un portal académico responsive. Las pantallas descritas son requisitos de interacción; no constituyen una aplicación ni capturas de un sistema funcionando.

| Pantalla | Información e interacción |
| --- | --- |
| Acceso | Inicio de sesión con Cognito; sesión expirada vuelve a autenticación. MFA previsto para perfiles con capacidad de corrección. |
| Panel de clase | Asignatura, sección, aula y horario. Totales de matriculados, en clase, pares completos, ausentes, incompletos y en revisión; hora de última actualización. |
| Registros | Filtros por fecha, sección, estudiante y estado. Filas con entrada, salida, duración y tardanza. Paginación y mensajes de carga/error. |
| Detalle de asistencia | Marcas originales, dispositivo, hora del evento y recepción, estado, revisión actual e historial de cambios. |
| Reportes Excel | Lista por sesión y revisión, fecha de corte, cantidad de filas, cambios pendientes y botón de descarga autorizada. |
| Revisión | Motivo obligatorio, solicitud/aprobación según rol y registro del antes/después. La corrección crea una nueva revisión y exportación. |
| Administración | Catálogo académico, matrículas, vigencia de carnets, lectores y asignación de sesión/modo. Acceso limitado. |

### Permisos

| Perfil | Alcance |
| --- | --- |
| Docente | Ver sus sesiones y descargar reportes de sus secciones; proponer correcciones. |
| Coordinación | Consultar secciones autorizadas y aprobar correcciones documentadas. |
| Administrador técnico | Gestionar terminales y configuración; acceso académico explícito y limitado. |
| Estudiante, opcional | Consultar únicamente su propio historial; fuera del portal base. |

Para la primera versión se propone actualización por consulta periódica cada 15 s durante una sesión activa. La API valida la pertenencia de cada sección y reporte; cambiar un ID en una URL nunca debe ampliar el acceso.

## 12 / Seguridad y protección de los datos

| Área | Control propuesto | Límite o verificación |
| --- | --- | --- |
| Dispositivo | Certificado X.509 único, claves protegidas y revocación individual [S3]. | Autentica el terminal; no demuestra que la persona sea la dueña del carnet. |
| Carnet | Credencial opaca; baja inmediata al perderse; preferir autenticación del medio si la tarjeta la soporta. | UID simple puede copiarse; no documentar el sistema como antifraude absoluto. |
| Usuario | Tokens de acceso de Cognito, JWT y scopes en API Gateway [S7]. | Autorización por objeto y sección dentro del backend; MFA para cambios sensibles. |
| Red | Atlas mediante PrivateLink, funciones en subredes privadas, TLS y grupos de seguridad mínimos [S5]. | Atlas reside en su VPC; verificar DNS y rangos de puertos que requiera el servicio. |
| Archivos | S3 sin acceso público, cifrado, versiones y descargas temporales autorizadas. | No compartir URLs en registros; una URL temporal actúa como credencial hasta expirar. |
| Credenciales | Roles IAM por función; secretos en Secrets Manager; rotación y accesos mínimos. | No guardar contraseñas en documentación, terminales o archivos Excel. |
| Auditoría | CloudTrail para acciones cloud; audit_log para correcciones y accesos relevantes. | Minimizar datos personales en logs técnicos; correlación mediante event_id. |

### Retención y responsables

Propuesta para evaluación institucional: 90 días de logs técnicos y 12 meses de lecturas detalladas. La retención del historial académico, reportes y correcciones debe definirla la institución. No son plazos legales ni políticas vigentes. Aplicar borrado coordinado también a copias y exportaciones según la política aprobada.

El equipo técnico gestiona accesos, certificados y operación; coordinación define sesiones, reglas de asistencia y correcciones. El documento usa identificadores ficticios en ejemplos y no requiere datos reales para revisar la arquitectura.

## 13 / Disponibilidad, recuperación y monitoreo

| Fallo | Respuesta prevista |
| --- | --- |
| Sin Internet en el aula | Buffer local persistente, estado pendiente y reenvío posterior. Capacidad propuesta: 10,000 eventos/terminal; alertar antes de llenarse y no sobreescribir pendientes. |
| Caída eléctrica | El evento se guarda antes de transmitir. UPS opcional para terminal y red. Un corte antes de guardar requiere repetir lectura; no se promete pérdida cero. |
| Fallo de regla IoT | Acción de error hacia registro durable en S3 más alarma. El terminal retiene el evento sin ACK de aplicación y vuelve a enviarlo. |
| MongoDB no disponible | SQS conserva eventos según retención; se reintentan fallos técnicos. DLQ y alarma al superar intentos. Reprocesar con el mismo event_id. |
| Duplicado / desorden | Índice único, resultado durable y recálculo por hora de evento. Concurrencia sobre un mismo resumen provoca reintento de transacción. |
| Error de exportación | Outbox pendiente recuperable; portal informa retraso. Reintentar el mismo export_id sin invalidar la asistencia ya confirmada. |
| Pérdida de una AZ | Subredes y endpoints en dos AZ; replica set Atlas multi-AZ. Verificar topología elegida y recuperación mediante una prueba futura. |
| Fallo regional | Fuera del failover automático base. Recuperación documentada desde copias; modo local mientras se restablecen los servicios. |

### Configuración y alertas iniciales

Propuesta: retención SQS de 7 días, DLQ de 14 días, máximo 5 recepciones y visibility timeout ajustado al tiempo real del consumidor. Procesar respuestas parciales de lotes para no repetir trabajos ya exitosos [S11]. Limitar concurrencia y reutilizar conexiones para proteger Atlas [S12].

Alarmas: DLQ > 0; edad del mensaje > 60 s; outbox más antiguo > 5 min; ausencia de heartbeat del terminal > 5 min; reloj desviado; errores de escritura/Excel. Métricas: p95 de confirmación, atraso de exportación, lecturas rechazadas y diferencias de reconciliación.

Objetivos de recuperación propuestos: RTO ≤ 4 h y RPO ≤ 24 h frente a pérdida grave, sujetos al plan de backup Atlas y a una prueba de restauración. No son garantías verificadas; respaldos diarios por sí solos no prueban recuperabilidad.

## 14 / Capacidad y modelo de costos

Escenario ilustrativo para dimensionar; no son cifras reales de UNAPEC ni resultados medidos. La carga se expresa con unidad “asistencia de un estudiante a una clase” para evitar confundir alumnos con marcas.

| Variable | Supuesto y cálculo |
| --- | --- |
| Población y frecuencia | 1,000 estudiantes × 4 clases por día = 4,000 asistencias estudiante-clase/día. |
| Lecturas | 4,000 × 2 marcas = 8,000 eventos/día; × 22 días = 176,000 eventos/mes, antes de reintentos. |
| Pico concentrado | 1,000 estudiantes en 5 min → 3.33 lecturas/s promedio del pico; diseñar y probar hasta 20 lecturas/s como margen inicial. |
| Sesiones y archivos | 40 aulas × 4 sesiones/día = 160 sesiones/día; con 2 versiones por sesión → 7,040 archivos/mes. Depende del número real de revisiones. |
| Exportación programada | 1 ciclo/min durante 30 días → 43,200 activaciones/mes; omitir generación si no hay cambios. Ejecución particionada según carga. |
| Volumen lógico | 176,000 × 1 KB/evento ≈ 176 MB/mes solo de eventos. Añadir índices, réplicas, outbox, auditoría, backups y XLSX. |

### Qué incluir en una cotización futura

| Grupo | Variables de costo |
| --- | --- |
| IoT y mensajería | Terminales conectados, mensajes, ACK, reenvíos, reglas, solicitudes SQS y DLQ. |
| Cómputo y portal | Invocaciones y GB-s de Lambda; consultas API, autenticación, CloudFront y transferencia. |
| Datos y red | Atlas dedicado, backup, endpoints por hora/AZ, tráfico, S3, cifrado y logs. |
| Equipo físico | Terminales, lectores, tarjetas compatibles, instalación, conectividad y respaldo eléctrico. |

El costo fijo de Atlas dedicado y endpoints privados puede dominar un proyecto pequeño. Cotizar AWS por región con AWS Pricing Calculator [S13] y Atlas por separado; no se atribuye un precio mensual sin una configuración y tarifas verificadas.

Optimización: exportar solo sesiones modificadas, agrupar trabajos, paginar consultas, fijar retención y limitar concurrencia. Para una maqueta futura se puede revisar una variante de red más económica, documentando sus compromisos.

## 15 / Decisiones de arquitectura y alternativas

| ADR | Decisión propuesta | Motivo y compromiso |
| --- | --- | --- |
| 01 / Captura | RFID/NFC y modo explícito. | Conserva el uso del carnet. El modo reduce ambigüedad; añade gestión por sesión. QR es alternativa si la tarjeta no es compatible. |
| 02 / Transporte | AWS IoT Core con MQTT/TLS. | Alinea el proyecto con IoT y gestión de terminales. HTTPS directo es viable para pocos equipos, pero requeriría otra gestión de identidad. |
| 03 / Buffer cloud | SQS Standard antes de MongoDB. | Aísla picos y caídas. Exige deduplicar y tolerar desorden. La regla IoT no puede enviar directamente a FIFO [S1]. |
| 04 / Base de datos | MongoDB Atlas sobre AWS. | Respeta la tecnología recordada; gestiona réplica y backups según plan. Un motor relacional también sería razonable por la naturaleza académica de las relaciones. |
| 05 / Procesamiento | Lambda por responsabilidad. | Carga intermitente y operación gestionada. Vigilar conexiones, latencia y límites. Contenedores serían una alternativa si el exportador crece. |
| 06 / Excel | Outbox y libros inmutables en S3. | Recupera fallos de exportación y evita editar el mismo libro simultáneamente. Acepta retraso visible y nuevas versiones. |
| 07 / Red | Atlas PrivateLink y subredes privadas. | Aísla la ruta de datos. Requiere tier compatible, endpoints, DNS y costo fijo; debe justificarse frente al tamaño real del sistema. |
| 08 / Consulta | Portal estático y HTTP API. | Separa interfaz de datos y permisos. S3+CloudFront no sustituyen la autenticación; la API siempre valida el acceso académico. |

### Opciones que cambian el alcance

Si el requisito real fuera actualizar un mismo libro de Microsoft 365, se necesitaría una integración adicional con su API, identidad de aplicación, permisos y control de concurrencia. Si se exigiera permanencia continua, harían falta señales o controles distintos de dos lecturas de carnet. Ambas variantes requieren otra revisión del diseño.

## 16 / Plan de validación, sin ejecución

Casos de aceptación para una futura prueba de concepto. Ninguno se presenta como prueba ejecutada: este entregable contiene diseño y documentación.

| Caso | Estímulo | Resultado esperado |
| --- | --- | --- |
| V-01 · RF-01/02 | Carnet activo, entrada y salida de sesión válida. | Dos eventos, una asistencia con par completo y trabajo de Excel. |
| V-02 · RNF-04 | Reenviar 10 veces el mismo event_id. | Un efecto lógico y el mismo ACK durable. |
| V-03 · RF-03 | Dos ENTRADAS con IDs distintos. | No inventar una salida; conservar evidencia y primera entrada válida. |
| V-04 · RF-03 | SALIDA llega antes de ENTRADA por red. | Revisión inicial y recálculo consistente al llegar la entrada. |
| V-05 · RF-08 | 30 min offline y reconexión. | Lecturas pendientes se transmiten sin cambiar IDs; conservar horas originales. |
| V-06 · RF-05 | Fallo de S3 tras commit MongoDB. | Asistencia disponible; outbox pendiente, alarma y exportación posterior. |
| V-07 · RF-05 | S3 exitoso y fallo al confirmar manifiesto. | Reanudar export_id, verificar objeto y confirmar sin perder trabajos. |
| V-08 · RF-07 | Corrección autorizada luego de un Excel. | Auditoría, nueva revisión y nuevo libro; anterior queda identificable. |
| V-09 · RNF-05 | Docente consulta otra sección o reporte. | Acceso denegado por backend, aunque el ID sea válido. |
| V-10 · RF-01/03 | Carnet revocado o sesión inexistente. | Rechazo durable o revisión; ninguna asistencia atribuida automáticamente. |
| V-11 · RNF-01/02 | 20 lecturas/s y caída controlada de un componente. | Medir p95, colas y recuperación; comparar con objetivos y ajustar capacidad. |
| V-12 · RF-05 | Comparar libro con su corte y revisiones. | Filas y estados coinciden; cambios posteriores figuran como pendientes. |
| V-13 · Operación | Restaurar copia en entorno aislado. | Verificar integridad, tiempo de recuperación y pérdida temporal real. |
| V-14 · RF-03/05 | Cerrar clase con alumnos sin marcas. | Inicializar lista completa, calcular ausentes/incompletos y generar outbox. |

La aceptación requiere evidencia futura: muestras anonimizadas, reportes de prueba, métricas y revisión de reglas con el responsable académico. Antes de un piloto físico: validar compatibilidad de carnets, TLS y operación offline del terminal.

## 17 / Etapas futuras y ficha para portafolio

| Etapa propuesta | Entregable para revisión |
| --- | --- |
| A. Validación funcional | Confirmar tecnología del carnet, horarios, permisos, reglas de asistencia, volumen real y ubicación de archivos Excel. |
| B. Revisión de arquitectura | Aprobar diagramas, riesgos, red, backup, retención y cotización por región. No crea recursos. |
| C. Prueba de concepto futura | Solo si se decide implementarla: un terminal, una sesión, datos ficticios y los casos de aceptación esenciales. |
| D. Piloto y evaluación | Medir latencia, precisión, reintentos y exportación; documentar hallazgos antes de ampliar aulas. |

### Presentación profesional sugerida

> Sistema de asistencia estudiantil IoT en AWS
Proyecto académico de diseño de arquitectura de soluciones.

Diseñé una propuesta de arquitectura cloud para registrar la entrada y salida de estudiantes mediante carnet. Documenté la integración de terminales IoT con AWS, la persistencia en MongoDB, un portal de consulta y la generación asíncrona de reportes Excel. El trabajo se centró en diagramas, flujos de información, seguridad y manejo de fallos; no incluyó desarrollo ni despliegue.

| Campo de portafolio | Valor preciso |
| --- | --- |
| Rol | Diseño de arquitectura de soluciones, en contexto académico. |
| Tecnologías del diseño | AWS IoT Core, SQS, Lambda, API Gateway, Cognito, S3, CloudFront, MongoDB Atlas y RFID/NFC supuesto. |
| Evidencias disponibles | Documento de arquitectura, seis diagramas, decisiones y plan de validación. |
| Estado | Diseñado y documentado; sin implementación. Versión reconstruida desde la descripción del autor. |
| Resultados | Propuesta coherente y revisable. Sin métricas de funcionamiento, usuarios reales ni ahorro medido. |

El texto describe esta reconstrucción. No debe atribuirse cada servicio añadido al proyecto universitario original sin confirmación del autor. Esta ficha no se ha publicado ni añadido a ningún repositorio o portafolio.

## 18 / Fuentes técnicas y glosario

Fuentes primarias consultadas para comprobar capacidades y restricciones. Las reglas académicas, metas operativas y combinaciones de servicios son propuestas propias de esta reconstrucción; no provienen de una política institucional.

- [S1] AWS IoT Core: acción SQS, sin FIFO ni garantía de orden. [Documentación](https://docs.aws.amazon.com/iot/latest/developerguide/sqs-rule-action.html)
- [S2] AWS IoT Core: MQTT y niveles de servicio de transporte. [Documentación](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html)
- [S3] AWS IoT Core: certificados de cliente X.509. [Documentación](https://docs.aws.amazon.com/iot/latest/developerguide/x509-client-certs.html)
- [S4] MongoDB: transacciones y atomicidad. [Documentación](https://www.mongodb.com/docs/manual/core/transactions/)
- [S5] MongoDB Atlas: endpoints privados y requisitos de tier. [Documentación](https://www.mongodb.com/docs/atlas/security-private-endpoint/)
- [S6] AWS Prescriptive Guidance: patrón transactional outbox. [Documentación](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [S7] Amazon API Gateway: autorización JWT para HTTP APIs. [Documentación](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [S8] Amazon CloudFront: acceso a orígenes privados S3 mediante OAC. [Documentación](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [S9] AWS Lambda: conectividad de funciones asociadas a VPC. [Documentación](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.html)
- [S10] AWS IoT Core: interface endpoints y DNS privado. [Documentación](https://docs.aws.amazon.com/iot/latest/developerguide/IoTCore-VPC.html)
- [S11] AWS Lambda con SQS: lotes, duplicados y respuestas parciales. [Documentación](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [S12] MongoDB Atlas: gestión de conexiones con AWS Lambda. [Documentación](https://www.mongodb.com/docs/atlas/manage-connections-aws-lambda/)
- [S13] AWS Pricing Calculator: herramienta para una cotización futura. [Documentación](https://calculator.aws/)
### Términos

| Término | Significado en esta propuesta |
| --- | --- |
| IoT / MQTT | Dispositivos físicos conectados y protocolo de mensajería utilizado para transmitir lecturas. |
| ACK / idempotencia | Acuse de resultado; reprocesar la misma lectura sin duplicar su efecto. |
| Outbox / consistencia eventual | Intención durable de exportación; el Excel alcanza después el estado confirmado en MongoDB. |
| Sesión / revisión | Clase específica de una fecha; número creciente de una versión de asistencia. |
| DLQ / lease | Cola de fallos para atención; reserva temporal recuperable de un trabajo de exportación. |

Consulta de fuentes y reconstrucción: 3 de diciembre de 2026, America/Santo_Domingo. La disponibilidad y las tarifas deben verificarse de nuevo al implementar. No se usa la compatibilidad parcial de otro motor como sustitución implícita de MongoDB.

## Anexo gráfico · revisión visual 1.1

Actualización visual: 4 de diciembre de 2026. Iconos oficiales AWS Architecture Icons 07312026, agrupaciones por región/VPC y función, pasos numerados y conectores ortogonales. Los diagramas ampliados están en el anexo horizontal del PDF principal y en `Registro_Estudiantil_IoT_AWS_Diagramas.pdf`.

Editable de seis páginas: `diagramas/Registro_Estudiantil_AWS.drawio` (diagrams.net). Las fuentes Mermaid son conceptuales y no reproducen el diseño visual con iconos.

Fuente de iconos: https://aws.amazon.com/architecture/icons/
