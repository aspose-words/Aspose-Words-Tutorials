---
category: general
date: 2026-11-28
description: Crea un documento de Word con un control de texto sin formato rápidamente.
  Aprende paso a paso cómo insertar un SDT de texto sin formato en un archivo de Word
  usando Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create word document
- insert plain text control
language: es
lastmod: 2026-11-28
og_description: Crea un documento Word con un control de texto sin formato en C#.
  Sigue esta guía completa para agregar etiquetas de documento estructurado usando
  Aspose.Words.
og_image_alt: Screenshot showing a Word document with a plain‑text control inserted
og_title: Crear documento Word con un control de texto sin formato – Guía C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Create word document with a plain‑text control quickly. Learn step‑by‑step
    how to insert a plain text SDT in a Word file using Aspose.Words.
  headline: Create word document with a plain‑text control in C# using Aspose.Words
  type: TechArticle
- description: Create word document with a plain‑text control quickly. Learn step‑by‑step
    how to insert a plain text SDT in a Word file using Aspose.Words.
  name: Create word document with a plain‑text control in C# using Aspose.Words
  steps:
  - name: Why each part matters
    text: '| Line | Reason | |------|--------| | `new Document()` | Starts with a
      clean **create word document** canvas. | | `new DocumentBuilder(doc)` | Provides
      a fluent API for inserting nodes without manually managing the DOM. | | `new
      StructuredDocumentTag(..., SdtType.PlainText, ...)` | This is the core '
  - name: 4.1 Change the control type
    text: 'If you need a richer input (rich text, dropdown, checkbox), replace `SdtType.PlainText`
      with another enum value:'
  - name: 4.2 Set a default value instead of placeholder text
    text: '```csharp sdt.PlaceholderText = "Full name"; ```'
  - name: 4.3 Save to other formats
    text: 'Aspose.Words can export to PDF, HTML, and more:'
  - name: 4.4 Add the control inside an existing document
    text: 'If you already have a template (`Template.docx`), load it instead of creating
      a new `Document`:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
- Structured Document Tag
title: Crear documento Word con un control de texto sin formato en C# usando Aspose.Words
url: /es/net/programming-with-sdt/create-word-document-with-a-plain-text-control-in-c-using-as/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crear documento Word con un control de texto sin formato en C# usando Aspose.Words

Si necesita **create word document** que contenga campos interactivos, esta guía le muestra cómo **insert plain text control** (una Structured Document Tag, o SDT) usando la biblioteca Aspose.Words. Al final del tutorial tendrá un archivo `.docx` totalmente funcional con un control de contenido de texto sin formato con título listo para la entrada del usuario.

Crear un documento Word con un control es un requisito común para contratos, formularios y plantillas de captura de datos. Los pasos a continuación cubren la configuración del proyecto, la explicación del código y variaciones opcionales para que pueda adaptar la solución a sus propios escenarios.

---

## Lo que necesitará

