# VwApiCategoriesMenuBarStyle

## Descripción General
La vista **VW_API_CATEGORIES_MENU_BAR_STYLE** expone la configuración visual y de estilo de la barra de menú de categorías de productos por compañía.  
Permite a aplicaciones web obtener dinámicamente los estilos necesarios para renderizar la barra de navegación según la identidad visual de cada empresa.

Esta vista está orientada a personalización UI/UX multi–tenant.

---

## Nombre de la Vista
**VW_API_CATEGORIES_MENU_BAR_STYLE**

---

## Columnas

| Columna            | Tipo Lógico | Descripción |
|--------------------|-------------|-------------|
| **COMPANY_CODE**   | VARCHAR2    | Código de la compañía propietaria de la configuración visual. |
| **BACKGROUND_COLOR** | VARCHAR2 | Color de fondo de la barra de menú. |
| **TEXT_COLOR**     | VARCHAR2    | Color del texto de los ítems del menú. |
| **HOVER_COLOR**    | VARCHAR2    | Color aplicado al pasar el cursor sobre un ítem. |
| **ACTIVE_COLOR**   | VARCHAR2    | Color del ítem activo o seleccionado. |
| **FONT_FAMILY**    | VARCHAR2    | Fuente tipográfica utilizada en la barra de menú. |
| **FONT_SIZE**      | VARCHAR2 / NUMBER | Tamaño de la fuente (ej. `14px`, `1rem`). |
| **HEIGHT**         | VARCHAR2 / NUMBER | Altura de la barra de menú. |
| **WIDTH**          | VARCHAR2 / NUMBER | Ancho de la barra de menú. |
| **PADDING**        | VARCHAR2    | Espaciado interno (CSS padding). |
| **MARGIN**         | VARCHAR2    | Espaciado externo (CSS margin). |
| **ICON_SET**       | VARCHAR2    | Conjunto de iconos utilizado (ej. FontAwesome, Material Icons). |
| **CSS_CLASS**      | VARCHAR2    | Clase CSS base aplicada al componente. |
| **CUSTOM_CSS**     | CLOB / VARCHAR2 | Estilos CSS personalizados adicionales. |
| **CREATED_AT**     | DATE / TIMESTAMP | Fecha de creación del registro. |
| **UPDATED_AT**     | DATE / TIMESTAMP | Fecha de última actualización del registro. |

---

## Uso Típico
Esta vista se utiliza para:

- Renderizar barras de menú dinámicas por compañía.
- Personalizar colores, tipografías y dimensiones sin cambios en código.
- Soportar múltiples estilos visuales en un mismo sistema (multi-empresa).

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
FROM VW_API_CATEGORIES_MENU_BAR_STYLE
WHERE COMPANY_CODE = 'COMP01';
