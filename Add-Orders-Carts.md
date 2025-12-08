# AddOrdersCarts

## Descripción General
El procedimiento **ADD_ORDERS_CARTS** permite registrar ítems en el carrito de órdenes, asociando un producto y su cantidad a un cliente dentro de una compañía.  
Es utilizado por sistemas de ventas, aplicaciones móviles y APIs que requieren construir un carrito antes de confirmar una orden final.

---

## Nombre del Procedimiento
**ADD_ORDERS_CARTS**

---

## Parámetros

| Parámetro            | Descripción |
|---------------------|-------------|
| **P_COMPANY_CODE**  | Código de la compañía. |
| **P_CUSTOMER_CODE** | Identificador del cliente. |
| **P_PRODUCT_CODE**  | Código del producto a agregar. |
| **P_QUANTITY**      | Cantidad solicitada. |
| **P_REFERENCE**     | Referencia libre asociada al ítem. |
| **P_REFERENCE2**    | Segunda referencia opcional. |
| **P_REFERENCE3**    | Tercera referencia opcional. |
| **P_COMMENTS**      | Comentarios adicionales. |

---

## Comportamiento

1. Valida que la compañía exista.  
2. Valida que el cliente esté registrado y activo.  
3. Confirma que el producto exista y esté disponible.  
4. Inserta el registro en el carrito.  
5. Guarda referencias, comentarios y fecha de creación.  
6. Retorna estatus de éxito o genera excepción.

---

## Ejemplo de Llamada (PL/SQL)

```sql
BEGIN
    ADD_ORDERS_CARTS(
        P_COMPANY_CODE   => 'COMP01',
        P_CUSTOMER_CODE  => 'CUST1001',
        P_PRODUCT_CODE   => 'PRD455',
        P_QUANTITY       => 3,
        P_REFERENCE      => 'REF-01',
        P_REFERENCE2     => 'REF-02',
        P_REFERENCE3     => 'REF-03',
        P_COMMENTS       => 'Agregado desde API'
    );
END;
/
