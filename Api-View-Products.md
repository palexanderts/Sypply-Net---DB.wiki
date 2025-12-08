# Vista: `VW_API_ORDERS_CARTS`

## Descripción General
La vista `VW_API_ORDERS_CARTS` consolida la información relacionada con los carritos de pedidos generados por los clientes. Contiene referencias a los productos seleccionados, cantidades, identificadores del cliente y metadatos adicionales. Está diseñada para consumo API, aplicaciones móviles o web, y procesos que requieren la previsualización, modificación o integración de carritos antes de convertirse en órdenes de venta.

---

## Estructura de la Vista

| Columna          | Tipo de Dato | Descripción |
|------------------|--------------|-------------|
| **COMPANY_CODE** | VARCHAR2(?)  | Código de la compañía a la que pertenece el carrito o la transacción. |
| **CUSTOMER_CODE**| VARCHAR2(?)  | Identificador del cliente que creó o posee el carrito. |
| **PRODUCT_CODE** | VARCHAR2(?)  | Código del producto añadido al carrito. |
| **QUANTITY**     | NUMBER(?)    | Cantidad del producto registrada en el carrito. |
| **REFERENCE**    | VARCHAR2(?)  | Referencia primaria asociada al carrito o línea del carrito. |
| **REFERENCE2**   | VARCHAR2(?)  | Referencia secundaria para propósitos complementarios o de integración. |
| **REFERENCE3**   | VARCHAR2(?)  | Referencia adicional para operaciones específicas del negocio. |
| **COMMENTS**     | VARCHAR2(?)  | Comentarios ingresados por el usuario o generados por el sistema. |
| **CREATED**      | DATE         | Fecha y hora de creación del registro en el carrito. |

---

## Propósito de la Vista
- Proveer un punto único para recuperar el estado del carrito de compra de un cliente.
- Facilitar integraciones con aplicaciones móviles o web para administración de carritos.
- Permitir validaciones previas antes de la conversión del carrito en una orden final.
- Capacitar a los módulos comerciales para análisis preliminar de intención de compra.
- Estandarizar valores y referencias utilizadas en procesos externos de venta.

---

## Ejemplo de Consulta
```sql
SELECT
    COMPANY_CODE,
    CUSTOMER_CODE,
    PRODUCT_CODE,
    QUANTITY,
    REFERENCE,
    REFERENCE2,
    REFERENCE3,
    COMMENTS,
    CREATED
FROM VW_API_ORDERS_CARTS
WHERE CUSTOMER_CODE = 'CUST001'
ORDER BY CREATED DESC;
