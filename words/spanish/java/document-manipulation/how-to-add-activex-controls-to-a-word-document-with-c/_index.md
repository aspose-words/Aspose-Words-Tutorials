---
category: general
date: 2026-11-28
description: Aprende cómo agregar controles ActiveX en C# — insertar un control ActiveX,
  añadir un botón de comando y guardar el documento como DOCX. Guía paso a paso para
  archivos Word interactivos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: es
lastmod: 2026-11-28
og_description: Cómo agregar controles ActiveX en C# — insertar un control ActiveX,
  añadir un botón de comando y guardar el documento como DOCX. Sigue esta guía completa
  para archivos Word interactivos.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Cómo agregar controles ActiveX a un documento de Word con C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: Cómo agregar controles ActiveX a un documento de Word con C#
url: /es/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo agregar controles ActiveX a un documento Word con C#

Si necesitas **cómo agregar activex** a un archivo Microsoft Word, esta guía te muestra los pasos exactos. Verás cómo insertar un control ActiveX, agregar un botón de comando y, finalmente, **guardar el documento como docx** sin salir del IDE.

Agregar un botón interactivo a un documento Word es un requisito común cuando deseas que los usuarios activen macros o procesos externos directamente desde el archivo. En las secciones siguientes cubrimos todo lo que necesitas, incluidos los requisitos previos, un listado completo de código y consejos para manejar casos límite.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

* .NET 6.0 o posterior (el ejemplo funciona con .NET Core y .NET Framework)
* Una licencia para **Aspose.Words for .NET** (la prueba gratuita sirve para evaluación)
* Visual Studio 2022 o cualquier editor compatible con C#
* Familiaridad básica con C# y el modelo de objetos de Word

> **Consejo profesional:** Instala el paquete NuGet Aspose.Words con `dotnet add package Aspose.Words` para evitar la manipulación manual de DLL.

## Paso 1: Configurar el proyecto e importar espacios de nombres

Crea una nueva aplicación de consola y agrega las directivas `using` requeridas. Este paso prepara el entorno para trabajar con documentos Word.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

El espacio de nombres `Aspose.Words` proporciona las clases `Document`, `DocumentBuilder` y `Forms2OleControl` que usaremos para **insertar control activex**.

## Paso 2: Crear un documento Word vacío

La primera línea ejecutable del tutorial crea un nuevo objeto de documento vacío. Este objeto representa todo el archivo `.docx` en memoria.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Crear un `Document` nuevo garantiza que no haya formato oculto que interfiera con el control ActiveX que añadiremos más adelante.

## Paso 3: Inicializar un DocumentBuilder

`DocumentBuilder` es la API fluida de Aspose.Words para insertar contenido. Inicializarlo vincula el builder al documento que acabamos de crear.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Tener un builder nos permite posicionar el cursor, agregar párrafos y, lo más importante, **agregar elementos de botón interactivo**.

## Paso 4: Insertar un botón de comando ActiveX

Ahora realmente **agregamos el botón de comando**—el control ActiveX que aparece como un botón clicable dentro de Word. El método `InsertForms2OleControl` devuelve un objeto `Forms2OleControl` que podemos configurar.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

El valor de enumeración `Forms2OleControlType.CommandButton` indica a Aspose.Words que cree un botón de comando estándar de Windows. Si necesitas otro control (p. ej., una casilla de verificación), reemplaza la enumeración según corresponda.

### ¿Por qué usar Forms2OleControl?

* **Compatibilidad** – Los controles ActiveX son totalmente compatibles con Microsoft Word en Windows.
* **Interactividad** – Los usuarios pueden hacer clic en el botón para ejecutar una macro, lanzar una URL o ejecutar un objeto COM.
* **Portabilidad** – El control se almacena dentro del paquete `.docx`, por lo que el archivo sigue siendo un documento único y autocontenido.

## Paso 5: Configurar el texto del botón

Un botón sin texto resulta confuso. El método `SetCaption` define la etiqueta que verá el usuario final.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

