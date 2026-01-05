# Vista: `VW_API_COMPANY_UI_STYLE`

## Descripción General
La vista `VW_API_COMPANY_UI_STYLE` expone la configuración visual y de estilo de la interfaz de usuario por compañía. Está diseñada para ser consumida por aplicaciones web, móviles y APIs, permitiendo personalizar la apariencia (look & feel) del sistema de forma dinámica según el **COMPANY_CODE**.

---

## Estructura de la Vista

| Columna                   | Tipo de Dato | Descripción |
|---------------------------|--------------|-------------|
| **COMPANY_CODE**          | VARCHAR2(?)  | Código de la compañía (tenant) propietaria del estilo. |
| **CSS_CLASS**             | VARCHAR2(?)  | Nombre de la clase CSS asociada al estilo. |
| **DESCRIPTION**           | VARCHAR2(?)  | Descripción funcional del estilo (ej. botón primario, header, footer). |
| **BACKGROUND_COLOR**      | VARCHAR2(?)  | Color de fondo (HEX, RGB o nombre CSS). |
| **HOVER_COLOR**           | VARCHAR2(?)  | Color aplicado al estado hover. |
| **ACTIVE_COLOR**          | VARCHAR2(?)  | Color aplicado al estado activo/seleccionado. |
| **FONT_FAMILY**           | VARCHAR2(?)  | Familia tipográfica (ej. Poppins, Roboto). |
| **FONT_COLOR**            | VARCHAR2(?)  | Color del texto. |
| **FONT_SIZE**             | NUMBER       | Tamaño de fuente (px, rem, em según convención). |
| **DIMEN_HEIGHT**          | NUMBER       | Altura del componente UI. |
| **DIMEN_WIDTH**           | NUMBER       | Ancho del componente UI. |
| **DIMEN_PADDING_TOP**     | NUMBER       | Padding superior. |
| **DIMEN_PADDING_RIGHT**   | NUMBER       | Padding derecho. |
| **DIMEN_PADDING_BOTTOM**  | NUMBER       | Padding inferior. |
| **DIMEN_PADDING_LEFT**    | NUMBER       | Padding izquierdo. |
| **DIMEN_MARGIN_TOP**      | NUMBER       | Margen superior. |
| **DIMEN_MARGIN_RIGHT**    | NUMBER       | Margen derecho. |
| **DIMEN_MARGIN_BOTTOM**   | NUMBER       | Margen inferior. |
| **DIMEN_MARGIN_LEFT**     | NUMBER       | Margen izquierdo. |

---

## Propósito de la Vista
- Centralizar estilos UI configurables por compañía.
- Permitir personalización dinámica del front-end sin cambios de código.
- Soportar temas corporativos (branding).
- Facilitar integraciones multi-tenant en aplicaciones web y móviles.

---

## Ejemplo de Consulta

```sql
SELECT
    COMPANY_CODE,
    CSS_CLASS,
    DESCRIPTION,
    BACKGROUND_COLOR,
    HOVER_COLOR,
    ACTIVE_COLOR,
    FONT_FAMILY,
    FONT_COLOR,
    FONT_SIZE,
    DIMEN_HEIGHT,
    DIMEN_WIDTH,
    DIMEN_PADDING_TOP,
    DIMEN_PADDING_RIGHT,
    DIMEN_PADDING_BOTTOM,
    DIMEN_PADDING_LEFT,
    DIMEN_MARGIN_TOP,
    DIMEN_MARGIN_RIGHT,
    DIMEN_MARGIN_BOTTOM,
    DIMEN_MARGIN_LEFT
FROM VW_API_COMPANY_UI_STYLE
WHERE COMPANY_CODE = :company_code;
