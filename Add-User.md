# AddUser

## Descripción General
El procedimiento **ADD_USER** crea un nuevo usuario dentro del sistema, registrando su información personal, credenciales, compañía asociada y el origen del sistema desde donde se administra. Es utilizado por módulos administrativos para la gestión de usuarios en plataformas como SUPPLY_NET y SUPPLY_LINK.

---

## Nombre del Procedimiento
**ADD_USER**

---

## Parámetros
- **P_USERNAME** (IN, VARCHAR2): Nombre de usuario único dentro del sistema.
- **P_FIRST_NAME** (IN, VARCHAR2): Primer nombre del usuario.
- **P_LAST_NAME** (IN, VARCHAR2): Apellido del usuario.
- **P_PASSWORD** (IN, VARCHAR2): Contraseña inicial del usuario.
- **P_SYSTEM_SOURCE** (IN, VARCHAR2): Origen del sistema desde donde se administra el usuario.  
  Valores permitidos: SUPPLY_NET, SUPPLY_LINK.
- **P_USER_COMPANY_CODE** (IN, VARCHAR2): Código de la compañía a la que pertenece el usuario.
- **P_COMPANY_CODE** (IN, VARCHAR2): Código de la empresa que ejecuta la operación.



## Firma del Procedimiento

```sql
ADD_USER(
    P_USERNAME             IN VARCHAR2,
    P_FIRST_NAME           IN VARCHAR2,
    P_LAST_NAME            IN VARCHAR2,
    P_PASSWORD             IN VARCHAR2,
    P_SYSTEM_SOURCE        IN VARCHAR2,
    P_USER_COMPANY_CODE    IN VARCHAR2,
    P_COMPANY_CODE         IN VARCHAR2
)
