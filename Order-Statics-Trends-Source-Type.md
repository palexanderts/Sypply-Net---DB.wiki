# Vista: `VW_ORDER_STATICS_TRENDS_SOURCE_TYPE`

## Descripción General
La vista `VW_ORDER_STATICS_TRENDS_SOURCE_TYPE` expone información **estadística e histórica de órdenes por producto**, segmentada por **tipo de origen (SOURCE_TYPE)**, con el objetivo de **analizar tendencias de demanda según el origen del producto** (por ejemplo: ORIGINAL, CHINO, JAPON, KOREAN).

Esta vista permite identificar **cambios en el comportamiento de consumo**, sustitución de orígenes, preferencias del mercado y apoyar decisiones de **abastecimiento, pricing y optimización de proveedores**.

---

## Estructura de la Vista

| Columna | Tipo de Dato | Descripción |
|-------|--------------|-------------|
| **COMPANY_CODE** | VARCHAR2(?) | Código de la compañía (tenant) propietaria de la información. |
| **PRODUCT_CODE** | VARCHAR2(?) | Código único del producto analizado. |
| **DESCRIPTION** | VARCHAR2(?) | Descripción o nombre del producto. |
| **SOURCE_TYPE** | VARCHAR2(?) | Tipo de origen del producto (ej. ORIGINAL, CHINO, JAPON, KOREAN). |
| **PERIOD** | VARCHAR2 / DATE | Período de análisis de la tendencia (mes, año o rango temporal). |
| **TOTAL_QUANTITY** | NUMBER | Cantidad total ordenada del producto para el origen y período indicado. |

---

## Propósito de la Vista
- Analizar **tendencias de demanda por tipo de origen (Source Type)**.
- Detectar **cambios de preferencia** entre orígenes de un mismo producto.
- Identificar **sustitución de productos** por factores de precio, disponibilidad o calidad.
- Servir como insumo para **Auto Decision Supply** y **Lowest Price Engine**.
- Apoyar decisiones de **abastecimiento estratégico y negociación con proveedores**.
- Exponer información agregada para **reportes, dashboards y consumo vía API**.

---

## Ejemplo de Consulta

```sql
SELECT
    COMPANY_CODE,
    PRODUCT_CODE,
    DESCRIPTION,
    SOURCE_TYPE,
    PERIOD,
    TOTAL_QUANTITY
FROM VW_ORDER_STATICS_TRENDS_SOURCE_TYPE
WHERE COMPANY_CODE = 'COMP01'
ORDER BY PERIOD DESC, SOURCE_TYPE;