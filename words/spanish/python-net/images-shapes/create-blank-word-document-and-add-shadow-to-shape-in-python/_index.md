---
category: general
date: 2026-12-01
description: Crear un documento de Word en blanco en Python, luego aprender cómo agregar
  sombra a una forma, aplicar el efecto de sombra y cambiar la opacidad de la sombra
  para documentos pulidos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: es
lastmod: 2026-12-01
og_description: Crear un documento de Word en blanco con Python, luego agregar sombra
  a una forma, aplicar el efecto de sombra y cambiar la opacidad de la sombra para
  documentos pulidos.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Crear documento de Word en blanco y agregar sombra a una forma en Python
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Create blank word document in Python, then learn how to add shadow
    to a shape, apply shadow effect, and change shadow opacity for polished documents.
  headline: Create blank word document and add shadow to shape in Python
  type: TechArticle
tags:
- Aspose.Words
- Python
- Word automation
- Shadow effect
title: Crear documento de Word en blanco y agregar sombra a la forma en Python
url: /es/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crear documento Word en blanco y agregar sombra a una forma en Python

Si necesitas **crear un documento Word en blanco** con Aspose.Words para Python, esta guía te muestra los pasos exactos. También descubrirás **cómo agregar sombra** a una forma, **aplicar efecto de sombra**, y **cambiar la opacidad de la sombra** para un aspecto profesional.

Un documento en blanco es el lienzo para cualquier tarea de automatización de Word. Al final de este tutorial podrás generar un `.docx` vacío, insertar una forma y personalizar la apariencia de su sombra, todo con unas pocas líneas de código Python.

## Lo que necesitarás

Antes de comenzar, asegúrate de tener:

* Python 3.8 o superior.
* El paquete `aspose-words` (`pip install aspose-words`).
* Familiaridad básica con la programación en Python.
* Un IDE o editor de texto de tu preferencia.

Estos requisitos previos garantizan que el código se ejecute sin configuración adicional.

## Crear documento Word en blanco – configuración inicial

El primer paso es instanciar un objeto `Document` vacío. Este objeto representa un archivo Word completamente en blanco que podrás rellenar más adelante con contenido.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` crea una representación en memoria de un archivo `.docx` sin párrafos, tablas ni formas. Partir de una hoja limpia asegura que cualquier formato que añadas esté totalmente bajo tu control.

## Agregar una forma al documento

Una sombra solo puede aplicarse a un objeto de dibujo. Aquí insertamos una forma rectangular simple en la primera página.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` proporciona una API cómoda para insertar objetos. La forma se convierte en el primer hijo del árbol de nodos del documento, lo cual es necesario para el siguiente paso que recupera la forma.

## Cómo agregar sombra a una forma

Ahora localizamos la forma que acabamos de añadir y habilitamos su sombra. El objeto `ShadowFormat` controla cada aspecto visual de la sombra.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Establecer `visible` a `True` activa la sombra. Si el documento no contiene formas, `get_child` lanzaría un error; por lo tanto, asegúrate de que exista una forma antes de llamar a este método (como hicimos en el paso anterior).

## Aplicar configuraciones del efecto de sombra

La apariencia de una sombra se define por el desplazamiento, el radio de desenfoque y el color. Ajustar estos valores te permite imitar la iluminación del mundo real.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` y `offset_y` mueven la sombra respecto a la forma.
* `blur` determina cuán difusa aparece el borde de la sombra.
* `color` te permite elegir cualquier valor RGB; el negro es un valor predeterminado común.

Estos parámetros juntos constituyen la lógica de **aplicar efecto de sombra** que necesitas para la mayoría de los documentos.

## Cambiar la opacidad de la sombra para una apariencia afinada

La opacidad controla cuán transparente se ve la sombra. Un valor de `0` es totalmente transparente, mientras que `1` es completamente opaco.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

Al ajustar `opacity`, puedes crear sutiles indicios de profundidad o sombras audaces y dramáticas. Esto completa la parte de **cambiar la opacidad de la sombra** del tutorial.

## Guardar el documento

Después de configurar la sombra, escribe el documento en disco. Puedes abrir el archivo resultante en Microsoft Word para verificar el efecto.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

Al abrir *ShadowShape.docx*, verás una página en blanco que contiene un rectángulo con una sombra suave, semitransparente, desplazada 5 pt en ambas direcciones.

![Resultado de crear documento Word en blanco con una forma que presenta un efecto de sombra](https://example.com/placeholder-image.png){: .center-image alt="Resultado de crear documento Word en blanco con una forma que presenta un efecto de sombra"}

*La imagen anterior muestra el resultado final: una forma rectangular con una sombra visible aplicada.*

## Ejemplo completo ejecutable

Unir todos los pasos te brinda un script autónomo que puedes ejecutar de inmediato.

```python
import aspose.words as aw

def create_document_with_shadow(output_path: str):
    # Create a blank document
    doc = aw.Document()

    # Insert a rectangle shape
    builder = aw.DocumentBuilder(doc)
    builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)

    # Retrieve the shape and enable shadow
    shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
    shadow = shape.shadow_format
    shadow.visible = True

    # Configure shadow appearance
    shadow.offset_x = 5
    shadow.offset_y = 5
    shadow.blur = 3
    shadow.color = aw.drawing.Color.black

    # Change shadow opacity
    shadow.opacity = 0.5

    # Save the document
    doc.save(output_path)
    print(f"Document saved to {output_path}")

if __name__ == "__main__":
    create_document_with_shadow("ShadowShape.docx")
```

**Salida esperada:** Un archivo llamado *ShadowShape.docx* que contiene una sola página con un rectángulo que proyecta una sombra del 50 % de opacidad, difuminada y desplazada 5 pt.

## Errores comunes y consejos de buenas prácticas

* **Existencia de la forma:** Siempre agrega una forma antes de intentar acceder a su `shadow_format`. Intentar recuperar una forma inexistente genera un `ValueError`.
* **Unidades:** Los desplazamientos y el desenfoque se miden en puntos (1 pt = 1/72 in). Ajusta estos números según el diseño final del documento.
* **Rendimiento:** Habilitar sombras en muchas formas puede aumentar el tamaño del archivo. Úsalas con moderación para encabezados o gráficos destacados.
* **Consistencia de color:** Si tu documento utiliza una paleta de colores corporativa, establece `shadow.color` para que coincida con la paleta y lograr un aspecto coherente.

## Conclusión

Ahora sabes cómo **crear un documento Word en blanco** en Python, **agregar sombra a una forma**, **aplicar efecto de sombra** y **cambiar la opacidad de la sombra** para lograr un estilo visual pulido. El ejemplo completo muestra un flujo de trabajo mínimo pero funcional que puede ampliarse para escenarios más complejos, como múltiples formas, sombras degradadas o opacidad dinámica basada en la entrada del usuario.

### ¿Qué sigue?

* Explora **agregar sombra a una forma** con diferentes valores de `ShapeType` (por ejemplo, `ELLIPSE`, `CLOUD`).
* Combina sombras con otras opciones de formato como biseles o reflejos.
* Automatiza el procesamiento masivo de documentos existentes para añadir un estilo de sombra consistente en toda una suite de informes.

¡Siéntete libre de experimentar con los parámetros e integrar esta técnica en tus propias canalizaciones de generación de documentos! ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Crear documento Word en blanco y agregar sombra a una forma – Guía completa en Python](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [Cómo agregar sombra a una forma de Word usando Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Agregar sombra a una forma en Word con Python – Guía completa](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}