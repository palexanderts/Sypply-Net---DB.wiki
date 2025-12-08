# Vista: `VW_API_CUSTOMERS`

## Descripción General
La vista `VW_API_CUSTOMERS` expone la información principal de los clientes registrados en el sistema, incluyendo datos de contacto, identidad, color representativo (si aplica al negocio) y el indicador de si el cliente es de demostración. Está orientada a integraciones API, aplicaciones móviles, portales comerciales y procesos internos de ventas.

---

## Estructura de la Vista

| Columna          | Tipo de Dato | Descripción |
|------------------|--------------|-------------|
| **COMPANY_CODE** | VARCHAR2(?)  | Código de la compañía asociada al cliente. |
| **COLOR**        | VARCHAR2(?)  | Código de color asignado al cliente (representación visual o categorización interna). |
| **ADDRESS**      | VARCHAR2(?)  | Dirección física del cliente. |
| **RNC**          | VARCHAR2(?)  | Registro Nacional de Contribuyente (identificación fiscal). |
| **NAME**         | VARCHAR2(?)  | Nombre completo o razón social del cliente. |
| **PHONE**        | VARCHAR2(?)  | Número telefónico del cliente. |
| **IS_DEMO**      | CHAR(1)      | Indica si el cliente es de demostración: **Y = Sí**, **N = No**. |

---

## Propósito de la Vista
- Centralizar datos relevantes de clientes para consumo API.
- Estandarizar la identidad del cliente para módulos de ventas, órdenes, facturación y logística.
- Facilitar integraciones móviles o web para catálogos, pedidos o monitoreo.
- Exponer un conjunto reducido de columnas necesarias para aplicaciones de front-end.

---

## Ejemplo de Consulta
```sql
SELECT
    COMPANY_CODE,
    COLOR,
    ADDRESS,
    RNC,
    NAME,
    PHONE,
    IS_DEMO
FROM VW_API_CUSTOMERS
WHERE IS_DEMO = 'N';
