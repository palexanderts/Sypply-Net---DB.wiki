# VwApiOptionsMenuBarStyle

## Descripción General
La vista **VW_API_OPTIONS_MENU_BAR_STYLE** define la configuración visual y de estilos de la barra de menú de opciones del sistema por compañía.  
Esta vista permite personalizar la apariencia de menús secundarios u opciones contextuales, garantizando coherencia visual con la identidad corporativa de cada empresa.

Es especialmente útil para menús de configuración, acciones rápidas y secciones auxiliares de la aplicación.

---

## Nombre de la Vista
**VW_API_OPTIONS_MENU_BAR_STYLE**

---

## Columnas

| Columna              | Tipo Lógico | Descripción |
|----------------------|-------------|-------------|
| **COMPANY_CODE**     | VARCHAR2    | Código de la compañía propietaria de la configuración visual. |
| **BACKGROUND_COLOR** | VARCHAR2    | Color de fondo de la barra de menú de opciones. |
| **TEXT_COLOR**       | VARCHAR2    | Color del texto de los ítems del menú. |
| **HOVER_COLOR**      | VARCHAR2    | Color aplicado al pasar el cursor sobre un ítem. |
| **ACTIVE_COLOR**     | VARCHAR2    | Color del ítem activo o seleccionado. |
| **FONT_FAMILY**      | VARCHAR2    | Fuente tipográfica utilizada en el menú de opciones. |
| **FONT_SIZE**        | VARCHAR2 / NUMBER | Tamaño de la fuente (ej. `13px`, `0.9rem`). |
| **HEIGHT**           | VARCHAR2 / NUMBER | Altura de la barra de menú. |
| **WIDTH**            | VARCHAR2 / NUMBER | Ancho de la barra de menú. |
| **PADDING**          | VARCHAR2    | Espaciado interno (CSS padding). |
| **MARGIN**           | VARCHAR2    | Espaciado externo (CSS margin). |
| **ICON_SET**         | VARCHAR2    | Conjunto de iconos utilizado (ej. FontAwesome, Material Icons). |
| **CSS_CLASS**        | VARCHAR2    | Clase CSS base aplicada al componente. |
| **CUSTOM_CSS**       | CLOB / VARCHAR2 | Estilos CSS personalizados adicionales. |

---

## Uso Típico
Esta vista se utiliza para:

- Personalizar menús de opciones y configuraciones por compañía.
- Mantener consistencia visual entre menús principales y secundarios.
- Adaptar la experiencia visual según roles o contextos de uso.

---

## Ejemplo de Consulta

```sql
SELECT
    COMPANY_CODE,
    BACKGROUND_COLOR,
    TEXT_COLOR,
    HOVER_COLOR,
    ACTIVE_COLOR,
    FONT_FAMILY,
    FONT_SIZE,
    HEIGHT,
    ICON_SET,
    CSS_CLASS,
    CUSTOM_CSS
FROM VW_API_OPTIONS_MENU_BAR_STYLE
WHERE COMPANY_CODE = 'COMP01';
