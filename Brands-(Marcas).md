# Vista: `VW_BRANDS`

## Descripción General
La vista `VW_BRANDS` expone el **catálogo de marcas de productos**, clasificándolas según su **origen o tipo de fuente**.  
Está orientada a estandarizar la información de marcas para procesos de abastecimiento, catálogo de productos, reglas automáticas, reportes y consumo vía API.

---

## Estructura de la Vista

| Columna | Tipo de Dato | Descripción |
|--------|--------------|-------------|
| **BRAND** | VARCHAR2(?) | Nombre o código identificador de la marca del producto. |
| **SOURCE_TYPE** | VARCHAR2(?) | Origen de la marca. Valores esperados:<br>• **ORIGINAL**<br>• **CHINO**<br>• **JAPON**<br>• **KOREAN** |

---

## Propósito de la Vista
- Centralizar el **listado de marcas disponibles** en el sistema.
- Clasificar marcas por **origen**, facilitando reglas de negocio y decisiones automáticas.
- Servir como fuente de datos para **catálogos de productos**, filtros y validaciones.
- Apoyar procesos de **abastecimiento, pricing y analítica**.
- Exponer información estandarizada para **APIs y aplicaciones frontend**.

---

## Ejemplo de Consulta

```sql
SELECT
    BRAND,
    SOURCE_TYPE
FROM VW_BRANDS
WHERE SOURCE_TYPE IN ('ORIGINAL', 'JAPON');