- .NET 6.0 SDK o posterior (el código también funciona con .NET Framework 4.7+)
- Visual Studio 2022 (o cualquier IDE de C#)
- Aspose.Words for .NET 23.11 o más reciente – puede obtener una prueba gratuita o una copia con licencia desde el [Aspose website](https://products.aspose.com/words/net/).
- Familiaridad básica con C# y el concepto de Structured Document Tags (SDTs).

---

## Paso 1: Configurar un nuevo proyecto de consola

Comience creando una aplicación de consola nueva. Esto aísla el ejemplo y facilita su ejecución.

```bash
dotnet new console -n WordSdtDemo
cd WordSdtDemo
dotnet add package Aspose.Words
```

El comando `dotnet add package` descarga el paquete NuGet más reciente de Aspose.Words, garantizando que tenga las API necesarias para **create word document** archivos.

---

## Paso 2: Escribir el programa C# completo

Cree un archivo llamado `Program.cs` (o reemplace el generado automáticamente) con el siguiente contenido. El código es autónomo, por lo que puede copiar‑pegarlo en su proyecto y ejecutarlo de inmediato.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Markup;

namespace WordSdtDemo
{
    class Program
    {
        static void Main()
        {
            // ---------------------------------------------------------
            // 1️⃣ Initialize a blank Document object.
            // ---------------------------------------------------------
            Document doc = new Document();

            // ---------------------------------------------------------
            // 2️⃣ Create a DocumentBuilder to simplify node insertion.
            // ---------------------------------------------------------
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // 3️⃣ Build a plain‑text Structured Document Tag (SDT).
            // ---------------------------------------------------------
            // The SDT type PlainText creates a content control that
            // accepts only plain text. MarkupLevel.Block places it at
            // the paragraph level, which is ideal for form fields.
            StructuredDocumentTag sdt = new StructuredDocumentTag(
                doc,
                SdtType.PlainText,      // ← plain‑text control
                MarkupLevel.Block);     // ← block‑level tag

            // Give the control a meaningful title – this is the name
            // you’ll see in Word’s Content Controls pane.
            sdt.Title = "CustomerName";

            // Insert the SDT at the current cursor position.
            builder.InsertNode(sdt);

            // ---------------------------------------------------------
            // 4️⃣ Add placeholder text inside the control.
            // ---------------------------------------------------------
            // The placeholder helps end users understand what to type.
            builder.Writeln("Enter name here");

            // ---------------------------------------------------------
            // 5️⃣ Save the document to disk.
            // ---------------------------------------------------------
            string outputPath = "SDT.docx";
            doc.Save(outputPath);

            Console.WriteLine($"Word document saved to: {outputPath}");
        }
    }
}
```

### Por qué cada parte es importante

| Línea | Razón |
|------|-------|
| `new Document()` | Comienza con un lienzo limpio de **create word document**. |
| `new DocumentBuilder(doc)` | Proporciona una API fluida para insertar nodos sin gestionar manualmente el DOM. |
| `new StructuredDocumentTag(..., SdtType.PlainText, ...)` | Esta es la operación principal que **insert plain text control** en el archivo. |
| `sdt.Title = "CustomerName"` | Los títulos son usados por Word para identificar el control programáticamente y para accesibilidad. |
| `builder.InsertNode(sdt)` | Coloca el control en la ubicación deseada dentro del flujo del documento. |
| `builder.Writeln("Enter name here")` | Proporciona un marcador de posición útil; puede reemplazarlo con cualquier valor predeterminado. |
| `doc.Save(outputPath)` | Persiste la operación **create word document** a un archivo `.docx` que puede abrirse en Microsoft Word o cualquier visor compatible. |

---

## Paso 3: Ejecutar el programa y verificar el resultado

Ejecute la aplicación:

```bash
dotnet run
```

Debería ver la salida en la consola:

```
Word document saved to: SDT.docx
```

Abra `SDT.docx` en Microsoft Word. Notará un control de contenido de texto sin formato titulado **CustomerName** que contiene el texto **Enter name here**. El control se comporta como un cuadro de texto normal pero es reconocido por Word como una Structured Document Tag, lo que permite una mayor automatización (p. ej., enlace de datos o envío de formularios).

---

## Paso 4: Personalizaciones opcionales

### 4.1 Cambiar el tipo de control

Si necesita una entrada más rica (texto con formato, lista desplegable, casilla de verificación), reemplace `SdtType.PlainText` con otro valor del enum:

```csharp
// For a rich‑text control:
StructuredDocumentTag sdt = new StructuredDocumentTag(doc, SdtType.RichText, MarkupLevel.Block);
```

### 4.2 Establecer un valor predeterminado en lugar de texto de marcador de posición

```csharp
sdt.PlaceholderText = "Full name";
```

### 4.3 Guardar en otros formatos

Aspose.Words puede exportar a PDF, HTML y más:

```csharp
doc.Save("SDT.pdf");   // PDF output
doc.Save("SDT.html");  // HTML output
```

### 4.4 Añadir el control dentro de un documento existente

Si ya dispone de una plantilla (`Template.docx`), cárguela en lugar de crear un nuevo `Document`:

```csharp
Document doc = new Document("Template.docx");
```

Todos los pasos posteriores permanecen idénticos, permitiéndole **insert plain text control** en cualquier archivo Word preexistente.

---

## Problemas comunes y consejos profesionales

- **Licensing** – Aspose.Words funciona en modo de prueba con una marca de agua. Aplique una licencia válida antes de distribuir código de producción para evitar la marca de agua y desbloquear el rendimiento completo.  
  ```csharp
  var license = new License();
  license.SetLicense("Aspose.Words.lic");
  ```
- **Version compatibility** – La API mostrada funciona con Aspose.Words 23.11+. Las versiones anteriores pueden usar constructores diferentes; consulte las notas de la versión si encuentra errores de compilación.  
- **Thread safety** – Los objetos `Document` no son seguros para subprocesos. Cree una instancia separada por subproceso cuando genere muchos documentos en paralelo.  
- **Naming conventions** – Utilice valores de `Title` significativos para los SDT; el panel de controles de contenido de Word muestra estos títulos, facilitando el procesamiento posterior (p. ej., combinación de correspondencia).

---

## Salida esperada

| Archivo | Descripción |
|---------|-------------|
| `SDT.docx` | Un archivo Word que contiene un único control de contenido de texto sin formato titulado **CustomerName** con el texto de marcador de posición **Enter name here**. |
| Consola | Muestra la ruta de guardado, confirmando que la operación **create word document** se completó con éxito. |

A continuación se muestra una captura de pantalla del documento resultante (la imagen es ilustrativa; el control real es interactivo).

![Crear documento Word con un control de texto sin formato](/images/sdt-screenshot.png "Un documento Word que muestra un control de contenido de texto sin formato titulado CustomerName")

*Texto alternativo de la imagen: “Crear documento Word con un control de texto sin formato mostrado en Microsoft Word”.*

---

## Conclusión

Ahora sabe cómo **create word document** programáticamente y **insert plain text control** usando Aspose.Words para .NET. El ejemplo completo demuestra la configuración del proyecto, las llamadas esenciales a la API y varias opciones de personalización que puede ampliar para la automatización de formularios en entornos reales.

---

## Próximos pasos

- Explore otros tipos de SDT como `DropdownList` o `DatePicker` para crear formularios más ricos.  
- Combine este enfoque con Aspose.Pdf para generar informes multiformato que compartan el mismo modelo de datos.  
- Investigue la estructura XML de Word (`doc.MainDocumentPart`) si necesita manipular controles más allá de la API de alto nivel.  

Siéntase libre de experimentar con el código, adaptar los títulos e integrar la solución en pipelines de generación de documentos más amplios. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarle a dominar características adicionales de la API y explorar enfoques de implementación alternativos en sus propios proyectos.

- [Crear un documento Word en blanco e insertar un control de contenido de texto sin formato con Aspose.Words para .NET (C#)](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-a-plain-text-content/)
- [Cómo insertar un control de contenido de texto sin formato en un documento Word usando la API Aspose.Words para .NET (C#)](/words/english/java/document-manipulation/how-to-insert-plain-text-content-control-in-a-word-document/)
- [Cómo añadir un control de contenido y crear un documento Word con Aspose – Completo](/words/english/net/programming-with-sdt/how-to-add-content-control-and-create-word-document-with-asp/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}