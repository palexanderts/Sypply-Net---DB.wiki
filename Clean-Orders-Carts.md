# CleanOrdersCarts

## Descripción General
El procedimiento **CLEAN_ORDERS_CARTS** elimina todos los productos asociados al carrito de órdenes de un cliente específico.  
Es utilizado por aplicaciones y APIs cuando se requiere reiniciar el carrito por completo, ya sea por cancelación, reinicio de proceso o limpieza de datos temporales.

---

## Nombre del Procedimiento
**CLEAN_ORDERS_CARTS**

---

## Parámetros

| Parámetro            | Descripción |
|----------------------|-------------|
| **P_COMPANY_CODE**   | Código de la compañía. |
| **P_CUSTOMER_CODE**  | Identificador único del cliente cuyo carrito será limpiado. |

---

## Comportamiento

1. Valida que la compañía exista.  
2. Valida que el cliente esté registrado.  
3. Elimina todos los registros del carrito asociados al cliente.  
4. Cierra la operación sin retornar valores (a menos que exista manejo de excepciones personalizado).  

---

## Ejemplo de Llamada (PL/SQL)

```sql
BEGIN
    CLEAN_ORDERS_CARTS(
        P_COMPANY_CODE  => 'COMP01',
        P_CUSTOMER_CODE => 'CUST1001'
    );
END;
/
