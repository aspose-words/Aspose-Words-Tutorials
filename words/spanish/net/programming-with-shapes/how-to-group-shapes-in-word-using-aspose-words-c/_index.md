---
category: general
date: 2026-12-01
description: Aprende cómo agrupar formas en Word con Aspose.Words C#. Esta guía paso
  a paso cubre la creación de formas, la agrupación y el guardado del documento.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: es
lastmod: 2026-12-01
og_description: Cómo agrupar formas en Word usando Aspose.Words C#. Sigue este tutorial
  para crear rectángulos, círculos y agruparlos programáticamente.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Cómo agrupar formas en Word con Aspose.Words – guía completa de C#
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Cómo agrupar formas en Word usando Aspose.Words C#
url: /es/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo agrupar formas en Word usando Aspose.Words C#

Si necesitas **cómo agrupar formas en Word** para un informe, folleto o documento automatizado, esta guía te ofrece una solución lista para ejecutar. Usando la API Aspose.Words C# puedes crear cualquier combinación de rectángulos, elipses o dibujos personalizados y luego agruparlos en una única forma de grupo que se comporta como una unidad.

Agrupar formas simplifica la posición, el cambio de tamaño y la aplicación de formato colectivo—exactamente lo que esperarías al seleccionar manualmente varios objetos en la interfaz de Word. En las siguientes secciones recorreremos cada paso, explicaremos por qué cada llamada es importante y mostraremos el código completo y ejecutable.

También verás cómo la función **agrupación de formas de Aspose.Words** se integra con la **API de formas de Word en C#**, cómo usar el método **InsertGroupShape**, y qué considerar para casos límite como grupos anidados o diferentes formatos de documento.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

* .NET 6.0 (o posterior) instalado – Aspose.Words es compatible con .NET Standard 2.0+.
* Una licencia válida de Aspose.Words (o una clave de evaluación gratuita) para evitar marcas de agua.
* Visual Studio 2022 (o cualquier IDE de C#) para compilar y ejecutar el ejemplo.
* Familiaridad básica con la sintaxis de C# y el modelo de objetos de Word.

No se requieren paquetes NuGet adicionales más allá de `Aspose.Words`.

## Paso 1: Configurar el proyecto e importar espacios de nombres

Crea un nuevo proyecto de consola y agrega el paquete Aspose.Words:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Luego abre `Program.cs` y agrega las directivas `using` requeridas:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Estos espacios de nombres exponen la **API de formas de Word en C#** que te permite crear, posicionar y agrupar formas.

## Paso 2: Crear un documento vacío y un DocumentBuilder

Un `Document` representa el archivo de Word, mientras que un `DocumentBuilder` proporciona una interfaz fluida para insertar contenido.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Por qué es importante*: El builder rastrea el punto de inserción, de modo que cualquier forma que añadas aparecerá donde el cursor se encuentre actualmente.

## Paso 3: Definir las formas individuales

### 3.1 Forma rectangular

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 Forma circular (elipse)

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*Por qué es importante*: Establecer `Left` posiciona el círculo relativo al origen del rectángulo, lo que determina cómo se superponen las dos formas una vez que se agrupan.

## Paso 4: Agrupar las formas juntas

Aspose.Words proporciona el método `InsertGroupShape`, que acepta una matriz de objetos `Shape` y devuelve una nueva forma padre `Shape` que los contiene.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Qué hace el grupo

* Todas las formas hijas se mueven juntas al arrastrar el grupo en Word.
* Cambiar el tamaño del grupo escala proporcionalmente cada hijo.
* Aún puedes acceder a los miembros individuales mediante `group.GetChildNodes(NodeType.Shape, true)` si necesitas un control más fino más adelante.

## Paso 5: Guardar el documento

Finalmente, escribe el documento en disco. Puedes elegir cualquier formato compatible (`.docx`, `.pdf`, `.html`, etc.). Aquí lo guardamos como documento de Word:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

Al abrir `GroupShapeExample.docx` en Microsoft Word, verás un rectángulo con un círculo superpuesto parcialmente, ambos bloqueados dentro de un único grupo.

## Ejemplo completo y ejecutable

A continuación tienes el programa completo que puedes copiar, pegar y ejecutar sin modificaciones (excepto la licencia si la tienes).

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### Salida esperada

Ejecutar el programa imprime una línea de confirmación como:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

Abrir el `.docx` generado muestra las formas agrupadas exactamente como se describió.

## Preguntas frecuentes y manejo de casos límite

| Pregunta | Respuesta |
|----------|-----------|
| **¿Puedo agrupar más de dos formas?** | Sí. Pasa cualquier número de objetos `Shape` a `InsertGroupShape`. |
| **¿Qué pasa si necesito grupos anidados?** | Crea un grupo, luego trata ese grupo como una forma y pásalo a otra llamada `InsertGroupShape`. |
| **¿El grupo funcionará en versiones antiguas de Word (p. ej., Word 2003)?** | Aspose.Words guarda el grupo usando el esquema Office Open XML, que es compatible con Word 2007+. Para archivos `.doc` heredados debes convertir primero el documento al formato más reciente. |
| **¿Cómo desagrupar programáticamente?** | Itera sobre `group.GetChildNodes(NodeType.Shape, true)` e inserta cada hijo de nuevo en el documento, luego elimina la forma de grupo. |
| **¿Hay impacto en el rendimiento con muchos grupos?** | Agrupar en sí es barato; las preocupaciones de rendimiento aparecen solo al manejar miles de formas, caso en el que deberías considerar simplificar el diseño. |

## Consejos profesionales para un agrupamiento de formas robusto

* **Establece `WrapType`** en cada forma hija si necesitas un comportamiento específico de ajuste de texto después de agrupar.
* **Utiliza `RelativeHorizontalPosition`** y `RelativeVerticalPosition` para que el grupo responda a los márgenes de página o columnas.
* **Aplica un relleno transparente** (`FillColor = System.Drawing.Color.Transparent`) al grupo si no deseas que ningún color de fondo interfiera con el contenido subyacente.
* **Licencia temprana**: Llama a `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` antes de crear cualquier documento para evitar marcas de agua de evaluación.

## Conclusión

En este tutorial aprendiste **cómo agrupar formas en Word** usando la biblioteca Aspose.Words C#. Cubrimos la creación de formas individuales, su posicionamiento, el uso del método **InsertGroupShape** y el guardado del resultado. Con el código proporcionado ahora puedes automatizar la creación de diagramas complejos, generar plantillas con marca o construir informes dinámicos que mantengan los gráficos relacionados juntos.

A continuación, explora temas relacionados como **agregar texto a una forma agrupada**, **aplicar efectos de animación** o **exportar el documento agrupado a PDF**—todo alcanzable con la misma **API de agrupación de formas de Aspose.Words**.

¡Feliz codificación, y siéntete libre de experimentar con diferentes formas, colores y jerarquías de grupos para adaptarlos a tus necesidades de automatización de documentos!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}