# Vista: `VW_AUTO_DEC_SUPPLY_LOWEST_PRICE`

## Descripción General
La vista `VW_AUTO_DEC_SUPPLY_LOWEST_PRICE` consolida la información necesaria para la **toma automática de decisiones de abastecimiento**, enfocándose en la **selección del proveedor con el precio más bajo** para un producto específico dentro de una orden.  
Está diseñada para soportar **reglas de reabastecimiento**, análisis comparativo de proveedores y procesos automáticos de compra basados en precios, cantidades óptimas y condiciones de inventario.

---

## Estructura de la Vista

| Columna | Tipo de Dato | Descripción |
|--------|--------------|-------------|
| **ORDER_ID** | NUMBER | Identificador de la orden o solicitud de abastecimiento. |
| **COMPANY_CODE** | VARCHAR2(?) | Código de la compañía (tenant) que ejecuta el proceso de abastecimiento. |
| **PRODUCT_CODE** | VARCHAR2(?) | Código único del producto a abastecer. |
| **BRAND** | VARCHAR2(?) | Marca asociada al producto. |
| **SOURCE_TYPE** | VARCHAR2(?) | Tipo de origen del proceso (manual, automático, regla, forecast, etc.). |
| **BEST_PROVIDER** | VARCHAR2(?) | Identificador del proveedor con el mejor precio disponible. |
| **BEST_PRICE** | NUMBER | Precio más bajo reportado entre los proveedores evaluados. |
| **TOTAL_PROVIDERS_REPORTED** | NUMBER | Cantidad total de proveedores que reportaron precios para el producto. |
| **PRICE_CREATED** | DATE | Fecha en la que se registró el precio ganador. |
| **PROVIDER_REQUEST_COUNT** | NUMBER | Número de solicitudes de precio enviadas a proveedores. |
| **PROVIDER_REQUEST_DAYS_COUNT** | NUMBER | Cantidad de días durante los cuales se solicitaron precios a proveedores. |
| **DAYS_ELAPSED** | NUMBER | Días transcurridos desde el inicio del proceso de solicitud de precios. |
| **OPTIMAL_QUANTITY** | NUMBER | Cantidad óptima calculada para el abastecimiento. |
| **MIN_QUANTITY** | NUMBER | Cantidad mínima permitida para la compra. |
| **MAX_QUANTITY** | NUMBER | Cantidad máxima permitida para la compra. |
| **QUANTITY_NEEDED** | NUMBER | Cantidad requerida según demanda, stock o planificación. |
| **AUTO_CHECK_INVENROTY_FLAG** | CHAR(1) | Indica si el proceso valida inventario automáticamente (**Y / N**). |
| **AUTO_APPLY_SCALE_FLAG** | CHAR(1) | Indica si se aplican automáticamente escalas de precio (**Y / N**). |
| **RULE_SOURCE_TYPE** | VARCHAR2(?) | Tipo de regla que originó la decisión (precio, stock, tiempo, combinación). |
| **TRIGGER** | VARCHAR2(?) | Evento o condición que disparó el proceso automático. |

---

## Propósito de la Vista
- Determinar **el proveedor óptimo** basándose en el precio más bajo disponible.
- Servir como insumo para **procesos automáticos de compra y reabastecimiento**.
- Centralizar métricas de evaluación de proveedores (cantidad, tiempo y precios).
- Facilitar la aplicación de **reglas de negocio** para decisiones sin intervención manual.
- Exponer datos listos para **motores de decisión, APIs o procesos batch**.

---

## Ejemplo de Consulta

```sql
SELECT
    ORDER_ID,
    COMPANY_CODE,
    PRODUCT_CODE,
    BRAND,
    BEST_PROVIDER,
    BEST_PRICE,
    OPTIMAL_QUANTITY,
    QUANTITY_NEEDED
FROM VW_AUTO_DEC_SUPPLY_LOWEST_PRICE
WHERE COMPANY_CODE = 'COMP01'
  AND BEST_PRICE IS NOT NULL
  AND AUTO_CHECK_INVENROTY_FLAG = 'Y';