# Get Html Warning Label

## Descripción General
La función **GET_HTML_WARNING_LABEL** permite generar dinámicamente un bloque HTML de advertencia visual dentro de la interfaz del sistema.

Recibe un texto como parámetro y retorna un contenedor HTML estructurado con estilos predefinidos (`message-box indicators_warn`), utilizado para mostrar mensajes informativos o advertencias importantes dentro de formularios, dashboards o procesos del sistema.

El resultado se devuelve en formato **CLOB**, permitiendo manejar textos largos sin limitaciones.

---

## Nombre de la Función
**GET_HTML_WARNING_LABEL**

---

## Parámetro

| Parámetro | Tipo | Dirección | Descripción |
|-----------|------|-----------|-------------|
| **P_TEXT** | VARCHAR2 | IN | Texto dinámico que se mostrará dentro del mensaje de advertencia. |

---

## Valor Retornado

| Tipo | Descripción |
|------|-------------|
| **CLOB** | Contenido HTML formateado con el mensaje de advertencia. |

---

## Estructura HTML Generada

```html
<div class="message-box indicators_warn">
   <strong>Importante:</strong>
   <br>
   {P_TEXT}
</div>
