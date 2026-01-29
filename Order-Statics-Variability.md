# Vista: `VW_ORDER_STATICS_VARIABILITY`

## Descripción General
La vista `VW_ORDER_STATICS_VARIABILITY` expone métricas **estadísticas de variabilidad en la demanda por producto**, enfocadas en medir la **dispersión del consumo histórico** mediante la desviación estándar y el promedio de cantidades ordenadas.

Esta vista es clave para identificar **productos con demanda estable vs demanda volátil**, y sirve como insumo directo para **cálculos de EOQ**, niveles de seguridad (safety stock) y reglas avanzadas de **abastecimiento automático**.

---

## Estructura de la Vista

| Columna | Tipo de Dato | Descripción |
|--------|--------------|-------------|
| **COMPANY_CODE** | VARCHAR2(?) | Código de la compañía (tenant) propietaria de la información. |
| **PRODUCT_CODE** | VARCHAR2(?) | Código único del producto analizado. |
| **DESCRIPTION** | VARCHAR2(?) | Descripción o nombre del producto. |
| **QUANTITY_STDDEV** | NUMBER | Desviación estándar de la cantidad ordenada del producto; mide la **variabilidad de la demanda**. |
| **QUANTITY_AVG** | NUMBER | Promedio histórico de la cantidad ordenada del producto; base para análisis comparativo y cálculo de coeficientes. |

---

## Propósito de la Vista
- Medir la **variabilidad de la demanda** por producto.
- Identificar productos con **consumo estable vs consumo errático**.
- Servir como insumo para:
  - Cálculo de **EOQ (Economic Order Quantity)**.
  - Definición de **stock de seguridad (safety stock)**.
  - Reglas de **Auto Decision Supply**.
- Apoyar decisiones de **planificación de inventario y compras**.
- Exponer métricas estadísticas para **reportes y dashboards analíticos**.

---

## Interpretación de Métricas
- **QUANTITY_STDDEV baja** → Demanda estable.
- **QUANTITY_STDDEV alta** → Demanda volátil.
- **STDDEV / AVG (CV)** → Indicador clave para ajustar EOQ y niveles de inventario.

---

## Ejemplo de Consulta

```sql
SELECT
    COMPANY_CODE,
    PRODUCT_CODE,
    DESCRIPTION,
    QUANTITY_STDDEV,
    QUANTITY_AVG
FROM VW_ORDER_STATICS_VARIABILITY
WHERE COMPANY_CODE = 'COMP01'
ORDER BY QUANTITY_STDDEV DESC;