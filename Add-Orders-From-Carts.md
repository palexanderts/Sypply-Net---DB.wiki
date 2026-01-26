# AddOrdersFromCarts

## Descripción General
El procedimiento **ADD_ORDERS_FROM_CARTS** crea una nueva orden a partir de los productos que están actualmente activados en el carrito de un cliente.  
Este proceso permite definir tanto la **fuente del precio** como la **fuente del sistema** que origina la transacción al generar la orden, mediante los parámetros **P_PRICE_SOURCE** y **P_SYSTEM_SOURCE** respectivamente.

---

## Nombre del Procedimiento
**ADD_ORDERS_FROM_CARTS**

---

## Parámetros

| Parámetro           | Tipo     | Dirección | Descripción |
|---------------------|----------|-----------|-------------|
| **P_COMPANY_CODE**  | VARCHAR2 | IN        | Código de la compañía. |
| **P_CUSTOMER_CODE** | VARCHAR2 | IN        | Identificador del cliente. |
| **OUT_ORDER_ID**    | NUMBER   | OUT       | ID generado para la nueva orden. |
| **P_PRICE_SOURCE**  | VARCHAR2 | IN        | Fuente de precios para la orden. Valor por defecto: `'M'`. |
| **P_SYSTEM_SOURCE** | VARCHAR2 | IN        | Sistema origen desde el cual se genera la orden. Valor por defecto: `EBA_CUST.system_name`. |

---

## Valores Permitidos para `P_PRICE_SOURCE`

| Valor | Descripción |
|------:|-------------|
| **M** | Aplica el **precio estándar** del producto. |
| **P** | Aplica **precios sugeridos por otros vendedores**. |
| **O** | Aplica **precios de ofertas**. |
| **N** | **No aplica precio**, dejando el precio en nulo o según reglas del sistema. |

---

## Comportamiento del Procedimiento

1. Valida la existencia de la compañía y del cliente.  
2. Identifica el **sistema origen** de la transacción a partir de **P_SYSTEM_SOURCE**.  
3. Recupera los productos activados en el carrito del cliente.  
4. Determina el precio de cada producto según el valor de **P_PRICE_SOURCE**.  
5. Crea una nueva orden y genera el encabezado, asociándolo al sistema origen indicado.  
6. Inserta cada producto activado como detalle de la orden.  
7. Devuelve el ID de la orden creada a través de **OUT_ORDER_ID**.  
8. (Opcional) Limpia o marca como procesados los ítems del carrito.

---

## Ejemplo de Llamada (PL/SQL)

### Usando valores por defecto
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