# AutoDecisionSupplyLowestPrice

## Descripción General
El procedimiento **IA_APPLY_AUTO_DEC_SUPPLY_LOWEST_PRICE** ejecuta la **lógica automática de decisión de abastecimiento basada en el menor precio**, evaluando proveedores disponibles para un producto específico dentro de una compañía.

Este procedimiento forma parte del **Supply Decision Engine**, y es utilizado para **seleccionar el proveedor óptimo** considerando criterios de costo, disponibilidad y reglas de abastecimiento definidas por el sistema.

---

## Nombre del Procedimiento
**PROD_SUPPLY.IA_APPLY_AUTO_DEC_SUPPLY_LOWEST_PRICE**

---

## Parámetros

| Parámetro | Tipo | Dirección | Descripción |
|----------|------|-----------|-------------|
| **P_COMPANY_CODE** | VARCHAR2 | IN | Código de la compañía donde se ejecuta la decisión de abastecimiento. |
| **P_PRODUCT_CODE** | VARCHAR2 | IN | Código del producto para el cual se evaluará el proveedor con menor precio. |
| **P_PROVIDER_CODE** | VARCHAR2 | IN | Código del proveedor candidato. Si se envía, se valida contra el mejor proveedor calculado. |

---

## Comportamiento

1. Valida la existencia y vigencia de la compañía.  
2. Confirma que el producto esté registrado y habilitado para abastecimiento automático.  
3. Obtiene los proveedores asociados al producto.  
4. Evalúa precios vigentes, condiciones comerciales y reglas de prioridad.  
5. Determina el **proveedor con el menor precio efectivo**.  
6. Compara el proveedor calculado con el proveedor recibido (si aplica).  
7. Aplica o registra la decisión de abastecimiento resultante.  

---

## Consideraciones Operativas
- El precio evaluado puede incluir reglas adicionales como descuentos, moneda y vigencia.  
- Puede ser invocado como parte de procesos masivos o flujos unitarios de validación.  
- Es un componente clave para optimización de costos en compras automáticas.  

---

## Ejemplo de Llamada (PL/SQL)

```sql
BEGIN
    PROD_SUPPLY.IA_APPLY_AUTO_DEC_SUPPLY_LOWEST_PRICE(
        P_COMPANY_CODE  => 'COMP01',
        P_PRODUCT_CODE  => 'PRD1001',
        P_PROVIDER_CODE => 'SUPP045'
    );
END;
/