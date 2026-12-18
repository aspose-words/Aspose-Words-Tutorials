---
category: general
date: 2026-12-01
description: Aprende a usar formas personalizadas de Word en C# para insertar una
  forma rectangular, agrupar varias formas y ocultar la forma de Word en un documento
  de Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: es
lastmod: 2026-12-01
og_description: Custom shapes word en C# te permite insertar una forma rectangular,
  agrupar varias formas y ocultar la forma de Word con unas pocas líneas de código.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Formas personalizadas en Word con C# – insertar, agrupar y ocultar formas
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Cómo trabajar con formas personalizadas en Word con C#
url: /es/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo trabajar con formas personalizadas en Word con C#

Si necesitas trabajar con formas personalizadas en Word en un archivo .docx, esta guía te muestra el proceso completo. Aprenderás cómo insertar una forma rectangular, agrupar varias formas y ocultar una forma de Word usando Aspose.Words para .NET.

Crear y gestionar formas en documentos de Word a menudo parece una tarea de UI separada, pero el control programático te brinda resultados repetibles y automatizados. Este tutorial cubre todo lo que necesitas, desde la configuración del proyecto hasta un ejemplo completamente ejecutable.

## Requisitos previos

* .NET 6.0 SDK o posterior instalado  
* Visual Studio 2022 (o cualquier IDE que soporte .NET)  
* Una licencia de Aspose.Words para .NET (la prueba gratuita funciona para pruebas)  

También necesitas una referencia al paquete NuGet `Aspose.Words`:

```bash
dotnet add package Aspose.Words
```

## Crear formas personalizadas en Word con C#

El primer paso es crear un nuevo objeto `Document` y un `DocumentBuilder`. El builder te brinda métodos para colocar formas en cualquier parte del documento.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

La clase `Document` representa todo el archivo .docx, mientras que `DocumentBuilder` funciona como un cursor que te permite agregar párrafos, tablas y formas.

## Insertar una forma rectangular

Para demostrar **insert rectangle shape**, llama a `InsertShape` con `ShapeType.Rectangle`. El método recibe el tipo de forma y su ancho/alto en puntos (1 pt = 1/72 pulgada).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

El rectángulo ahora está en la página actual. Puedes moverlo más tarde ajustando sus propiedades `Left` y `Top` si es necesario.

## Insertar una forma elíptica (opcional)

Un acompañante común de un rectángulo es una elipse. Añadir una elipse sigue el mismo patrón.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Ambas formas son objetos independientes que puedes manipular individualmente.

## Agrupar varias formas

Cuando deseas tratar varias formas como una sola unidad, **how to group shapes** creando un `GroupShape`. El grupo actúa como un contenedor; cualquier transformación aplicada al grupo afecta a todas las formas hijas.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

En este punto el rectángulo y la elipse están **group multiple shapes** juntos. Puedes rotar, cambiar el tamaño o mover el grupo como un todo.

## Ocultar una forma de Word

A veces necesitas que una forma exista en la estructura del documento pero permanezca invisible para el lector. La propiedad `Hidden` implementa **hide word shape**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

Cuando `Hidden` es `true`, la forma no aparece en el documento renderizado, pero sigue presente en el XML. Esto es útil para almacenar metadatos o marcadores de posición que luego puedes revelar programáticamente.

## Guardar el documento que contiene las formas agrupadas

Finalmente, escribe el documento en disco. El archivo contendrá el grupo oculto, que puedes verificar abriendo el documento en Microsoft Word y activando “Mostrar texto oculto” (Archivo → Opciones → Mostrar).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

Ejecutar el programa crea `GroupedShapes.docx` en la carpeta de salida. Al abrir el archivo no se ven formas visibles porque el grupo está oculto, pero el XML aún hace referencia al rectángulo y a la elipse.

![Ejemplo de formas personalizadas en Word](https://example.com/images/custom-shapes-word.png "Ejemplo de formas personalizadas en Word")

*La captura de pantalla ilustra el grupo oculto (visible solo cuando el texto oculto está habilitado).*

## Variaciones comunes y casos límite

### Añadir más de dos formas

Puedes añadir cualquier número de formas a un `GroupShape`. Simplemente llama a `groupShape.AppendChild` para cada nueva forma. Ten en cuenta que cada hijo debe crearse con la misma instancia de `DocumentBuilder`; de lo contrario, recibirás un `ArgumentException`.

### Cambiar la visibilidad después de guardar

Si necesitas revelar una forma oculta más tarde, carga el documento, localiza el grupo y establece `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Posicionar formas en relación al texto

Por defecto, las formas insertadas están ancladas al párrafo donde se encuentra el builder. Para anclarlas a una página o margen específico, ajusta las propiedades `RelativeHorizontalPosition` y `RelativeVerticalPosition`.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Compatibilidad con versiones anteriores de Word

Aspose.Words escribe el formato moderno Open XML, que Word 2007 y posteriores pueden leer. Si necesitas soportar Word 2003, guarda el documento como `.doc` en lugar de `.docx`. Las API de formas siguen siendo las mismas.

## Consejos prácticos

* **Pro tip:** Establece `Shape.WrapType = WrapType.None` cuando quieras que la forma flote sobre el texto sin afectar el diseño.  
* **Watch out for:** Añadir una forma a un grupo que ya contiene la misma instancia de forma lanzará una `InvalidOperationException`. Siempre crea una forma nueva antes de añadirla.  
* **Performance note:** Agrupar muchas formas puede aumentar el tamaño del archivo porque la geometría de cada forma se almacena por separado. Si solo necesitas un compuesto visual, considera dibujar una sola forma con una ruta compleja en lugar de un grupo.

## Listado completo del código fuente

A continuación se muestra el programa completo, listo para ejecutar. Cópialo en un nuevo proyecto de consola, restaura el paquete NuGet y ejecútalo.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

Ejecutar el programa produce `GroupedShapes.docx`. Al abrir el archivo en Word no se ven formas visibles a menos que se muestre el texto oculto, confirmando que **hide word shape** funcionó como se esperaba.

## Conclusión

Ahora sabes cómo usar **custom shapes word** en C# para insertar una forma rectangular, **group multiple shapes**, y **hide word shape** cuando sea necesario. El ejemplo completo muestra un flujo de trabajo práctico que puedes adaptar a escenarios de generación de documentos más complejos, como diagramas dinámicos, marcadores de posición para datos posteriores o plantillas interactivas.

**Próximos pasos**

* Explora otros tipos de forma como `ShapeType.Polygon` o `ShapeType.Line`.  
* Combina formas agrupadas con controles de contenido para crear plantillas reutilizables.  
* Aprende cómo exportar el documento a PDF manteniendo las propiedades de las formas.

¡Siéntete libre de experimentar con el código, ajustar dimensiones o agregar texto dentro de las formas! Dominar custom shapes word abre la puerta a una automatización de Word sofisticada que va más allá del texto plano. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo insertar una forma y agrupar varias formas usando Aspose.Words DocumentBuilder en C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Crear forma rectangular y agrupar varias formas en C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [Cómo agrupar formas en Word usando C# y Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}