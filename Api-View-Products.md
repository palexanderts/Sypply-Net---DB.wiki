## Vista: `VW_API_PRODUCTS`

### Descripción General
La vista **VW_API_PRODUCTS** proporciona un catálogo unificado de productos, incluyendo nombres, descripciones, precios, unidades de medida, clasificaciones y metadatos relacionados con ventas. Está diseñada para integraciones API, aplicaciones móviles/web, motores de búsqueda de productos y procesos que requieren información comercial estandarizada.

---

### Estructura de la Vista

| Columna                               | Tipo de Dato | Descripción |
|----------------------------------------|--------------|-------------|
| **COMPANY_CODE**                       | VARCHAR2(?)  | Código de la compañía a la que pertenece el producto. |
| **PRODUCT_CODE**                       | VARCHAR2(?)  | Identificador único del producto dentro del catálogo. |
| **PRODUCT_NAME**                       | VARCHAR2(?)  | Nombre corto o comercial del producto. |
| **PRODUCT_LONG_NAME**                  | VARCHAR2(?)  | Nombre extendido del producto. |
| **PRODUCT_DESCRIPTION**                | VARCHAR2(?)  | Descripción breve del producto. |
| **INTERNAL_CODE**                      | VARCHAR2(?)  | Código interno o alternativo del producto (SKU interno). |
| **LONG_DESCRIPTION**                   | VARCHAR2(?)  | Descripción larga detallada del producto. |
| **IMAGE_MAIN_URL**                     | VARCHAR2(?)  | URL principal de la imagen asociada al producto. |
| **SALES_USAGE**                        | VARCHAR2(?)  | Uso o clasificación de ventas asignada al producto (ej.: consumo, inventario, servicio). |
| **SALES_MAIN_PRICE**                   | NUMBER(?)    | Precio principal de venta del producto. |
| **SALES_MAIN_UNIT_OF_MEASUREMENT**     | VARCHAR2(?)  | Unidad de medida principal aplicada a ventas (ej.: UND, KG, LT). |
| **SALES_CATEGORY_ID**                  | NUMBER(?)    | Identificador de la categoría de ventas a la que pertenece el producto. |
| **IMAGE_MIN_URL**                      | VARCHAR2(?)  | URL de la imagen en miniatura asociada al producto. |


---

### Propósito de la Vista
- Proveer un catálogo estandarizado y completo para motores de consulta de productos.
- Reducir la complejidad de consultas directas al modelo transaccional del ERP.
- Facilitar integraciones de comercio electrónico, ventas móviles y sistemas externos.
- Servir como base para módulos de inventario, promociones, sugerencias y recomendadores.
- Exponer imágenes, precios y clasificaciones de forma lista para consumo API.

---

### Ejemplo de Consulta
```sql
SELECT
    COMPANY_CODE,
    PRODUCT_CODE,
    PRODUCT_NAME,
    PRODUCT_LONG_NAME,
    PRODUCT_DESCRIPTION,
    INTERNAL_CODE,
    LONG_DESCRIPTION,
    IMAGE_MAIN_URL,
    SALES_USAGE,
    SALES_MAIN_PRICE,
    SALES_MAIN_UNIT_OF_MEASUREMENT,
    SALES_CATEGORY_ID,
    IMAGE_MIN_URL
FROM VW_API_PRODUCTS
WHERE COMPANY_CODE = '001'
  AND SALES_CATEGORY_ID = 10;
