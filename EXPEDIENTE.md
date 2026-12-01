# Expediente de Auditoría Interna — Base de Datos `comercial`

## 1. Alcance
* **Entidad auditada:** Comercializadora Norte S.A. de C.V. — Base de datos `comercial`.
* **Sistemas y despliegue:**
  * **PostgreSQL 16 (16.16):** Desplegado en contenedor Docker (`dba-u3-pg`) con almacenamiento persistente en `/home/docker-data`, puerto TCP `5432`, autenticación `scram-sha-256` en red local (`127.0.0.1` / `::1`).
  * **MongoDB 7 (Community):** Desplegado en contenedor Docker (`dba-u3-mongo`) evaluado en el LAB-02 (`evidencias/E6-mongodb/`).
* **Periodo revisado:** Operaciones ejecutadas durante el ciclo de pruebas de auditoría y gobierno (LAB-01 a LAB-03, noviembre 2026).
* **Responsable del expediente:** Custodio Técnico (DBA) — Entrega para Auditoría Interna.

---

## 2. Configuración de auditoría (A3)
La trazabilidad de la plataforma se sustenta en tres mecanismos verificados:
1. **Bitácora del servidor PostgreSQL (`evidencias/E1-configuracion-registro.txt`):** Colector propio activo (`logging_collector = on`), registro de conexiones y desconexiones (`log_connections = on`, `log_disconnections = on`), prefijo contextual completo (`%m [%p] user=%u db=%d app=%a client=%h `) y captura de sentencias DDL y de modificación (`log_statement = mod`), además de errores (`log_min_error_statement = error`).
2. **Auditoría a nivel de dato en PostgreSQL (`evidencias/E3-disparadores.txt`, `evidencias/E4-muestra-auditoria.txt`):** Disparador `trg_auditoria_clientes` habilitado (`tgenabled = O`) sobre `public.clientes` que ejecuta la función `SECURITY DEFINER` `auditoria.registrar_cambio_cliente()`, almacenando el estado completo `JSONB` antes y después de cada `INSERT`, `UPDATE` o `DELETE` junto con `session_user`, `application_name` e `inet_client_addr()`.
3. **Trazabilidad en MongoDB Community (`evidencias/E6-mongodb/`):** Uso del perfilador de base de datos (`system.profile`) e instantáneas periódicas de privilegios (`auditoria.instantaneas_privilegios`) para compensar la ausencia de auditoría nativa en la edición Community.

---

## 3. Bitácora interpretada (A3, A5)

| # | Fecha y hora (ref.) | Usuario | Cliente / App | Tipo de evento | Qué ocurrió | ¿Exitoso? | Fuente y qué prueba |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Inicio LAB-01 (Act. 3) | `app_ventas` | `127.0.0.1` / `app-ventas-web` | Datos (Incidente inicial) | Primera modificación del RFC de María García (`id=3`) a `'GAMA780912XXX'` cuando `logging_collector` y `log_statement` estaban en `off`/`none`. | Sí | **Hueco declarado:** No existe en `E5-bitacora-postgresql.log` ni en `auditoria.cambios_clientes`. Prueba que sin registro previo es imposible atribuir un incidente. |
| 2 | Ciclo LAB-01 (Act. 12) | `app_ventas` | `127.0.0.1` / `app-ventas-web` | Datos (Incidente auditado) | Actualización del RFC de María García (`id=3`) de `'GAMA780912XYZ'` a `'GAMA780912ZZZ'`. | Sí | `evidencias/E4-muestra-auditoria.txt` (`id_evento = 1`) y `evidencias/E5-bitacora-postgresql.log`. Prueba quién cambió el dato, cuándo, desde dónde y cuál era su valor exacto anterior. |
| 3 | Ciclo LAB-01 (Act. 14) | `postgres` | `[local]` / `psql` | Estructura / Evasión | Desactivación del disparador `trg_auditoria_clientes` (`DISABLE TRIGGER`), cambio directo de RFC a `'GAMA780912GHI'` y reactivación (`ENABLE TRIGGER`). | Sí | `evidencias/E5-bitacora-postgresql.log` (`statement: ALTER TABLE clientes DISABLE TRIGGER...`). Prueba que aunque el cambio no quedó en `auditoria.cambios_clientes`, la bitácora del servidor sí delató la manipulación del control. |
| 4 | Ciclo LAB-03 (Act. 7) | `postgres` | `[local]` / `psql` | Estructura autorizado | Creación de la columna `canal_alta VARCHAR(20)` en `public.clientes` bajo el folio `CAM-2026-014`. | Sí | `evidencias/E5-bitacora-postgresql.log` y tabla `gobierno.solicitudes_cambio`. Prueba un cambio ejecutado conforme a `POL-06` dentro de ventana autorizada. |

