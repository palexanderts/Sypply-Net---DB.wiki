# Vista: `VW_API_PAGE_RESOURCES`

## Descripción General
La vista `VW_API_PAGE_RESOURCES` expone recursos informativos y de contacto utilizados en páginas públicas o privadas del sistema, tales como secciones de ayuda, encabezados, pies de página y bloques informativos. Está orientada a consumo por aplicaciones web, móviles y APIs, permitiendo personalizar el contenido por compañía (**COMPANY_CODE**).

---

## Estructura de la Vista

| Columna                | Tipo de Dato | Descripción |
|------------------------|--------------|-------------|
| **COMPANY_CODE**       | VARCHAR2(?)  | Código de la compañía (tenant) propietaria de los recursos. |
| **ANY_QUESTIONS_TEXT** | VARCHAR2(?)  | Texto informativo o de ayuda (ej. “¿Tienes alguna pregunta?”). |
| **ADDRESS**            | VARCHAR2(?)  | Dirección física o comercial de la compañía. |
| **MINI_TITLE**         | VARCHAR2(?)  | Título corto utilizado en secciones informativas o footer. |
| **PHONE**              | VARCHAR2(?)  | Número telefónico de contacto. |
| **ICON_SET**           | VARCHAR2(?)  | Conjunto de íconos utilizado por la UI (ej. FontAwesome, Material Icons). |
| **FACE_BOOK**          | VARCHAR2(?)  | URL o identificador de la página de Facebook. |
| **INSTAGRAM**          | VARCHAR2(?)  | URL o identificador de la cuenta de Instagram. |

---

## Propósito de la Vista
- Centralizar recursos textuales y de contacto de las páginas.
- Permitir personalización de contenido por compañía sin modificar código.
- Facilitar la internacionalización y el branding.
- Estandarizar datos consumidos por front-end y APIs.

---

## Ejemplo de Consulta

```sql
SELECT
    COMPANY_CODE,
    ANY_QUESTIONS_TEXT,
    ADDRESS,
    MINI_TITLE,
    PHONE,
    ICON_SET,
    FACE_BOOK,
    INSTAGRAM
FROM VW_API_PAGE_RESOURCES
WHERE COMPANY_CODE = :company_code;
