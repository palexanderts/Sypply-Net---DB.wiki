# Vista: `VW_API_CATEGORIES`

## Descripción General
La vista `VW_API_CATEGORIES` proporciona el catálogo de categorías comerciales utilizadas para clasificar productos dentro del sistema. Esta vista estandariza la información para consumo API, aplicaciones internas, motores de búsqueda y módulos de inventario/ventas.

---

## Estructura de la Vista

| Columna               | Tipo de Dato | Descripción |
|-----------------------|--------------|-------------|
| **COMPANY_CODE**      | VARCHAR2(?)  | Código de la compañía a la que pertenece la categoría. |
| **CATEGORY_ID**       | NUMBER(?)    | Identificador único de la categoría. |
| **CATEGORY_NAME**     | VARCHAR2(?)  | Nombre de la categoría. |
| **CATEGORY_DESCRIPTION** | VARCHAR2(?) | Descripción breve de la categoría. |
| **IS_ACTIVE**         | CHAR(1)      | Indicador de estado: **Y = Activo**, **N = Inactivo**. |

---

## Propósito de la Vista
- Estandarizar la exposición de categorías para integraciones API.
- Funcionamiento como catálogo maestro para productos.
- Facilitar el filtrado y asociación de productos con categorías válidas.
- Proveer datos consistentes a módulos de ventas, inventario y aplicaciones externas.

---

## Ejemplo de Consulta
```sql
SELECT
    COMPANY_CODE,
    CATEGORY_ID,
    CATEGORY_NAME,
    CATEGORY_DESCRIPTION,
    IS_ACTIVE
FROM VW_API_CATEGORIES
WHERE IS_ACTIVE = 'Y';
