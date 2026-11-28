---
category: general
date: 2026-11-28
description: Insertar forma usando DocumentBuilder en C# para crear formas agrupadas
  en un archivo DOCX. Sigue esta guía paso a paso de Aspose.Words con código completo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: es
lastmod: 2026-11-28
og_description: Inserta una forma usando DocumentBuilder en C# para crear formas rectangulares
  agrupadas en un archivo DOCX. Aprende el código completo, por qué cada paso es importante
  y cómo ampliarlo.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Insertar forma usando DocumentBuilder en C# – guía completa
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: Cómo insertar una forma usando DocumentBuilder en C#
url: /es/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo insertar shape using DocumentBuilder en C#

Si necesita **insert shape using DocumentBuilder** en un archivo .docx, este tutorial le muestra exactamente cómo hacerlo con Aspose.Words for .NET. Ya sea que esté generando contratos, informes o diagramas personalizados, aprenderá a crear un group shape, agregar un rectangle y guardar el resultado, todo en unas pocas líneas concisas de C#.

Trabajar con formas se vuelve sencillo una vez que comprende la relación entre **DocumentBuilder**, **GroupShape** y los objetos **Rectangle shape** individuales. Al final de esta guía tendrá un fragmento de código reutilizable, sabrá por qué se requiere cada llamada y estará listo para adaptar el patrón a otros tipos de forma.

## Requisitos previos

* .NET 6.0 (o posterior) instalado.
* Una licencia válida de Aspose.Words for .NET o una licencia de evaluación temporal.
* Familiaridad básica con C# y Visual Studio (o cualquier IDE que prefiera).

No se requieren paquetes NuGet adicionales más allá de `Aspose.Words`.

## Qué cubre el tutorial

* Crear un `Document` en blanco y un `DocumentBuilder`.
* Insertar un **group shape** que actúe como contenedor.
* Añadir un **rectangle shape** al contenedor.
* Guardar el documento en disco.
* Extender el patrón a otros tipos de forma.

Verá el programa completo y ejecutable y una breve discusión del propósito de cada paso.

## Paso 1: Configurar el proyecto e importar espacios de nombres

Cree un nuevo proyecto de consola y agregue la referencia a Aspose.Words:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

En `Program.cs` importe los espacios de nombres requeridos:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Estos espacios de nombres le dan acceso a `Document`, `DocumentBuilder` y a las clases relacionadas con formas necesarias para **C# shape insertion**.

## Paso 2: Inicializar el documento y DocumentBuilder

Lo primero que hace cuando desea **insert shape using DocumentBuilder** es crear un `Document` en blanco y adjuntar un `DocumentBuilder` a él. El builder proporciona métodos fluidos para agregar contenido, incluidas formas.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Por qué es importante*: `Document` representa todo el archivo Word en memoria. `DocumentBuilder` es la API principal para poblar ese documento. Sin un builder no puede llamar a `InsertShape` o `InsertGroupShape`.

## Paso 3: Insertar un group shape para actuar como contenedor

Un **group shape** agrupa varios objetos de dibujo para que se muevan y escalen juntos. Esto es útil para diagramas compuestos o cuando desea tratar varias formas como una única unidad.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` devuelve un objeto `GroupShape` posicionado en la ubicación actual del cursor. Más tarde puede ajustar su tamaño, posición o rotación.

## Paso 4: Insertar un rectangle shape y añadirlo al grupo

Ahora añadimos un **rectangle shape**, uno de los tipos de forma más comunes. Puede reemplazar `ShapeType.RECTANGLE` con cualquier otro `ShapeType` (p. ej., `ELLIPSE`, `POLYLINE`) para crear gráficos diferentes.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Por qué usamos `AppendChild`*: El rectangle se crea en la historia principal del documento, pero queremos que pertenezca al grupo. `AppendChild` mueve el rectangle a la colección interna del grupo, asegurando que herede las transformaciones del grupo.

También puede establecer el color de relleno, el estilo de línea o el texto dentro del rectangle:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Estas configuraciones opcionales ilustran cómo personalizar la apariencia de la forma.

## Paso 5: Guardar el documento

Finalmente, persista el documento en disco. El método `Save` escribe automáticamente el archivo DOCX, incluidas todas las formas agrupadas.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Cuando abra el archivo generado en Microsoft Word, verá un único objeto agrupado que contiene un rectangle azul claro etiquetado como “Demo”.

## Ejemplo completo y ejecutable

A continuación se muestra el programa completo que puede copiar, pegar y ejecutar. Incluye todos los pasos anteriores más algunos comentarios útiles.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### Salida esperada

Ejecutar el programa crea `GroupShape.docx`. Al abrir el archivo se muestra:

* Un único **group shape** que contiene un **rectangle shape**.
* El rectangle mide 100 pt × 50 pt, está relleno de azul claro, con un borde azul oscuro y el texto “Demo”.
* El grupo puede seleccionarse como un todo y redimensionarse o rotarse, afectando al rectangle de manera uniforme.

## Extender el patrón

### Añadir más formas

Puede añadir formas adicionales (p. ej., `ShapeType.Ellipse`) al mismo `GroupShape`:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Cambiar la posición del grupo

Después de añadir todas las formas hijas, puede que desee mover todo el grupo:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Usar otros tipos de forma

Aspose.Words admite muchos valores de `ShapeType`, como `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Reemplace `ShapeType.Rectangle` con cualquier otro miembro del enum para obtener diferentes visuales.

## Problemas comunes y consejos profesionales

| Problema | Por qué ocurre | Solución |
|----------|----------------|----------|
| Las formas aparecen en la página incorrecta | El cursor del builder se movió antes de insertar el grupo | Llame a `builder.MoveToDocumentEnd()` o establezca `builder.CurrentParagraph` antes de `InsertGroupShape`. |
| El grupo no contiene la forma | Llamó a `InsertShape` después del grupo pero olvidó `AppendChild` | Siempre use `groupShape.AppendChild(shape)` para adjuntar la forma al grupo. |
| El archivo guardado está corrupto | Falta de licencia que genera marcas de agua de evaluación que truncan el archivo | Aplique una licencia válida (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Conclusión

Ahora sabe cómo **insert shape using DocumentBuilder** para crear gráficos agrupados en un documento Word con C#. La solución completa crea un `GroupShape`, añade un `Rectangle shape`, personaliza su apariencia y guarda el archivo. A partir de aquí puede experimentar con otros tipos de forma, múltiples grupos o posicionamiento dinámico para adaptarse a sus necesidades de generación de documentos.

---

*Próximos pasos*: Explore transformaciones de **group shape** (rotación, escalado), inserte **pictures** dentro de grupos, o genere diagramas tipo flujo combinando varias formas. Todo esto se basa en los mismos fundamentos de **Aspose.Words DocumentBuilder** demostrados aquí.

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarle a dominar características adicionales de la API y explorar enfoques de implementación alternativos en sus propios proyectos.

- [Cómo insertar forma y agrupar múltiples formas usando Aspose.Words DocumentBuilder en C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Crear Group Shape en documento Word usando Aspose.Words para .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Insertar contenido usando DocumentBuilder en Aspose.Words para .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}