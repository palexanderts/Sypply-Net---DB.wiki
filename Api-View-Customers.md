# Vista: `VW_API_CUSTOMERS`

## Descripción General
La vista `VW_API_CUSTOMERS` expone la información principal de los clientes registrados en el sistema, incluyendo datos de contacto, identidad, localización geográfica y metadatos de país. Está orientada a integraciones API, aplicaciones móviles, portales comerciales y procesos internos de ventas.

---

## Estructura de la Vista

| Columna              | Tipo de Dato | Descripción |
|----------------------|--------------|-------------|
| **COMPANY_CODE**     | VARCHAR2(?)  | Código de la compañía (tenant) asociada al cliente. |
| **COLOR**            | VARCHAR2(?)  | Código de color asignado al cliente (uso visual o categorización interna). |
| **ADDRESS**          | VARCHAR2(?)  | Dirección física del cliente. |
| **RNC**              | VARCHAR2(?)  | Registro Nacional de Contribuyente (identificación fiscal). |
| **NAME**             | VARCHAR2(?)  | Nombre completo o razón social del cliente. |
| **PHONE**            | VARCHAR2(?)  | Número telefónico del cliente. |
| **IS_DEMO**          | CHAR(1)      | Indica si el cliente es de demostración: **Y = Sí**, **N = No**. |
| **COUNTRY_NAME**     | VARCHAR2(?)  | Nombre del país asociado al cliente. |
| **CITY_NAME**        | VARCHAR2(?)  | Nombre de la ciudad del cliente. |
| **COUNTRY_ISO3**     | CHAR(3)      | Código ISO 3166-1 alfa-3 del país. |
| **COUNTRY_ISO2**     | CHAR(2)      | Código ISO 3166-1 alfa-2 del país. |
| **COUNTRY_EMOJI**    | VARCHAR2(?)  | Emoji representativo del país. |
| **COUNTRY_EMOJIU**   | VARCHAR2(?)  | Emoji del país en formato Unicode. |
| **COUNTRY_CODE**     | VARCHAR2(?)  | Código telefónico internacional del país (ej. +1, +34). |
| **POSTAL_CODE**      | VARCHAR2(?)  | Código postal de la dirección del cliente. |

---

## Propósito de la Vista
- Centralizar datos relevantes de clientes para consumo API.
- Estandarizar la identidad del cliente para módulos de ventas, órdenes, facturación y logística.
- Facilitar integraciones móviles o web para catálogos, pedidos o monitoreo.
- Exponer un conjunto reducido de columnas necesarias para aplicaciones de front-end.

---

## Ejemplo de Consulta

```sql
SELECT
    COMPANY_CODE,
    COLOR,
    ADDRESS,
    RNC,
    NAME,
    PHONE,
    IS_DEMO,
    COUNTRY_NAME,
    CITY_NAME,
    COUNTRY_ISO3,
    COUNTRY_ISO2,
    COUNTRY_CODE,
    POSTAL_CODE
FROM VW_API_CUSTOMERS
WHERE IS_DEMO = 'N';

## Modelo C# – `CustomerModel`

```cs
public class CustomerModel
{
    public string CompanyCode { get; set; }
    public string Color { get; set; }
    public string Address { get; set; }
    public string Rnc { get; set; }
    public string Name { get; set; }
    public string Phone { get; set; }
    public bool IsDemo { get; set; }

    public string CountryName { get; set; }
    public string CityName { get; set; }
    public string CountryIso3 { get; set; }
    public string CountryIso2 { get; set; }
    public string CountryEmoji { get; set; }
    public string CountryEmojiU { get; set; }
    public string CountryCode { get; set; }
    public string PostalCode { get; set; }
}

