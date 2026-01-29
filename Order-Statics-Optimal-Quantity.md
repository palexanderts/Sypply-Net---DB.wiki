# Order Statics Optimal Quantity

**Vista técnica:** `VW_ORDER_STATICS_OPTIMAL_QTY`

## Descripción General
La vista `VW_ORDER_STATICS_OPTIMAL_QTY` expone la **cantidad óptima de pedido por producto**, calculada a partir de análisis estadísticos e históricos de consumo.  
Está orientada a soportar **pronósticos de demanda (forecast)** y procesos de **reabastecimiento automático**, ayudando a determinar cuánto pedir para equilibrar costo, rotación e inventario.

---

## Estructura de la Vista

| Columna | Tipo de Dato | Descripción |
|--------|--------------|-------------|
| **COMPANY_CODE** | VARCHAR2(?) | Código de la compañía (tenant) propietaria de la información. |
| **PRODUCT_CODE** | VARCHAR2(?) | Código único del producto analizado. |
| **DESCRIPTION** | VARCHAR2(?) | Descripción o nombre del producto. |
| **OPTIMAL_ORDER_QUANTITY** | NUMBER | Cantidad óptima recomendada para realizar el pedido del producto. |

---

## Propósito de la Vista
- Determinar la **cantidad óptima de pedido** por producto.
- Apoyar procesos de **planificación de compras e inventario**.
- Servir como insumo para **pronósticos de demanda (forecast)**.
- Facilitar reglas automáticas de **reabastecimiento y optimización de stock**.
- Reducir quiebres de inventario y sobrestock.

---

## Ejemplo de Consulta

```sql
SELECT
    COMPANY_CODE,
    PRODUCT_CODE,
    DESCRIPTION,
    OPTIMAL_ORDER_QUANTITY
FROM VW_ORDER_STATICS_OPTIMAL_QTY
WHERE COMPANY_CODE = 'COMP01';