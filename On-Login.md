# OnLogin

## Descripción General
El procedimiento **ON_LOGIN** gestiona la autenticación de usuarios para distintas plataformas del sistema.  
Valida credenciales, identifica la plataforma desde la cual se realiza el login y retorna información detallada del usuario autenticado en formato JSON (como CLOB).

---

## Nombre del Procedimiento
**ON_LOGIN**

---

## Parámetros

| Parámetro                    | Tipo     | Dirección | Descripción |
|------------------------------|----------|-----------|-------------|
| **P_USERNAME**               | VARCHAR2 | IN        | Nombre de usuario. |
| **P_PASSWORD**               | VARCHAR2 | IN        | Contraseña del usuario. |
| **P_SYSTEM_SOURCE**          | VARCHAR2 | IN        | Origen del sistema desde donde se realiza el login. Valores permitidos: **SUPPLY_NET**, **SUPPLY_LINK**. |
| **OUT_LOGIN_RESULT_TYPE**    | VARCHAR2 | OUT       | Tipo de resultado del login (SUCCESS, ERROR, INVALID_CREDENTIALS, etc.). |
| **OUT_LOGIN_RESULT_MESSAGE** | VARCHAR2 | OUT       | Mensaje descriptivo del resultado. |
| **OUT_LOGIN_RESULT_VALUE**   | CLOB     | OUT       | Información detallada del usuario autenticado en formato JSON. |

---

## Valores Permitidos para `P_SYSTEM_SOURCE`

| Valor         | Descripción |
|---------------|-------------|
| **SUPPLY_NET**  | Login realizado desde la plataforma Supply Net. |
| **SUPPLY_LINK** | Login realizado desde la plataforma Supply Link. |

---

## Valores Posibles de `OUT_LOGIN_RESULT_TYPE`

| Valor | Significado |
|-------|-------------|
| **S** | Login correcto. |
| **L** | Usuario bloqueado. |
| **I** | Credenciales inválidas. |

---

## Estructura del Valor Retornado (`OUT_LOGIN_RESULT_VALUE`)
El procedimiento retorna un JSON con la información del usuario autenticado, generado mediante:

```json
{
    "Logon": "JPEREZ",
    "Password": "******",
    "DocumentId": "4020049987",
    "email": "jperez@empresa.com",
    "Phone": "8095551234",
    "Role": "Seller",
    "Manager": "Carlos Gómez",
    "SellerName": "Juan",
    "SellerLastName": "Pérez",
    "SellerCode": "V1021",
    "ModifyDate": "2024-10-21",
    "ModifyTime": "14:33:10",
    "status": "ACTIVE",
    "UPDATEDAT": "2024-10-21 14:33:10",
    "CREATED_BY": "ADMIN",
    "CREATED": "2021-01-05 09:20:00"
}

