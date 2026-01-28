# Order Statics Frequency

**Vista técnica:** `VW_ORDER_STATICS_FREQUENCY`

## Descripción General
La vista `VW_ORDER_STATICS_FREQUENCY` expone información **estadística relacionada con la frecuencia de órdenes por producto**, utilizada para analizar **patrones de consumo recurrente** y apoyar **pronósticos de demanda (forecast)** basados en comportamiento histórico.  
Permite identificar qué tan seguido se ordena un producto y el volumen promedio asociado a dicha frecuencia.

---

## Estructura de la Vista

| Columna | Tipo de Dato | Descripción |
|--------|--------------|-------------|
| **COMPANY_CODE** | VARCHAR2(?) | Código de la compañía (tenant) propietaria de la información. |
| **PRODUCT_CODE** | VARCHAR2(?) | Código único del producto analizado. |
| **DESCRIPTION** | VARCHAR2(?) | Descripción o nombre del producto. |
| **ORDER_FREQUENCY** | NUMBER | Frecuencia con la que el producto es ordenado en un período determinado (ej. número de órdenes). |
| **AVG_QUANTITY** | NUMBER | Cantidad promedio ordenada por frecuencia, utilizada como métrica de análisis y forecast. |

---

## Propósito de la Vista
- Analizar la **frecuencia de pedidos por producto**.
- Detectar **productos de alta rotación o consumo recurrente**.
- Servir como insumo para **pronósticos de demanda (forecast)**.
- Apoyar reglas automáticas de **reabastecimiento y planificación**.
- Complementar análisis estadísticos junto a vistas de volumen y promedios.

---

## Ejemplo de Consulta

```sql
SELECT
    COMPANY_CODE,
    PRODUCT_CODE,
    DESCRIPTION,
    ORDER_FREQUENCY,
    AVG_QUANTITY
FROM VW_ORDER_STATICS_FREQUENCY
WHERE COMPANY_CODE = 'COMP01'
ORDER BY ORDER_FREQUENCY DESC;