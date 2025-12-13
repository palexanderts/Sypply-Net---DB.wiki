# VwApiMainMenuBarStyle

## Descripción General
La vista **VW_API_MAIN_MENU_BAR_STYLE** proporciona la configuración visual y de estilos de la barra de menú principal del sistema por compañía.  
Está diseñada para que aplicaciones web y móviles puedan renderizar dinámicamente el menú principal respetando la identidad visual corporativa de cada empresa.

Esta vista es clave para la personalización UI/UX en entornos multi–tenant.

---

## Nombre de la Vista
**VW_API_MAIN_MENU_BAR_STYLE**

---

## Columnas

| Columna              | Tipo Lógico | Descripción |
|----------------------|-------------|-------------|
| **COMPANY_CODE**     | VARCHAR2    | Código de la compañía propietaria de la configuración visual. |
| **BACKGROUND_COLOR** | VARCHAR2    | Color de fondo de la barra de menú principal. |
| **TEXT_COLOR**       | VARCHAR2    | Color del texto de los ítems del menú. |
| **HOVER_COLOR**      | VARCHAR2    | Color aplicado al pasar el cursor sobre un ítem. |
| **ACTIVE_COLOR**     | VARCHAR2    | Color del ítem activo o seleccionado. |
| **FONT_FAMILY**      | VARCHAR2    | Fuente tipográfica utilizada en el menú principal. |
| **FONT_SIZE**        | VARCHAR2 / NUMBER | Tamaño de la fuente (ej. `14px`, `1rem`). |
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

- Configurar el estilo visual del menú principal por compañía.
- Soportar personalización visual sin necesidad de cambios en código.
- Unificar la experiencia visual entre distintas plataformas (web, móvil, PWA).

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
FROM VW_API_MAIN_MENU_BAR_STYLE
WHERE COMPANY_CODE = 'COMP01';