También puedes ajustar otras propiedades como tamaño, fuente o nombre de macro. Para una demostración rápida, la leyenda “Click Me” es suficiente.

## Paso 6: Guardar el documento como archivo DOCX

Finalmente, **guardamos el documento como docx**. El método `Save` escribe la representación en memoria en disco, incrustando el control ActiveX dentro del archivo.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

El archivo `ActiveXExample.docx` ahora contiene un botón interactivo que funciona en Microsoft Word (solo Windows). Al abrir el archivo en Word se mostrará un **agregar botón interactivo** clicable.

> **Nota:** Si abres el archivo generado en macOS o en Office Online, el control ActiveX aparecerá deshabilitado porque esas plataformas no admiten ActiveX.

## Ejemplo completo y ejecutable

Reuniendo todas las piezas, aquí tienes un programa completo que puedes copiar, pegar y ejecutar:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### Salida esperada

Al ejecutar el programa se imprime:

```
Document created successfully: ActiveXExample.docx
```

Cuando abras `ActiveXExample.docx` en Microsoft Word (Windows), verás un botón con la etiqueta **Click Me**. Hacer clic no hace nada por defecto porque no hay macro asociada, pero el control está totalmente funcional y puede enlazarse a una macro VBA más adelante.

## Variaciones comunes y casos límite

| Escenario | Cómo manejarlo |
|----------|----------------|
| **Agregar una macro al botón** | Después de insertar el control, usa el modelo de objetos de Word (`Microsoft.Office.Interop.Word`) para asignar un nombre de macro mediante `commandButton.MacroName = "MyMacro"` (requiere interop COM). |
| **Cambiar el tamaño del botón** | Llama a `commandButton.SetSize(width, height)` donde width y height se miden en puntos. |
| **Insertar otros tipos de ActiveX** | Reemplaza `Forms2OleControlType.CommandButton` por `Forms2OleControlType.CheckBox`, `ComboBox`, etc. |
| **Objetivo plataformas no Windows** | ActiveX es solo para Windows; considera usar controles de contenido (`InsertContentControl`) para interactividad multiplataforma. |
| **Múltiples botones en un documento** | Repite los pasos 3‑5 para cada botón, moviendo el cursor del builder según sea necesario (`builder.Writeln();`). |

## Consejos profesionales para una implementación robusta

* **Liberar objetos** – Envuelve `Document` y `DocumentBuilder` en sentencias `using` si trabajas dentro de una aplicación más grande para liberar recursos no administrados rápidamente.
* **Compatibilidad de versiones** – Aspose.Words 24.10+ soporta completamente la inserción de ActiveX. Versiones anteriores pueden requerir una llamada API diferente.
* **Pruebas** – Siempre prueba el DOCX generado en la versión de Word objetivo porque la configuración de seguridad puede bloquear controles ActiveX por defecto.
* **Seguridad** – Si distribuyes el documento externamente, firma la macro (si la hay) e informa a los usuarios que el archivo contiene componentes ActiveX.

## Conclusión

Ahora sabes **cómo agregar activex** controles a un documento Word usando C#. El tutorial cubrió la creación de un documento, **insertar control activex**, **agregar botón de comando**, personalizar la leyenda del botón y **guardar el documento como docx**. Con el código completo y ejecutable puedes comenzar a crear archivos Word interactivos para herramientas internas, informes o formularios de entrada de datos.

### Próximos pasos

* Explora eventos de **agregar botón interactivo** vinculando una macro VBA.
* Reemplaza el botón de comando por otros tipos de ActiveX como **insertar control activex** → `Forms2OleControlType.CheckBox`.
* Combina controles ActiveX con controles de contenido de **Aspose.Words** para experiencias de usuario más ricas.
* Revisa la documentación de Aspose.Words sobre [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) para una personalización más profunda.

¡Siéntete libre de experimentar con el código, adaptarlo a tu flujo de trabajo y compartir tus resultados en los comentarios!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [How to add an ActiveX control word in Word with C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [How to add a command button programmatically in a Word document](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Create word document programmatically and add ActiveX button](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}