# Vista: `VW_ORDER_STATICS_FORECAST`

## Descripción General
La vista `VW_ORDER_STATICS_FORECAST` expone información **estadística e histórica de órdenes por producto**, utilizada específicamente para **pronósticos de demanda (forecast)**.  
Consolida cantidades totales y promedios por período, sirviendo como base para **modelos predictivos**, planificación de inventario y procesos automáticos de abastecimiento.

---

## Estructura de la Vista

| Columna | Tipo de Dato | Descripción |
|--------|--------------|-------------|
| **COMPANY_CODE** | VARCHAR2(?) | Código de la compañía (tenant) propietaria de la información. |
| **PRODUCT_CODE** | VARCHAR2(?) | Código único del producto analizado. |
| **DESCRIPTION** | VARCHAR2(?) | Descripción o nombre del producto. |
| **PERIOD** | VARCHAR2 / DATE | Período de análisis del **pronóstico de demanda (forecast)**, como mes, año o rango temporal. |
| **TOTAL_QUANTITY** | NUMBER | Cantidad total ordenada del producto en el período indicado. |
| **AVG_QUANTITY** | NUMBER | Promedio de cantidad ordenada del producto en el período, usado como métrica base de forecast. |

---

## Propósito de la Vista
- Proveer datos consolidados para **pronósticos de demanda (forecast)**.
- Servir como insumo para **modelos predictivos y reglas automáticas de abastecimiento**.
- Analizar el comportamiento histórico de consumo por producto.
- Apoyar la **planificación de compras e inventario**.
- Exponer información agregada para **reportes, dashboards y consumo vía API**.

---

## Ejemplo de Consulta

```sql
SELECT
    COMPANY_CODE,
    PRODUCT_CODE,
    DESCRIPTION,
    PERIOD,
    TOTAL_QUANTITY,
    AVG_QUANTITY
FROM VW_ORDER_STATICS_FORECAST
WHERE COMPANY_CODE = 'COMP01'
ORDER BY PERIOD DESC;