---

## 4. Elementos de gobierno (A1, A2)
* **Propietarios, custodios y usuarios (`evidencias/02-responsables.md`):** Se estableció la separación entre **Gerencia Comercial** (propietaria de `clientes` que aprueba accesos y correcciones), **Auditoría Interna / Seguridad** (propietaria de los registros de auditoría) y el **DBA** (custodio técnico).
* **Diccionario de datos operativo (`evidencias/diccionario-clientes.csv`, `evidencias/03-diccionario.md`):** Las 11 columnas de `public.clientes` quedaron documentadas dentro del motor mediante `COMMENT ON COLUMN` y exportadas con su clasificación de confidencialidad y reglas de calidad.
* **Catálogo mínimo de datos (`evidencias/04-catalogo.md`):** Inventario unificado de 6 activos (`CAT-01` a `CAT-06`) integrando PostgreSQL 16 y MongoDB 7, identificando ubicación, propietario, custodia y presencia de datos personales.

---

## 5. Conservación (A3)
Conforme a `evidencias/05-conservacion.md`, se definieron plazos diferenciados según criticidad y sensibilidad:
* **Bitácoras de privilegios y estructura:** 2 años en almacenamiento externo inmutable con verificación de integridad SHA-256 (`evidencias/E5-bitacora-postgresql.sha256`).
* **Tabla `auditoria.cambios_clientes`:** 1 año en línea más archivo histórico, sujeto a validación con el área jurídica para armonizar la retención fiscal con los derechos de cancelación de datos personales.
* **Colección `system.profile` (MongoDB):** Exportación periódica externa para evitar pérdida por sobrescritura del límite de 1 MB.

---

## 6. Políticas (A4)
Se formalizaron seis políticas verificables en la carpeta `politicas/`:
* `politicas/POL-01-acceso.md`: Autorización previa de privilegios, autenticación `scram-sha-256` y revisión trimestral (`E2-privilegios.txt`).
* `politicas/POL-02-respaldo.md`: Respaldo diario externo de datos y auditoría con verificación mensual (implementación técnica en Unidad V).
* `politicas/POL-03-retencion.md`: Plazos de conservación de bitácoras y datos personales con borrado/anonimización controlada.
* `politicas/POL-04-restauracion.md`: Autorización formal del propietario antes de restaurar datos en producción (implementación técnica en Unidad V).
* `politicas/POL-05-datos-sensibles.md`: Enmascaramiento de RFC para soporte, auditoría por disparador (`E3-disparadores.txt`) y sanitización de secretos (`<REDACTED>`) antes de exportar logs (`E5-bitacora-postgresql.log`).
* `politicas/POL-06-cambios-produccion.md`: Uso obligatorio de folios aprobados en `gobierno.solicitudes_cambio` y ventanas de mantenimiento.

---

## 7. Conciliación de cambios (A5)
El cruce entre los eventos DDL/privilegios de `dba.bitacora` y la tabla `gobierno.solicitudes_cambio` (`evidencias/06-conciliacion.md`) demostró:
* **1 cambio autorizado:** `ALTER TABLE clientes ADD COLUMN canal_alta` respaldado por el folio `CAM-2026-014` dentro de ventana.
* **1 hueco declarado:** Creación inicial de `dba.bitacora` cuando `log_statement` aún estaba en `none`.
* **Cambios sin folio:** Los ajustes previos de laboratorio (Actividad 6) y la desactivación temporal del disparador en la Actividad 14.

---

## 8. Hallazgos

