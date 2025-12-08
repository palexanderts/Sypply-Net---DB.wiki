# CheckOrdersCarts

## Descripción General
El procedimiento **CHECK_ORDERS_CARTS** activa un producto dentro del carrito de órdenes de un cliente, marcándolo como listo para ser ordenado.  
Este proceso se utiliza cuando el cliente selecciona uno o varios ítems del carrito para incluirlos en la orden final, diferenciándolos de los productos que aún están en estado no seleccionado o pendientes.

---

## Nombre del Procedimiento
**CHECK_ORDERS_CARTS**

---

## Parámetros

| Parámetro            | Descripción |
|----------------------|-------------|
| **P_COMPANY_CODE**   | Código de la compañía. |
| **P_CUSTOMER_CODE**  | Identificador del cliente. |
| **P_PRODUCT_CODE**   | Código del producto que será activado para la orden. |
| **P_QUANTITY**       | Cantidad del producto a activar. Es opcional (valor por defecto: `NULL`). |

---

## Comportamiento

1. Valida la existencia de la compañía.  
2. Verifica que el cliente esté registrado.  
3. Evalúa si el producto existe en el carrito.  
4. Activa el producto marcándolo como **seleccionado / listo para ordenar**.  
5. Si se envía **P_QUANTITY**, actualiza la cantidad del ítem activado (si aplica a la lógica interna).  
6. Deja el resto de los productos del carrito sin modificar.

Este procedimiento es clave para flujos donde el usuario no necesariamente compra todo lo que tiene en el carrito, sino solo los productos marcados.

---

## Ejemplo de Llamada (PL/SQL)

### Activar un producto sin especificar cantidad
```sql
BEGIN
    CHECK_ORDERS_CARTS(
        P_COMPANY_CODE  => 'COMP01',
        P_CUSTOMER_CODE => 'CUST1001',
        P_PRODUCT_CODE  => 'PRD500',
        P_QUANTITY      => NULL
    );
END;
/
