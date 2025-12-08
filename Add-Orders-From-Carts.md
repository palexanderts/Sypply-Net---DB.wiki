# AddOrdersFromCarts

## Descripción General
El procedimiento **ADD_ORDERS_FROM_CARTS** crea una nueva orden a partir de los productos que están actualmente activados en el carrito de un cliente.  
Este proceso permite definir la fuente del precio aplicado al generar la orden mediante el parámetro **P_PRICE_SOURCE**.

---

## Nombre del Procedimiento
**ADD_ORDERS_FROM_CARTS**

---

## Parámetros

| Parámetro            | Tipo     | Dirección | Descripción |
|----------------------|----------|-----------|-------------|
| **P_COMPANY_CODE**   | IN       | IN        | Código de la compañía. |
| **P_CUSTOMER_CODE**  | IN       | IN        | Identificador del cliente. |
| **OUT_ORDER_ID**     | OUT      | OUT       | ID generado para la nueva orden. |
| **P_PRICE_SOURCE**   | IN       | IN        | Fuente de precios para la orden. Valor por defecto: `'M'`. |

---

## Valores Permitidos para `P_PRICE_SOURCE`

| Valor | Descripción |
|-------|-------------|
| **M** | Aplica el **precio estándar** del producto. |
| **P** | Aplica **precios sugeridos por otros vendedores**. |
| **O** | Aplica **precios de ofertas**. |
| **N** | **No aplica precio**, dejando el precio en nulo o según reglas del sistema. |

---

## Comportamiento del Procedimiento

1. Valida la existencia de la compañía y del cliente.  
2. Recupera los productos activados en el carrito del cliente.  
3. Determina el precio de cada producto según el valor de **P_PRICE_SOURCE**.  
4. Crea una nueva orden y genera un encabezado de la misma.  
5. Inserta cada producto activado como detalle de la orden.  
6. Devuelve el ID de la orden creada a través de **OUT_ORDER_ID**.  
7. (Opcional) Limpia o marca como procesados los ítems del carrito.

---

## Ejemplo de Llamada (PL/SQL)

### Usando la fuente de precios por defecto (`'M'`)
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
