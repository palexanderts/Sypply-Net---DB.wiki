# DeleteOrdersCarts

## Descripción General
El procedimiento **DELETE_ORDERS_CARTS** elimina un producto específico del carrito de órdenes de un cliente.  
Se utiliza cuando el cliente decide remover un ítem individual sin limpiar completamente el carrito, permitiendo un control más granular durante el proceso de compra.

---

## Nombre del Procedimiento
**DELETE_ORDERS_CARTS**

---

## Parámetros

| Parámetro            | Descripción |
|----------------------|-------------|
| **P_COMPANY_CODE**   | Código de la compañía. |
| **P_CUSTOMER_CODE**  | Identificador único del cliente. |
| **P_PRODUCT_CODE**   | Código del producto que se eliminará del carrito. |

---

## Comportamiento

1. Verifica que la compañía exista.  
2. Valida que el cliente esté registrado.  
3. Valida que el producto exista en el carrito del cliente.  
4. Elimina únicamente el producto indicado del carrito.  
5. Mantiene intactos los demás productos del carrito.  

---

## Ejemplo de Llamada (PL/SQL)

```sql
BEGIN
    DELETE_ORDERS_CARTS(
        P_COMPANY_CODE  => 'COMP01',
        P_CUSTOMER_CODE => 'CUST1001',
        P_PRODUCT_CODE  => 'PRD200'
    );
END;
/
