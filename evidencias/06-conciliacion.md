# Evidencia 06 — Registro de cambios y conciliación (Actividad 7)

## Tabla de conciliación (Bitácora de PostgreSQL vs. Solicitudes de cambio)

| Momento (bitácora) | Usuario | Sentencia | Folio que lo autoriza | ¿Autorizado? | Hallazgo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Inicio de sesión (sin registro) | `postgres` | `CREATE SCHEMA dba; CREATE VIEW dba.bitacora...` | N/A (Preparación LAB-01) | Hueco declarado | Se ejecutó cuando `log_statement` aún estaba en `none`; declarado como hueco de evidencia. |
| ~22:50:09 (Act. 6) | `postgres` | `REVOKE UPDATE ON clientes FROM soporte_ana` | N/A (Práctica LAB-01) | No (sin folio) | Cambio de privilegios ejecutado sin registro en `gobierno.solicitudes_cambio` (previo a implementar POL-06). |
| ~22:50:09 (Act. 6) | `postgres` | `GRANT UPDATE ON clientes TO app_ventas` | N/A (Práctica LAB-01) | No (sin folio) | Otorgamiento de privilegios sin folio de aprobación formal. |
| ~22:50:09 (Act. 6) | `postgres` | `ALTER TABLE clientes ADD COLUMN segmento VARCHAR(20)` | N/A (Práctica LAB-01) | No (sin folio) | Cambio de estructura en producción sin folio de autorización previa. |
| ~22:50:09 (Act. 6) | `postgres` | `CREATE ROLE rol_temporal LOGIN PASSWORD '<REDACTED>'` | N/A (Práctica LAB-01) | No (sin folio) | Creación y borrado de rol temporal con contraseña en texto claro en la bitácora. |
| ~22:50:53 (Act. 14) | `app_ventas` | `ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes` | Ninguno | No (Bloqueado) | **Hallazgo Medio:** Intento no autorizado de desactivar auditoría por parte de la aplicación (rechazado por falta de permisos). |
| ~22:50:53 (Act. 14) | `postgres` | `ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes` | Ninguno | **No** | **Hallazgo Alto:** El administrador desactivó el disparador de auditoría sin folio ni autorización, ocultando un `UPDATE` en `auditoria.cambios_clientes`. |
| ~22:50:53 (Act. 14) | `postgres` | `ALTER TABLE clientes ENABLE TRIGGER trg_auditoria_clientes` | Ninguno | **No** | Reactivación del disparador tras realizar modificación no auditada en tabla de datos. |
| 2026-11-28 (Act. 7) | `postgres` | `ALTER TABLE clientes ADD COLUMN canal_alta VARCHAR(20);` | `CAM-2026-014` | **Sí** | Cambio ejecutado dentro de la ventana autorizada por el Comité de cambios. |

## Respuestas a las preguntas

1. **¿Qué cambios de la bitácora no tienen folio? Clasifícalos: ¿son de preparación del laboratorio o representan hallazgos?**  
   * **De preparación/práctica:** Los `REVOKE`, `GRANT`, `ALTER TABLE ADD COLUMN segmento` y `CREATE/DROP ROLE rol_temporal` de la Actividad 6 del LAB-01.
   * **Hallazgos de seguridad:** El intento fallido de `app_ventas` y la desactivación/reactivación exitosa del disparador `trg_auditoria_clientes` por `postgres` en la Actividad 14, así como la modificación de RFC realizada mientras el trigger estuvo apagado.
2. **La desactivación del disparador del LAB-01 (Actividad 14), ¿qué tan grave es como hallazgo? ¿Por qué? ¿Qué distingue la línea de `app_ventas` de la de `postgres`?**  
   Es un hallazgo de **severidad Alta**, porque rompe la integridad de la evidencia a nivel de dato (`auditoria.cambios_clientes`), permitiendo alterar información sensible sin dejar rastro de valores anteriores. La línea de `app_ventas` fue un **intento fallido** bloqueado por el control de acceso (`must be owner of table`), mientras que la de `postgres` sí **se ejecutó exitosamente** por tener privilegios de superusuario.
3. **¿Qué limitación tiene esta conciliación si `log_statement` estuvo en `none` durante algún periodo?**  
   Cualquier cambio de estructura o privilegios ejecutado mientras `log_statement = 'none'` es invisible para la conciliación; no puede reconstruirse ni demostrarse quién lo hizo, creando un hueco de auditoría.
4. **¿Quién debería realizar la conciliación: el DBA que hizo los cambios u otra persona?**  
   Debe realizarla **otra persona independiente** (como **Auditoría Interna** o **Seguridad de la Información**), ya que si el propio DBA concilia sus propios cambios, podría omitir hallazgos o encubrir acciones no autorizadas.
