# AddOrdersCartsQuantity

## Descripción General
El procedimiento **ADD_ORDERS_CARTS_QUANTITY** permite actualizar o agregar la cantidad de un producto específico dentro del carrito de órdenes de un cliente.  
Este procedimiento es utilizado por APIs y aplicaciones de venta que necesitan ajustar dinámicamente las cantidades de productos en el carrito antes de confirmar una orden.

---

## Nombre del Procedimiento
**ADD_ORDERS_CARTS_QUANTITY**

---

## Parámetros

| Parámetro            | Descripción |
|----------------------|-------------|
| **P_COMPANY_CODE**   | Código de la compañía. |
| **P_CUSTOMER_CODE**  | Código o identificador del cliente. |
| **P_PRODUCT_CODE**   | Código del producto cuya cantidad será actualizada. |
| **P_QUANTITY**       | Cantidad que se registrará (puede representar suma o reemplazo, según la lógica interna). |

---

## Comportamiento

1. Valida la existencia de la compañía.  
2. Verifica que el cliente esté registrado.  
3. Verifica que el producto exista.  
4. Busca si el producto ya existe en el carrito del cliente.  
5. Si existe, actualiza la cantidad.  
6. Si no existe, lo agrega con la cantidad indicada.  
7. Registra fecha y trazabilidad según la lógica interna.  

---

## Ejemplo de Llamada (PL/SQL)

```sql
BEGIN
    ADD_ORDERS_CARTS_QUANTITY(
        P_COMPANY_CODE   => 'COMP01',
        P_CUSTOMER_CODE  => 'CUST1001',
        P_PRODUCT_CODE   => 'PRD200',
        P_QUANTITY       => 5
    );
END;
/
