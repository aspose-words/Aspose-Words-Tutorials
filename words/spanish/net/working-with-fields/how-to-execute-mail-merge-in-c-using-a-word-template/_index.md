---
category: general
date: 2026-12-20
description: 'Ejecuta la combinación de correspondencia en C# rápidamente: aprende
  a cargar una plantilla de Word, completarla con datos y automatizar la combinación
  en minutos.'
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: es
lastmod: 2026-12-20
og_description: Ejecute la combinación de correspondencia en C# para cargar una plantilla
  de Word, completarla con datos y automatizar la fusión. Siga la guía paso a paso
  para obtener una solución completa y ejecutable.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Execute mail merge in C# – load, fill, and automate a Word template
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  headline: How to execute mail merge in C# using a Word template
  type: TechArticle
- description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  name: How to execute mail merge in C# using a Word template
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 or later |
      Provides modern language features and long‑term support. | | Aspose.Words for
      .NET (NuGet `Aspose.Words`) | Supplies the `Document` class and mail‑merge functionality.
      | | A Word template (`template.docx`) containing merge field'
  - name: – Load the Word template
    text: '```csharp using Aspose.Words; using System.IO;'
  - name: – Create and populate a `DataTable`
    text: '```csharp using System.Data;'
  - name: – Execute the mail‑merge
    text: '```csharp // Step 3: Perform the mail merge using the prepared DataTable
      doc.MailMerge.Execute(dataTable); ```'
  - name: – Save the merged result
    text: '```csharp // Step 4: Save the merged document to a new file string outputPath
      = Path.Combine(AppContext.BaseDirectory, "merged.docx"); doc.Save(outputPath);
      ```'
  - name: – Verify the operation
    text: '```csharp Console.WriteLine($"Merged document saved to: {outputPath}");
      ```'
  type: HowTo
tags:
- C#
- Aspose.Words
- Document Automation
title: Cómo ejecutar combinación de correspondencia en C# usando una plantilla de
  Word
url: /es/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo ejecutar combinación de correspondencia en C# usando una plantilla de Word

Si necesitas **ejecutar combinación de correspondencia** en una aplicación .NET, esta guía te muestra cómo **cargar una plantilla de Word**, completarla con un `DataTable` y **automatizar la combinación de Word** con solo unas pocas líneas de código. Ya sea que estés generando cartas personalizadas, facturas o certificados, el patrón demostrado aquí funciona para cualquier **documento de combinación de correspondencia de Word**.

Terminarás el tutorial con un programa completo, listo‑para‑ejecutar, que crea un archivo `.docx` combinado a partir de una plantilla. Los únicos requisitos previos son un SDK .NET reciente y la biblioteca Aspose.Words para .NET.

## Lo que aprenderás

* Cómo **cargar archivos de plantilla de Word** de forma segura.  
* Cómo **rellenar los campos de la plantilla de Word** usando un `DataTable`.  
* Cómo **ejecutar combinación de correspondencia** con la API incorporada `Document.MailMerge`.  
* Cómo **automatizar la combinación de Word** para procesamiento por lotes o trabajos programados.  
* Consejos para manejar casos límite como campos faltantes o conjuntos de datos grandes.

### Requisitos previos

| Requisito | Motivo |
|-------------|--------|
| .NET 6.0 o posterior | Proporciona características modernas del lenguaje y soporte a largo plazo. |
| Aspose.Words for .NET (NuGet `Aspose.Words`) | Suministra la clase `Document` y la funcionalidad de combinación de correspondencia. |
| Una plantilla de Word (`template.docx`) que contenga campos de combinación como `«FirstName»` y `«LastName»` | La fuente del **documento de combinación de correspondencia de Word**. |
| Conocimientos básicos de C# | Necesarios para comprender el flujo del código. |

> **Consejo profesional:** Mantén tu plantilla en una carpeta que forme parte del proyecto y establece su propiedad *Copy to Output Directory* en *Copy always*; esto garantiza que la ruta funcione tanto en Visual Studio como después de publicar.

## Ejecutar combinación de correspondencia con Aspose.Words

El núcleo de la solución es un flujo de cinco pasos que refleja el fragmento de código a continuación. Cada paso se explica, seguido de un programa completo y ejecutable.

### Paso 1 – Cargar la plantilla de Word

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Por qué es importante*: Cargar la plantilla crea un objeto `Document` en memoria que representa el **documento de combinación de correspondencia de Word**. Si el archivo no se encuentra, Aspose.Words lanza una `FileNotFoundException`, por lo que usar `Path.Combine` con `AppContext.BaseDirectory` asegura una ruta fiable.

### Paso 2 – Crear y poblar un `DataTable`

```csharp
using System.Data;

