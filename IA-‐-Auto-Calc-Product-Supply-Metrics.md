# AutoCalcProductsSupplyMetrics

## Descripción General
El procedimiento **IA_APPLY_AUTO_CALC_PRODUCTS_SUPPLY_METRICS** ejecuta el cálculo automático de métricas de abastecimiento por producto, utilizando información histórica de órdenes para generar indicadores estadísticos y operativos que apoyan la toma de decisiones de inventario y compras.

Este proceso es utilizado por el motor de **Supply Analytics / Auto Decision**, alimentando vistas analíticas y reglas automáticas relacionadas con variabilidad, tendencias, frecuencia y cantidad óptima de pedido (EOQ).

---

## Nombre del Procedimiento
**IA_APPLY_AUTO_CALC_PRODUCTS_SUPPLY_METRICS**

---

## Parámetros

| Parámetro | Descripción |
|----------|-------------|
| **P_COMPANY_CODE** | Código de la compañía. Si es NULL, el proceso se ejecuta para todas las compañías. |
| **P_MONTHS_IN_HISTORY** | Cantidad de meses históricos a considerar para el análisis estadístico. Valor por defecto: 6. |
| **P_ORDER_COST** | Costo de realizar una orden (Order Cost – Co) utilizado para el cálculo de EOQ. Si es NULL, se usa la configuración por defecto. |
| **P_HOLDING_COST** | Costo de mantenimiento de inventario (Holding Cost – Ch) usado en el cálculo de EOQ. |

---

## Comportamiento

1. Filtra la información por compañía y ventana histórica definida.  
2. Consolida el histórico de órdenes por producto.  
3. Calcula métricas estadísticas de demanda:
   - Promedio de cantidad.
   - Desviación estándar.
   - Variabilidad de consumo.  
4. Analiza tendencias y frecuencia de pedidos.  
5. Calcula la **cantidad óptima de pedido (EOQ)** usando los costos proporcionados o los valores por defecto.  
6. Actualiza las métricas consolidadas para su consumo por vistas analíticas y procesos automáticos.  

---

## Ejemplo de Llamada (PL/SQL)

```sql
BEGIN
    IA_APPLY_AUTO_CALC_PRODUCTS_SUPPLY_METRICS(
        P_COMPANY_CODE      => 'COMP01',
        P_MONTHS_IN_HISTORY => 6,
        P_ORDER_COST        => 150,
        P_HOLDING_COST      => 0.25
    );
END;
/