| ID | Hallazgo | Fuente | Severidad | Impacto | Recomendación | Decisión requerida de |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| H-01 | Desactivación temporal del disparador `trg_auditoria_clientes` por superusuario `postgres` sin folio de cambio, ocultando una modificación de RFC. | `evidencias/E5-bitacora-postgresql.log` y `evidencias/06-conciliacion.md` | **Alta** | Pérdida de trazabilidad a nivel de dato (`valores_antes`/`valores_despues`) y riesgo de manipulación interna sin evidencia en tabla de auditoría. | Implementar envío continuo de bitácoras a un servidor syslog/SIEM externo administrado por Seguridad de la Información y alertar en tiempo real ante cualquier `DISABLE TRIGGER`. | Gerencia de TI y Seguridad de la Información |
| H-02 | Registros de clientes capturados con errores de calidad: correo duplicado (`id 1` y `7`), RFC incompleto (`id 7`), correo inválido, edad `-3` y RFC nulo (`id 8`). | `evidencias/01-calidad.md` y `sql/01-verificaciones-calidad.sql` | **Media** | Fallos en facturación fiscal, duplicidad de expedientes y reportes demográficos erróneos. | Escalar registros `7` y `8` a Gerencia Comercial para corrección y aprobar restricciones `UNIQUE` y `CHECK` en `public.clientes`. | Gerencia Comercial (Propietario) y Comité de cambios |
| H-03 | Exposición de contraseñas en texto claro en la bitácora del servidor cuando se ejecuta `CREATE ROLE ... PASSWORD` en lugar de `\password`. | `evidencias/E5-bitacora-postgresql.log` (sanitizada con `<REDACTED>`) | **Media** | Compromiso de credenciales si un tercero no autorizado accede a los archivos de log del servidor. | Prohibir el envío de contraseñas en texto claro en sentencias SQL y mantener el proceso de sanitización y control de acceso estricto sobre bitácoras. | DBA y Seguridad de la Información |
| H-04 | Uso de cuenta de aplicación compartida (`app_ventas`) y atributo `application_name` auto-declarado por el cliente. | `evidencias/E4-muestra-auditoria.txt` | **Baja** | La base de datos identifica qué aplicación se conectó, pero no qué operador humano específico inició la transacción en el sistema web. | Exigir que la aplicación de ventas registre el identificador del usuario final en su propia bitácora aplicativa o mediante variables de sesión controladas. | Desarrollo de Aplicaciones y Gerencia Comercial |

---

## 9. Limitaciones conocidas y riesgos aceptados (A6)

1. **Un superusuario local (`postgres`) puede desactivar disparadores o alterar la configuración de bitácora (Verificado en LAB-01 Act. 14):** Ningún control interno dentro del mismo motor impide que el administrador del sistema operativo o superusuario suspenda la auditoría. *Aceptación de riesgo:* Gerencia de TI y Auditoría Interna, mitigado parcialmente mediante revisión externa de logs.
2. **Lecturas (`SELECT`) sobre columnas sensibles no quedan registradas en PostgreSQL (Verificado en LAB-01 Act. 15):** Con `log_statement = 'mod'` y disparadores `AFTER INSERT/UPDATE/DELETE`, las consultas de lectura sobre `rfc` o `telefono` no dejan rastro (la extensión `pgaudit` de la Parte C del LAB-01 quedó documentada como mejora opcional no instalada en producción). *Aceptación de riesgo:* Gerencia Comercial y Seguridad de la Información.
3. **MongoDB Community Edition carece de auditoría nativa estructurada (Verificado en LAB-02):** A diferencia de MongoDB Enterprise (documentado como referencia pero no practicado por licencia), la edición Community depende de `system.profile` (limitado a 1 MB rotativo) e instantáneas manuales de privilegios. *Aceptación de riesgo:* Gerencia de TI y Auditoría Interna.

---

## 10. Índice de evidencias

* `EXPEDIENTE.md` — Documento integrador de auditoría interna.
* `sql/01-verificaciones-calidad.sql` — Consultas de detección de anomalías de calidad.
* `sql/02-comentarios-diccionario.sql` — Metadatos `COMMENT` aplicados a `public.clientes`.
* `sql/03-inventario-tablas.sql` — Consulta de inventario técnico de tablas.
* `sql/04-registro-cambios.sql` — Esquema `gobierno`, folio `CAM-2026-014` y consulta de conciliación.
* `politicas/POL-01-acceso.md` a `politicas/POL-06-cambios-produccion.md` — Seis políticas prácticas de datos.
* `evidencias/01-calidad.md` a `evidencias/06-conciliacion.md` — Documentación y respuestas de las actividades 1 a 7.
* `evidencias/diccionario-clientes.csv` — Diccionario de datos exportado desde PostgreSQL.
* `evidencias/E1-configuracion-registro.txt` — Parámetros de bitácora vigentes en PostgreSQL.
* `evidencias/E2-privilegios.txt` — Matriz de privilegios vigentes sobre tablas.
* `evidencias/E3-disparadores.txt` — Verificación del disparador `trg_auditoria_clientes` habilitado.
* `evidencias/E4-muestra-auditoria.txt` — Muestra de metadatos de `auditoria.cambios_clientes`.
* `evidencias/E5-bitacora-postgresql.log` — Bitácora del servidor exportada y sanitizada (`<REDACTED>`).
* `evidencias/E5-bitacora-postgresql.sha256` — Hash SHA-256 de integridad de la bitácora exportada.
* `evidencias/E6-mongodb/` — Evidencias exportadas del LAB-02 (`system-profile.json`, `bitacora-mongod.log`, hashes y `09-comparacion.md`).
