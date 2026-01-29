# Vista: `VW_ORDER_STATICS_TRENDS_BRAND`

## Descripción General
La vista `VW_ORDER_STATICS_TRENDS_BRAND` expone información **estadística e histórica de órdenes por producto y marca**, orientada al **análisis de tendencias de demanda** a lo largo del tiempo.  
Permite identificar **comportamientos de consumo por marca**, variaciones temporales y patrones de crecimiento o decrecimiento, siendo un insumo clave para **análisis estratégico, forecast avanzado y decisiones de abastecimiento**.

---

## Estructura de la Vista

| Columna | Tipo de Dato | Descripción |
|--------|--------------|-------------|
| **COMPANY_CODE** | VARCHAR2(?) | Código de la compañía (tenant) propietaria de la información. |
| **PRODUCT_CODE** | VARCHAR2(?) | Código único del producto analizado. |
| **DESCRIPTION** | VARCHAR2(?) | Descripción o nombre del producto. |
| **BRAND** | VARCHAR2(?) | Marca asociada al producto, utilizada para análisis comparativo y segmentación. |
| **PERIOD** | VARCHAR2 / DATE | Período de análisis de la **tendencia de demanda**, como mes, año o intervalo temporal. |
| **TOTAL_QUANTITY** | NUMBER | Cantidad total ordenada del producto por marca en el período indicado. |

---

## Propósito de la Vista
- Analizar **tendencias de demanda por marca y producto**.
- Detectar **crecimientos, caídas o estacionalidades** en el consumo.
- Comparar desempeño de **marcas dentro de un mismo producto o categoría**.
- Servir como complemento del **Forecast de demanda**.
- Alimentar reglas avanzadas de **Auto Decision Supply**.
- Proveer datos agregados para **reportes, dashboards y analítica estratégica**.

---

## Ejemplo de Consulta

```sql
SELECT
    COMPANY_CODE,
    PRODUCT_CODE,
    DESCRIPTION,
    BRAND,
    PERIOD,
    TOTAL_QUANTITY
FROM VW_ORDER_STATICS_TRENDS_BRAND
WHERE COMPANY_CODE = 'COMP01'
ORDER BY BRAND, PERIOD DESC;