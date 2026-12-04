# Registro estudiantil IoT en AWS

Reconstrucción documental del proyecto académico de José René Familia Quintano (UNAPEC).

**Estado: diseño propuesto. No se desarrolló ni desplegó esta solución.**

El proyecto original recordado utilizaba AWS, MongoDB, una interfaz de consulta y registros Excel; los estudiantes pasaban su carnet al inicio y final de clase. Esta reconstrucción conserva esa idea y declara las decisiones nuevas y los supuestos.

## Archivos

- `Registro_Estudiantil_IoT_AWS_Arquitectura.pdf`: documento principal de arquitectura.
- `Registro_Estudiantil_IoT_AWS_Diagramas.pdf`: seis vistas horizontales ampliables.
- `Arquitectura_Registro_Estudiantil.md`: contenido editable del documento.
- `Ficha_Portafolio.md`: presentación breve y precisa del proyecto.
- `diagramas/`: seis diagramas en SVG, PNG y PDF; archivos editables de diagrams.net (`.drawio`) y fuentes conceptuales Mermaid (`.mmd`).

## Diagramas

1. Contexto: actores, terminal y salidas.
2. Arquitectura AWS: ingesta, MongoDB y exportación.
3. Portal y red: acceso web, VPC y Atlas.
4. Flujo de lectura: captura, commit y confirmación; versión Mermaid como secuencia.
5. Estados de asistencia y revisión.
6. Modelo lógico de datos.

## Lectura de los diagramas

Las líneas continuas indican flujos principales. Las discontinuas señalan confirmaciones, excepciones o revisión según su etiqueta. Las cajas representan responsabilidades lógicas y no cantidades exactas de recursos. Atlas se aloja en AWS dentro de su frontera gestionada. La ubicación de red está en el diagrama 3; el diagrama 2 explica procesamiento.

Los SVG y PDF se pueden ampliar sin pérdida. Para editar la composición con iconos, límites, números y conectores, abrir `diagramas/Registro_Estudiantil_AWS.drawio` en diagrams.net. Contiene las seis páginas. También se incluye cada página en un archivo `.drawio` separado. Los `.mmd` conservan una representación conceptual del flujo; no reproducen la composición visual con iconos.

Los iconos AWS se obtuvieron del paquete oficial de Architecture Icons 07312026: https://aws.amazon.com/architecture/icons/. La fuente se documenta en `diagramas/iconos/FUENTE.md`. Los recursos de AWS conservan sus colores; MongoDB usa un símbolo genérico de base de datos con su nombre explícito.

Revisión visual 1.1: 4 de diciembre de 2026. El PDF principal incorpora un anexo con los seis diagramas en formato horizontal. No se ha implementado ningún servicio.

## Qué no contiene

No incluye firmware, frontend, backend, Terraform, credenciales, recursos cloud creados ni resultados de pruebas. Los objetivos, volúmenes y plazos son propuestas ilustrativas. No se afirma que los servicios añadidos en la reconstrucción fueran parte del proyecto original.

## Fuentes

Las referencias primarias de AWS y MongoDB están en la última sección del documento y de su versión Markdown. Fecha de reconstrucción: 3 de diciembre de 2026; no se indicó la fecha original del proyecto.
# Registro_IoT_
