---
category: general
date: 2026-11-28
description: Aprende cómo insertar un botón de comando ActiveX en un documento de
  Word usando C#. Añade el botón de comando, establece el texto del botón y genera
  un botón interactivo con Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: es
lastmod: 2026-11-28
og_description: Cómo insertar un botón de comando ActiveX en un documento de Word
  usando C#. Sigue la guía paso a paso para agregar un botón, establecer su texto
  y generar un botón interactivo.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Cómo insertar un botón ActiveX en un documento Word (C#) – guía completa
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: Cómo insertar un botón ActiveX en un documento de Word (C#)
url: /es/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo insertar un botón ActiveX en un documento Word (C#)

Si necesitas saber **cómo insertar controles ActiveX** en un archivo Word, esta guía te muestra los pasos exactos con Aspose.Words para .NET. **Agregarás un botón de comando**, **establecerás el texto del botón** y **generarás un botón interactivo** que funciona cuando se abre el documento.

Crear un botón interactivo en un documento Word es útil para formularios, plantillas o cualquier escenario donde los usuarios finales deban activar una macro o una acción externa. Las siguientes secciones te guiarán paso a paso, desde la configuración del proyecto hasta la prueba del archivo *.docx* final.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

- SDK de .NET 6.0 o posterior instalado  
- Visual Studio 2022 (o cualquier IDE que soporte C#)  
- Una licencia activa de Aspose.Words para .NET (la prueba gratuita sirve para evaluación)  
- Familiaridad básica con C# y conceptos de documentos Word  

No se requieren paquetes NuGet adicionales más allá de **Aspose.Words**.

## Paso 1: Configurar Aspose.Words en tu proyecto

1. Crea un nuevo proyecto de consola:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Añade el paquete Aspose.Words:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Abre el archivo `Program.cs` generado; escribirás todo el código allí por simplicidad.

> **Consejo profesional:** Si tienes una licencia de pago, llama a `License license = new License(); license.SetLicense("Aspose.Words.lic");` al inicio de `Main` para evitar marcas de agua de evaluación.

## Paso 2: Crear un nuevo documento en blanco

La primera parte de **cómo insertar ActiveX** es disponer de un objeto `Document` con el que trabajar.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` posiciona el cursor, inserta texto, imágenes y, lo que es importante para nosotros, controles ActiveX.

## Paso 3: Añadir botón de comando (paso “añadir botón de comando”)

Los controles ActiveX se insertan mediante el método `InsertForms2OleControl`. Aquí colocamos un **botón de comando** en una ubicación específica de la página.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

El valor del enumerado `OleControlType.CommandButton` indica a Aspose.Words que cree un botón que pueda generar eventos de clic cuando el documento se abra en Word.

## Paso 4: Establecer el texto del botón (paso “establecer texto del botón”)

Un botón sin etiqueta resulta confuso. Usa la propiedad `Caption` para definir el texto que verán los usuarios.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

También puedes ajustar otras propiedades visuales como `ForeColor`, `BackColor` o `Font`. Estas propiedades forman parte de la clase `Forms2OleControl` y se comportan como los controles estándar de WinForms.

## Paso 5: Guardar el documento que contiene el botón

Ahora que el botón está configurado, persiste el documento en disco.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

Al abrir `CommandButton.docx` en Microsoft Word, verás un botón clicable con la etiqueta **Click Me!**. Si la seguridad de macros lo permite, al hacer clic se activará la Acción predeterminada (que podrás enlazar más tarde a una macro VBA).

## Paso 6: Generar botón interactivo – probar el resultado

Para confirmar que el botón es realmente interactivo:

1. Abre el archivo guardado en Microsoft Word.  
2. Si el **Modo de diseño** está desactivado, verás un botón normal que puede pulsarse.  
3. Cambia al **Modo de diseño** (Desarrollador → Modo de diseño) para editar sus propiedades o asignar una macro.

> **Por qué funciona:** El control ActiveX se almacena como un objeto OLE dentro del paquete *.docx*. Word interpreta los datos OLE y renderiza el control en tiempo de ejecución, proporcionando un elemento UI vivo e interactivo.

## Problemas comunes al aprender cómo insertar ActiveX

| Síntoma | Causa | Solución |
|---------|-------|----------|
| El botón no aparece en Word | Las coordenadas del rectángulo están fuera de los márgenes de la página | Usa `builder.PageSetup` para obtener las dimensiones de la página y mantén el rectángulo dentro de ellas |
| La etiqueta está vacía | La propiedad `Caption` se establece después de guardar el documento | Siempre establece `Caption` **antes** de llamar a `doc.Save` |
| Advertencia de seguridad al abrir | Configuraciones de seguridad de macros/ActiveX de Word | Indica a los usuarios que habiliten los controles ActiveX para la ubicación del documento, o firma digitalmente el documento |
| El control se ve distorsionado | Relación de ancho/alto incorrecta | Ajusta los valores de `RectangleF` para mantener una proporción adecuada (p. ej., 120 × 30 puntos) |

## Código fuente completo – crear botón en documento Word en un solo archivo

A continuación tienes el programa completo y ejecutable que demuestra **cómo insertar ActiveX**, **añadir botón de comando**, **establecer el texto del botón** y **generar un botón interactivo**. Guárdalo como `Program.cs` y ejecuta `dotnet run`.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**Salida esperada:** Después de ejecutar el programa, la consola muestra la ruta del archivo, y al abrir el `CommandButton.docx` generado verás un botón con la etiqueta **Click Me!** posicionado a 100 pt del borde izquierdo y superior de la página.

## Amplía la solución – próximos pasos

Ahora que sabes **cómo insertar ActiveX** y tienes un ejemplo funcional de **crear botón en documento Word**, puedes explorar:

- **Asignar una macro VBA** al botón (`commandButton.OnClick = "MyMacro"` mediante el editor de macros de Word)  
- **Agregar otros controles ActiveX** como `CheckBox`, `ComboBox` o `TextBox` (cambiando el enumerado `OleControlType`)  
- **Estilizar el botón**

## ¿Qué deberías aprender a continuación?


Los tutoriales siguientes cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [How to add ActiveX button in a Word document with Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Create Word Document with ActiveX Button – C# Guide](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}