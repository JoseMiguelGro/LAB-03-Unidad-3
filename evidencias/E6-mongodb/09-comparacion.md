# Actividad 9: Comparación de capacidades de registro y auditoría: PostgreSQL vs. MongoDB Community

## 1. Matriz comparativa de eventos

| Evento | PostgreSQL 16 (Nativo + Trigger de auditoría) | MongoDB Community 7.0 (Nativo) |
| :--- | :--- | :--- |
| **Accesos exitosos** | **Sí.** Registrado en `E5-bitacora-postgresql.log` (`log_connections = on`, `log_disconnections = on`) con marca de tiempo, PID, rol (`app_ventas`, `soporte_ana`, `postgres`), método `scram-sha-256`, aplicación (`app-ventas-web`, `psql`) e IP cliente. | **Sí.** Registrado en `bitacora-mongod.log` mediante eventos `Successfully authenticated` para `app_ventas` (mecanismo `SCRAM-SHA-256`) y detalle de conexión remota. |
| **Accesos fallidos** | **Sí.** Registrado en `E5-bitacora-postgresql.log` como `FATAL: password authentication failed` tanto para credenciales inválidas (`app_ventas`) como para roles inexistentes (`usuario_inexistente`), incluyendo regla coincidente en `pg_hba.conf`. | **Sí.** Registrado en `bitacora-mongod.log` mediante eventos `Failed to authenticate` para intentos fallidos de `app_ventas` y `usuario_inexistente` con código de error `AuthenticationFailed`. |
| **Cambios de configuración del registro** | **Sí.** Registrado en `E5-bitacora-postgresql.log` al ejecutar `ALTER SYSTEM SET log_statement = 'mod'` y recargar configuración (`SIGHUP`), dejando constancia del cambio de parámetro (`ddl` -> `mod`). | **Sí.** Registrado en `bitacora-mongod.log` mediante eventos `Profiler settings changed` (`conn62`), detallando el cambio de nivel de perfilado (`0` -> `2` -> `0`) y filtro `slowms`. |
| **Cambios de privilegios y roles** | **Sí.** Registrado en `E5-bitacora-postgresql.log` (`REVOKE UPDATE`, `GRANT UPDATE`, `CREATE ROLE`, `DROP ROLE` con redacción automática de contraseñas) y estado actual verificable en `E2-privilegios.txt`. | **Parcial / Limitado en edición Community.** Los comandos administrativos pueden verse en el profiler si está activo, pero no existe un flujo de auditoría nativa dedicado (`auditLog` es exclusivo de MongoDB Enterprise). |
| **Cambios de esquema (DDL)** | **Sí.** Registrado en `E5-bitacora-postgresql.log` (`ALTER TABLE clientes ADD COLUMN ...`, `CREATE SCHEMA`, `CREATE TABLE`, `CREATE TRIGGER`, `COMMENT ON ...`), vinculable a solicitudes de cambio (`gobierno.solicitudes_cambio`). | **Limitado (Esquema dinámico).** Al no requerir DDL estricto, la creación de colecciones o índices se captura únicamente si el profiler (`system.profile`) o el log general tienen el nivel adecuado activado. |
| **Modificación de datos (DML)** | **Sí (doble capa).**<br>1. **Bitácora (`E5`):** con `log_statement = 'mod'` registra la sentencia SQL ejecutada (`INSERT`, `UPDATE`, `DELETE`) y usuario.<br>2. **Disparador (`E3` y `E4`):** `trg_auditoria_clientes` almacena en `auditoria.cambios_clientes` el estado `valores_antes` y `valores_despues` en JSONB, `usuario_sesion`, `aplicacion` e `id_cliente`. | **Sí (condicionado al Profiler).** Registrado en `system-profile.json` con operaciones `update` y `remove` sobre `comercial.clientes`, documento modificado y usuario (`app_ventas`), solo mientras `profile` está en nivel `2`. |
| **Lectura de datos sensibles** | **No registrado por defecto.** Con `log_statement = 'mod'` (`E1`), las consultas `SELECT` exitosas no se escriben en `E5` (solo se registran si fallan por permisos, como `ERROR: permission denied for schema auditoria`). Capturar lecturas requiere `log_statement = 'all'` o extensiones como `pgAudit`. | **Sí (condicionado al Profiler).** Registrado en `system-profile.json` mediante operaciones `query` sobre `comercial.clientes`, incluyendo filtro de búsqueda y usuario (`app_ventas`), únicamente con `profile` en nivel `2`. |
| **Integridad y protección de la bitácora** | **Alta.** El esquema `auditoria` tiene permisos revocados a `PUBLIC` (`E5`), impidiendo que roles operativos (`app_ventas`) lean, borren registros (`DELETE FROM auditoria.cambios_clientes` -> `permission denied`) o deshabiliten el trigger (`must be owner`). | **Media / Baja.** La colección `system.profile` es una *capped collection* que sobrescribe eventos antiguos al llenarse y puede ser desactivada o vaciada por usuarios con privilegios administrativos sobre la base de datos. |

---

## 2. Resumen de hallazgos por motor

* **PostgreSQL 16 (`E1`–`E5`):** La combinación de parámetros nativos (`log_connections`, `log_disconnections`, `log_statement = 'mod'` y `log_line_prefix` enriquecido) con un disparador `AFTER INSERT OR UPDATE OR DELETE` (`trg_auditoria_clientes`) en un esquema aislado (`auditoria`) proporciona trazabilidad completa tanto a nivel de sesión/sentencia como a nivel de dato (antes y después del cambio), resistiendo intentos de manipulación o borrado por parte del usuario de aplicación (`app_ventas`).
* **MongoDB Community 7.0:** Cubre de forma nativa los eventos de autenticación exitosa/fallida y cambios en la configuración de registro en `bitacora-mongod.log`, pero depende del *Database Profiler* (`system.profile`) para registrar operaciones de lectura y escritura, lo cual introduce sobrecarga de rendimiento en nivel `2` y carece de las garantías de inmutabilidad y filtrado granular de la auditoría nativa de la edición Enterprise.

---

## 3. Verificación de integridad (SHA-256)

* **PostgreSQL (`E5-bitacora-postgresql.log`):**
  `b9c1ce9159808d692b01bb7153e91f54ab4208eb1614cade8fcb11b412357aa9`
* **MongoDB Community (`bitacora-mongod.log` y `system-profile.json`):**
  *(Se conservan sin cambios los hashes SHA-256 generados previamente)*[cite: 90, 91, 92, 93, 94, 95]