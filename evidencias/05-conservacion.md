# Evidencia 05 — Criterio de conservación de bitácoras (Actividad 5)

## Matriz de conservación de registros

| Registro | Ubicación actual | Riesgo de pérdida observado | Sensibilidad | Periodo propuesto | Justificación | Dónde se conserva | Quién puede leerlo | Acción al vencer |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Accesos de PostgreSQL | Archivo del colector (`pg_current_logfile()`) | Rotación del archivo; reinstalación o recreación del contenedor | Media | 90 días en línea + 1 año archivado | Permite investigar intentos de fuerza bruta y accesos indebidos trimestrales | Repositorio externo seguro fuera del servidor BD | Seguridad de la Información y Auditoría Interna | Eliminación segura verificada |
| Cambios de privilegios y estructura | Archivo del colector | Rotación o alteración por superusuario local | Alta | 2 años (Plazo a confirmar con el área jurídica) | Evidencia crítica de cumplimiento y control de cambios en producción | Repositorio externo inmutable con hash SHA-256 | Auditoría Interna, Seguridad y DBA | Archivo histórico o borrado autorizado |
| Modificaciones de datos (`log_statement = 'mod'`) | Archivo del colector | Alto volumen provoca rotación rápida | Alta (contiene datos personales) | 180 días | Complementa la auditoría a nivel de dato con la sentencia SQL exacta | Repositorio externo cifrado | Auditoría Interna y DBA | Purga automatizada |
| `auditoria.cambios_clientes` | Tabla en `comercial` | Borrado accidental o por superusuario si no se respalda | Alta (contiene datos personales) | 1 año activo + archivo (Plazo a confirmar con el área jurídica respecto a LFPDPPP vs. CFF) | Permite reconstruir valores anteriores y revertir errores operativos | Base `comercial` + respaldos cifrados | Auditoría Interna (solo lectura) | Anonimización o depuración aprobada por Jurídico y Propietario |
| Bitácora de `mongod` | `systemLog.path` o salida estándar; `getLog` solo en memoria | Pérdida total al reiniciar contenedor si está en memoria/stdout | Media-Alta | 90 días en línea + 1 año archivado | Trazabilidad de conexiones, arranque y errores en MongoDB Community | Repositorio externo de logs | Seguridad de la Información y DBA | Eliminación segura |
| `system.profile` | Colección limitada de 1 MB | Se sobrescribe sola rápidamente ante carga | Alta (contiene consultas y datos) | Exportación diaria; conservación 90 días | Al ser una colección *capped* de 1 MB, requiere extracción externa para no perder evidencia | Exportación JSON con SHA-256 en almacenamiento externo | Auditoría Interna y DBA | Depuración tras ventana de revisión |
| Instantáneas de privilegios (MongoDB) | `auditoria.instantaneas_privilegios` | Modificación sin control de versiones | Alta | 1 año | Suple la falta de auditoría nativa de `GRANT/REVOKE` en MongoDB Community | Base `auditoria` + respaldo externo | Auditoría Interna y Seguridad | Archivo histórico |

## Respuestas a las preguntas

1. **¿Por qué la bitácora de cambios de privilegios merece más tiempo de conservación que la de consultas rutinarias?**  
   Porque los cambios de privilegios (`GRANT`, `REVOKE`, `CREATE ROLE`) alteran la superficie de seguridad y pueden usarse para escalar permisos de forma persistente, además de generar un volumen mínimo de almacenamiento en comparación con las consultas diarias.
2. **¿Qué control de integridad aplicarás a las bitácoras exportadas?**  
   Generación inmediata de un resumen criptográfico **SHA-256** (`sha256sum`) al momento de exportar el archivo, almacenando el `.sha256` en una ubicación separada de solo lectura para detectar cualquier alteración posterior.
3. **¿Qué diferencia hay entre conservar una bitácora y respaldar una base de datos?**  
   **Respaldar una base de datos** busca recuperar la operación y el estado actual de los datos ante un desastre (disponibilidad), mientras que **conservar una bitácora** busca preservar una cadena de custodia cronológica, íntegra e inalterable como evidencia forense y de cumplimiento.
