# Evidencia 01 — Calidad de datos desde la operación (Actividad 1)

## Hallazgos detectados

| # | Hallazgo | Registros | Regla de calidad | ¿Quién decide la corrección? | Acción propuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| C1 | Posible cliente duplicado | 1, 7 | Unicidad de correo normalizado | Gerencia Comercial (Propietario) | Confirmar si son la misma persona; fusionar o dar de baja el duplicado y crear índice `UNIQUE (lower(correo))`. |
| C2 | RFC incompleto | 7 | Formato oficial de RFC (12 o 13 caracteres) | Gerencia Comercial / Facturación | Solicitar constancia fiscal al cliente para actualizar el RFC válido. |
| C3 | Correo inválido, teléfono corto, RFC nulo, edad negativa (-3) y CP de 4 dígitos | 8 | Integridad de dominio y completitud de campos obligatorios | Gerencia Comercial (Propietario) | Contactar al cliente para recabar datos reales e implementar restricciones `CHECK` y `NOT NULL`. |
| C4 | Baja completitud en campos críticos (`sin_rfc = 1`, `sin_telefono = 0` pero valor inválido) | 8 | Completitud de atributos de facturación | Gerencia Comercial (Propietario) | Definir qué campos son obligatorios en el alta desde la aplicación de ventas. |

## Respuestas a las preguntas

1. **¿Por qué el DBA no debe corregir por su cuenta el RFC del registro 7?**  
   Porque el DBA es el **custodio** del dato (opera y protege la base), mientras que la **Gerencia Comercial** es la **propietaria** que decide su validez de negocio; inventar o adivinar el carácter faltante del RFC violaría la integridad del dato fiscal.
2. **¿Qué restricción (`CHECK`, `UNIQUE`) habría evitado cada hallazgo? ¿Quién debería aprobar agregarla?**  
   * **C1:** `CREATE UNIQUE INDEX uq_clientes_correo ON clientes (lower(correo));`
   * **C2:** `CHECK (rfc ~ '^[A-ZÑ&]{3,4}[0-9]{6}[A-Z0-9]{3}$')`
   * **C3:** `CHECK (correo ~ '^[^@\s]+@[^@\s]+\.[^@\s]+$')`, `CHECK (edad BETWEEN 18 AND 120)`, `CHECK (codigo_postal ~ '^[0-9]{5}$')` y `CHECK (telefono ~ '^[0-9]{10}$')`.
   * **Aprobación:** Debe aprobarlas la **Gerencia Comercial** (propietaria del dato) junto con el **Comité de cambios** antes de aplicarlas en producción.
3. **Si el DBA corrige un dato, ¿qué mecanismo del LAB-01 (Parte B) dejará evidencia del cambio?**  
   El disparador `trg_auditoria_clientes` registrará automáticamente en `auditoria.cambios_clientes` el `usuario_sesion = postgres`, la hora exacta, `operacion = UPDATE`, el `valores_antes` y el `valores_despues`.
