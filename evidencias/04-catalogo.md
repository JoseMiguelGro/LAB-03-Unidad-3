# Evidencia 04 — Catálogo mínimo de datos (Actividad 4)

## Inventario integrado de conjuntos de datos (PostgreSQL 16 y MongoDB 7)

| ID | Conjunto de datos | Motor | Ubicación | Propietario | Custodio | Clasificación | Contiene datos personales | Finalidad | Conservación | Diccionario |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CAT-01 | Clientes | PostgreSQL 16 | `dba-u3-pg / comercial / public.clientes` | Gerencia Comercial | DBA | Confidencial | Sí | Gestión comercial y facturación | Mientras dure la relación + plazo legal | `diccionario-clientes.csv` |
| CAT-02 | Auditoría de clientes | PostgreSQL 16 | `dba-u3-pg / comercial / auditoria.cambios_clientes` | Auditoría Interna | DBA | Confidencial / Restringida | Sí | Trazabilidad de cambios antes/después | Mínimo 1 año (confirmar con Jurídico) | Esquema `auditoria` |
| CAT-03 | Registro de cambios | PostgreSQL 16 | `dba-u3-pg / comercial / gobierno.solicitudes_cambio` | Comité de cambios | DBA | Interna | No | Control de autorizaciones en producción | 2 años para auditoría interna | Esquema `gobierno` |
| CAT-04 | Clientes (tienda) | MongoDB 7 | `dba-u3-mongo / comercial / clientes` | Gerencia Comercial | DBA | Confidencial | Sí | Operación de tienda en línea | Mientras dure la relación + plazo legal | Esquema documental LAB-02 |
| CAT-05 | Perfilado | MongoDB 7 | `dba-u3-mongo / comercial / system.profile` | Auditoría Interna / Seguridad | DBA | Confidencial | Sí | Diagnóstico y trazabilidad de operaciones | Exportación periódica (1 MB rotativo) | Colección nativa LAB-02 |
| CAT-06 | Vista de bitácora | PostgreSQL 16 | `dba-u3-pg / comercial / dba.bitacora` | Seguridad de la Información | DBA | Restringida | Sí | Consulta SQL del log activo del servidor | Según rotación + exportación SHA-256 | Vista administrativa |

## Respuestas a las preguntas

1. **¿Por qué CAT-02 y CAT-05 contienen datos personales aunque su propósito sea la auditoría?**  
   Porque `auditoria.cambios_clientes` guarda el registro completo en formato JSONB (`valores_antes` y `valores_despues`, incluyendo nombre, correo y RFC) y `system.profile` captura el texto de las consultas y filtros ejecutados con valores literales de los clientes.
2. **¿Qué pasa si CAT-01 y CAT-04 tienen propietarios distintos y el RFC de un cliente difiere entre ambos motores?**  
   Se genera ambigüedad sobre cuál es la fuente única de verdad (*Single Source of Truth*), provocando conflictos de decisión sobre qué valor corregir y riesgos fiscales al emitir facturas con datos inconsistentes.
3. **¿Qué información del catálogo cambia con más frecuencia y quién debe actualizarla?**  
   Las métricas técnicas de volumen (`filas_estimadas`, `tamano`) y las nuevas tablas/columnas creadas tras solicitudes de cambio; debe actualizarlas el **DBA (custodio)** cada vez que se ejecute un cambio aprobado en `gobierno.solicitudes_cambio`.
