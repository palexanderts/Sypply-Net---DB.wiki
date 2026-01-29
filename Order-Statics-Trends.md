# Order Statics Trends

**Vista técnica:** `VW_ORDER_STATICS_TRENDS`

## Descripción General
La vista `VW_ORDER_STATICS_TRENDS` expone información **histórica agregada por períodos**, utilizada para **análisis de tendencias de consumo por producto**.  
Permite identificar **crecimientos, caídas o patrones estacionales** en la demanda, sirviendo como base para **pronósticos de demanda (forecast)** y planificación de abastecimiento.

---

## Estructura de la Vista

| Columna | Tipo de Dato | Descripción |
|--------|--------------|-------------|
| **COMPANY_CODE** | VARCHAR2(?) | Código de la compañía (tenant) propietaria de la información. |
| **PRODUCT_CODE** | VARCHAR2(?) | Código único del producto analizado. |
| **DESCRIPTION** | VARCHAR2(?) | Descripción o nombre del producto. |
| **PERIOD** | VARCHAR2 / DATE | Período de análisis de la tendencia (ej. mes, año, período fiscal). |
| **TOTAL_QUANTITY** | NUMBER | Cantidad total ordenada del producto en el período. |

---

## Propósito de la Vista
- Analizar **tendencias históricas de consumo** por producto.
- Detectar **patrones de crecimiento, caída o estacionalidad**.
- Servir como base para **pronósticos de demanda (forecast)**.
- Apoyar la **planificación de compras e inventario**.
- Complementar análisis estadísticos junto a vistas de forecast y frecuencia.

---

## Ejemplo de Consulta

```sql
SELECT
    COMPANY_CODE,
    PRODUCT_CODE,
    DESCRIPTION,
    PERIOD,
    TOTAL_QUANTITY
FROM VW_ORDER_STATICS_TRENDS
WHERE COMPANY_CODE = 'COMP01'
ORDER BY PERIOD;