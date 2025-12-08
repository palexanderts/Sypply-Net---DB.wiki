# AddOrdersFromCarts

## Descripción General
El procedimiento **ADD_ORDERS_FROM_CARTS** crea una nueva orden basada en los productos previamente activados en el carrito de un cliente.  
Solo los ítems marcados como listos para ordenar (por ejemplo, mediante **CHECK_ORDERS_CARTS**) son procesados para generar la orden final.

El procedimiento devuelve el identificador de la orden creada a través del parámetro **OUT_ORDER_ID**, el cual se utiliza luego para confirmar, consultar o mostrar el detalle de la orden.

---

## Nombre del Procedimiento
**ADD_ORDERS_FROM_CARTS**

---

## Parámetros

| Parámetro            | Tipo     | Descripción |
|----------------------|----------|-------------|
| **P_COMPANY_CODE**   | IN       | Código de la compañía. |
| **P_CUSTOMER_CODE**  | IN       | Identificador del cliente. |
| **OUT_ORDER_ID**     | OUT      | ID generado para la nueva orden. |

---

## Comportamiento

1. Valida la compañía y el cliente.  
2. Obtiene todos los productos del carrito del cliente que estén **activados** para ordenar.  
3. Crea un nuevo registro en la tabla de órdenes.  
4. Inserta cada ítem seleccionado del carrito en el detalle de la orden.  
5. Retorna el identificador de la orden creada mediante **OUT_ORDER_ID**.  
6. (Opcional según implementación) Limpia o marca como procesados los ítems del carrito.  

Este procedimiento representa el paso final antes del checkout completo.

---

## Ejemplo de Llamada (PL/SQL)

```sql
DECLARE
    V_ORDER_ID NUMBER;
BEGIN
    ADD_ORDERS_FROM_CARTS(
        P_COMPANY_CODE  => 'COMP01',
        P_CUSTOMER_CODE => 'CUST1001',
        OUT_ORDER_ID    => V_ORDER_ID
    );

    DBMS_OUTPUT.PUT_LINE('ORDER ID: ' || V_ORDER_ID);
END;
/
