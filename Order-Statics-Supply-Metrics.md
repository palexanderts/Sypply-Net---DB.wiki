# Order Statics Supply Metrics

**Vista técnica:** `VW_ORDER_STATICS_SUPPLY_METRICS`

## Descripción General
La vista `VW_ORDER_STATICS_SUPPLY_METRICS` consolida un **conjunto avanzado de métricas estadísticas de abastecimiento por producto**, utilizadas para **pronósticos de demanda (forecast)**, análisis de variabilidad y **optimización de pedidos**.  

Incluye el cálculo de **EOQ (Economic Order Quantity / Cantidad Económica de Pedido)**, que determina la cantidad óptima a ordenar minimizando los costos totales de inventario (costos de pedido + costos de mantenimiento), junto con otras métricas clave como consumo promedio, desviación estándar y lead time.

---

## Estructura de la Vista

| Columna | Tipo de Dato | Descripción |
|--------|--------------|-------------|
| **COMPANY_CODE** | VARCHAR2(?) | Código de la compañía (tenant) propietaria de la información. |
| **PRODUCT_CODE** | VARCHAR2(?) | Código único del producto analizado. |
| **BRAND** | VARCHAR2(?) | Marca asociada al producto. |
| **PERIODS_CONSIDERED** | NUMBER | Cantidad de períodos históricos considerados en el análisis. |
| **AVG_MONTHLY_QUANTITY** | NUMBER | Promedio mensual de consumo del producto. |
| **TOTAL_QUANTITY** | NUMBER | Cantidad total consumida en los períodos analizados. |
| **QUANTITY_STDDEV** | NUMBER | Desviación estándar del consumo, usada para medir variabilidad. |
| **CV_PERCENT** | NUMBER | Coeficiente de variación (%) que indica la volatilidad de la demanda. |
| **ORDER_COUNT** | NUMBER | Número total de órdenes registradas para el producto. |
| **AVG_DAYS_BETWEEN_ORDERS** | NUMBER | Promedio de días entre órdenes consecutivas. |
| **LEAD_TIME_DAYS** | NUMBER | Tiempo promedio de reposición del producto (lead time). |
| **SUGGESTED_ORDER_QUANTITY** | NUMBER | Cantidad sugerida para el próximo pedido basada en métricas estadísticas. |
| **EOQ_COMPUTED** | NUMBER | **EOQ (Economic Order Quantity)** calculado: cantidad óptima de pedido que minimiza costos de inventario. |
| **LAST_ORDER_DATE** | DATE | Fecha del último pedido registrado del producto. |
| **GENERATED_AT** | DATE | Fecha y hora en que se generaron las métricas. |

---

## Propósito de la Vista
- Proveer métricas estadísticas para **pronósticos de demanda (forecast)**.
- Calcular la **Cantidad Económica de Pedido (EOQ)** por producto.
- Analizar **variabilidad del consumo** mediante desviación estándar y coeficiente de variación.
- Optimizar decisiones de **cuánto y cuándo abastecer**.
- Servir como base para **motores de decisión y abastecimiento automático**.
- Reducir costos de inventario, quiebres de stock y sobreabastecimiento.

---

## Ejemplo de Consulta

```sql
SELECT
    COMPANY_CODE,
    PRODUCT_CODE,
    BRAND,
    AVG_MONTHLY_QUANTITY,
    CV_PERCENT,
    EOQ_COMPUTED,
    SUGGESTED_ORDER_QUANTITY,
    LEAD_TIME_DAYS
FROM VW_ORDER_STATICS_SUPPLY_METRICS
WHERE COMPANY_CODE = 'COMP01';