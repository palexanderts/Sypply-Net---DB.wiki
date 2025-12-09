# CloseUserSessionLog

## Descripción General
El procedimiento **CLOSE_USER_SESSION_LOG** finaliza una sesión previamente registrada mediante **ADD_USER_SESSION_LOG**.  
Actualiza la sesión con la fecha y hora de cierre (logout), permitiendo mantener trazabilidad completa de la actividad del usuario.

---

## Nombre del Procedimiento
**CLOSE_USER_SESSION_LOG**

---

## Parámetros

| Parámetro        | Tipo      | Dirección | Descripción |
|------------------|-----------|-----------|-------------|
| **P_SESSION_ID** | VARCHAR2  | IN        | Identificador único de la sesión a cerrar. |
| **P_LOGOUT_TIME**| TIMESTAMP | IN        | Fecha y hora del cierre de sesión. Valor por defecto: **SYSDATE**. |

---

## Comportamiento

1. Busca la sesión en el log mediante **P_SESSION_ID**.  
2. Actualiza el campo de tiempo de cierre con el valor de **P_LOGOUT_TIME** o **SYSDATE** si no se envía.  
3. Deja la sesión marcada como completada para fines de auditoría y seguridad del sistema.

---

## Ejemplo de Llamada en PL/SQL

```sql
BEGIN
    CLOSE_USER_SESSION_LOG(
        P_SESSION_ID  => 'SESS-A1B2C3',
        P_LOGOUT_TIME => SYSTIMESTAMP
    );
END;
/