// Step 2: Build a DataTable that matches the merge fields
DataTable dataTable = new DataTable();
dataTable.Columns.Add("FirstName");
dataTable.Columns.Add("LastName");

// Add rows – each row becomes one merged document instance
dataTable.Rows.Add("John", "Doe");
dataTable.Rows.Add("Jane", "Smith");
```

*Por qué es importante*: El `DataTable` actúa como fuente de datos para la operación de **rellenar la plantilla de Word**. Los nombres de columna deben coincidir exactamente con los nombres de los campos de combinación en la plantilla; de lo contrario, el campo permanecerá sin cambios en la salida.

### Paso 3 – Ejecutar la combinación de correspondencia

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

Cuando **ejecutas la combinación de correspondencia**, Aspose.Words recorre cada `DataRow`, reemplaza los campos de combinación correspondientes y escribe el resultado de nuevo en `doc`. El método lanza una `ArgumentException` si algún nombre de columna no existe en la plantilla, ayudándote a detectar desajustes temprano.

### Paso 4 – Guardar el resultado combinado

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

Guardar el documento escribe la salida de **automatizar la combinación de Word** en disco. El archivo resultante contiene un documento continuo con todas las filas combinadas secuencialmente. Si necesitas archivos separados por fila, puedes iterar sobre las filas y clonar la plantilla para cada iteración (ver la sección “Escenario avanzado” más abajo).

### Paso 5 – Verificar la operación

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

El mensaje en la consola confirma que la combinación se realizó con éxito y te indica dónde encontrar el archivo.

## Cargar una plantilla de Word – mejores prácticas

* **Rutas absolutas vs. relativas** – Usa `Path.Combine(AppContext.BaseDirectory, "template.docx")` para un despliegue fiable.  
* **Codificación** – La plantilla debe ser un `.docx` Open XML válido. Los archivos binarios `.doc` también son compatibles pero pueden requerir conversión.  
* **Protección de solo lectura** – Si la plantilla es de solo lectura, Aspose.Words aún la carga, pero asegúrate de que la ruta de salida apunte a una ubicación con permisos de escritura.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## Rellenar la plantilla de Word con datos dinámicos

Más allá de un simple `DataTable`, puedes proporcionar una colección de objetos CLR simples. Aspose.Words asigna automáticamente los nombres de propiedad a los campos de combinación.

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }
}

// Example usage
var people = new List<Person>
{
    new Person { FirstName = "Alice", LastName = "Brown" },
    new Person { FirstName = "Bob",   LastName = "White" }
};

Document doc = new Document(templatePath);
doc.MailMerge.Execute(people);
doc.Save(Path.Combine(AppContext.BaseDirectory, "merged_people.docx"));
```

Este enfoque resulta más natural cuando tus datos provienen de un ORM como Entity Framework.

## Automatizar la combinación de Word para trabajos por lotes

Cuando necesitas generar miles de cartas personalizadas cada noche, envuelve la lógica de combinación en un servicio en segundo plano o una Azure Function programada. Puntos clave:

