# AddUserSessionLog

## Descripción General
El procedimiento **ADD_USER_SESSION_LOG** registra la información de una sesión iniciada por un usuario.  
Permite almacenar trazabilidad de accesos, incluyendo datos del dispositivo, dirección IP, agente de navegador y origen del sistema.

---

## Nombre del Procedimiento
**ADD_USER_SESSION_LOG**

---

## Parámetros

| Parámetro           | Tipo     | Dirección | Descripción |
|---------------------|----------|-----------|-------------|
| **P_SESSION_ID**    | VARCHAR2 | IN        | Identificador único de la sesión. |
| **P_USERNAME**      | VARCHAR2 | IN        | Usuario autenticado al que pertenece la sesión. |
| **P_IP_ADDRESS**    | VARCHAR2 | IN        | Dirección IP desde donde se inició la sesión. |
| **P_USER_AGENT**    | VARCHAR2 | IN        | Cadena descriptiva del navegador o dispositivo. |
| **P_SYSTEM_SOURCE** | VARCHAR2 | IN        | Sistema origen desde donde se inicia la sesión. Valores permitidos definidos abajo. |

---

## Valores Permitidos para `P_SYSTEM_SOURCE`

| Valor          | Descripción |
|----------------|-------------|
| **SUPPLY_NET** | Acceso desde la plataforma Supply Net. |
| **SUPPLY_LINK**| Acceso desde la plataforma Supply Link. |

> Si tu sistema solo usa **SUPPLY_NET** y **SUPPLY_LINK**, puedes eliminar los adicionales.

---

## Ejemplo de Llamada en PL/SQL

```sql
BEGIN
    ADD_USER_SESSION_LOG(
        P_SESSION_ID    => 'SESS-A1B2C3',
        P_USERNAME      => 'JPEREZ',
        P_IP_ADDRESS    => '192.168.10.25',
        P_USER_AGENT    => 'Mozilla/5.0 (Windows NT 10.0; Win64; x64)',
        P_SYSTEM_SOURCE => 'SUPPLY_NET'
    );
END;
/
