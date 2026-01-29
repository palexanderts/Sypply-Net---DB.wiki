# AutoProductsSupplyMetrics

## Descripción General
El procedimiento **IA_APPLY_AUTO_PRODUCTS_SUPPLY_METRICS** permite **calcular y aplicar métricas automáticas de abastecimiento por producto**, considerando distintos niveles de filtrado como compañía, producto y marca.

Este procedimiento es parte del **motor de análisis de abastecimiento inteligente**, y se utiliza para **generar indicadores clave** (promedios, variabilidad, tendencias y métricas derivadas) que alimentan decisiones automáticas como EOQ, stock de seguridad y reglas de compra.

Puede ejecutarse en modo **solo cálculo** o en modo **aplicación directa** de los resultados sobre las configuraciones del producto.

---

## Nombre del Procedimiento
**IA_APPLY_AUTO_PRODUCTS_SUPPLY_METRICS**

---

## Parámetros

| Parámetro | Tipo | Dirección | Descripción |
|----------|------|-----------|-------------|
| **P_COMPANY_CODE** | VARCHAR2 | IN | Código de la compañía. Si es NULL, se procesan todas las compañías. |
| **P_PRODUCT_CODE** | VARCHAR2 | IN | Código del producto a procesar. Si es NULL, se procesan todos los productos. |
| **P_BRAND** | VARCHAR2 | IN | Marca del producto. Permite aplicar métricas por agrupación de marca. |
| **P_APPLY** | VARCHAR2 | IN | Indica si las métricas calculadas deben aplicarse al producto. Valores esperados: **'Y'** o **'N'**. Por defecto **'N'**. |

---

## Comportamiento

1. Identifica el universo de productos según los filtros recibidos.  
2. Obtiene el historial de consumo y órdenes del producto.  
3. Calcula métricas estadísticas relevantes de abastecimiento.  
4. Evalúa reglas de variabilidad, tendencia y estabilidad de demanda.  
5. Genera métricas de soporte para decisiones automáticas.  
6. Si **P_APPLY = 'Y'**, persiste las métricas calculadas en las tablas de configuración del producto.  
7. Si **P_APPLY = 'N'**, ejecuta el cálculo sin afectar datos productivos.  

---

## Valores Permitidos para `P_APPLY`

| Valor | Descripción |
|-------|-------------|
| **Y** | Aplica y guarda las métricas calculadas en el sistema. |
| **N** | Solo calcula las métricas sin aplicar cambios. |

---

## Casos de Uso Comunes
- Recalcular métricas de abastecimiento para todos los productos.  
- Ejecutar análisis por marca para ajustes masivos.  
- Actualizar métricas de un producto específico tras cambios en su demanda.  
- Simular resultados antes de aplicar reglas automáticas.  

---

## Ejemplo de Llamada (PL/SQL)

```sql
BEGIN
    IA_APPLY_AUTO_PRODUCTS_SUPPLY_METRICS(
        P_COMPANY_CODE => 'COMP01',
        P_PRODUCT_CODE => 'PRD1001',
        P_BRAND        => 'ACME',
        P_APPLY        => 'Y'
    );
END;
/