* **Reutilizar la plantilla** – Cárgala una sola vez y luego clónala para cada iteración para evitar I/O repetido.  
* **Transmitir la salida** – Usa `MemoryStream` para evitar I/O de disco cuando el resultado se envía directamente por correo electrónico o a un almacenamiento en la nube.  
* **Manejar campos faltantes** – Configura `doc.MailMerge.UseNonMergeFields = true` para mantener los campos desconocidos sin tocar, o regístralos para corregirlos después.

```csharp
foreach (var person in people)
{
    // Clone the original template to keep it pristine
    Document clone = (Document)doc.Clone();

    // Execute the merge for a single record
    clone.MailMerge.Execute(new[] { person });

    // Write to a memory stream instead of a file
    using var stream = new MemoryStream();
    clone.Save(stream, SaveFormat.Docx);
    // Send `stream` to an email service or upload to Azure Blob Storage
}
```

## Ejemplo completo y ejecutable

Copia el código a continuación en un nuevo proyecto de consola `.NET 6`, agrega el paquete NuGet `Aspose.Words` y coloca un archivo `template.docx` en la raíz del proyecto.

```csharp
using System;
using System.Data;
using System.IO;
using Aspose.Words;

namespace MailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // Step 1: Load the Word template that contains merge fields
            // -----------------------------------------------------------------
            string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
            Document doc = new Document(templatePath);

            // -----------------------------------------------------------------
            // Step 2: Build the data source (DataTable) for the merge fields
            // -----------------------------------------------------------------
            DataTable dataTable = new DataTable();
            dataTable.Columns.Add("FirstName");
            dataTable.Columns.Add("LastName");
            dataTable.Rows.Add("John", "Doe");
            dataTable.Rows.Add("Jane", "Smith");

            // -----------------------------------------------------------------
            // Step 3: Execute the mail‑merge – this is where we *execute mail merge*
            // -----------------------------------------------------------------
            doc.MailMerge.Execute(dataTable);

            // -----------------------------------------------------------------
            // Step 4: Save the merged document – the result of the *automate word merge* step
            // -----------------------------------------------------------------
            string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
            doc.Save(outputPath);

            // -----------------------------------------------------------------
            // Step 5: Verify the operation
            // -----------------------------------------------------------------
            Console.WriteLine($"Merged document saved to: {outputPath}");
        }
    }
}
```

**Salida esperada**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

Abre `merged.docx` – verás dos cartas, una para **John Doe** y otra para **Jane Smith**, cada una con los campos de combinación reemplazados según corresponda.

## Preguntas frecuentes y manejo de casos límite

| Pregunta | Respuesta |
|----------|-----------|
| *¿Qué ocurre si falta un campo de combinación en la plantilla?* | `doc.MailMerge.Execute` lanza una `ArgumentException`. Valida primero los nombres de columna, o establece `doc.MailMerge.UseNonMergeFields = true` para ignorar los campos faltantes. |
| *¿Puedo combinar imágenes o contenido enriquecido?* | Sí. Implementa `doc.MailMerge.FieldMergingCallback` y llama a `DocumentBuilder.InsertImage` dentro del callback. |
| *¿Cómo genero archivos separados por fila?* | Itera sobre `DataTable.Rows`, clona el `Document` original para cada fila, ejecuta la combinación para esa única fila y llama a `Save` con un nombre de archivo único. |
| *¿La combinación es segura para hilos?* | La clase `Document` **no** es segura para hilos. Crea una instancia de `Document` separada por hilo o protege la combinación con un bloqueo (`lock`). |

## Conclusión

Ahora sabes cómo **ejecutar combinación de correspondencia** en C# cargando una plantilla de Word, rellenándola con datos y **automatizando la combinación de Word** tanto para escenarios de documento único como por lotes. A partir de aquí puedes experimentar con callbacks personalizados para imágenes, transmitir la salida a servicios en la nube o integrar la lógica en workers en segundo plano para generación de documentos a gran escala. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [How to Mail Merge and Convert DOCX to PDF in C# – Complete Aspose Guide](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Move To Merge Field In Word Document](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [Insert Document At Mail Merge](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}