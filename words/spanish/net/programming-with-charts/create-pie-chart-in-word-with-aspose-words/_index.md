---
category: general
date: 2026-11-28
description: Aprende a crear un gráfico circular en Word usando Aspose.Words, agrega
  líneas guía al gráfico y personaliza completamente un gráfico en un documento de
  Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: es
lastmod: 2026-11-28
og_description: Crea un gráfico circular en Word rápidamente con Aspose.Words. Esta
  guía te muestra cómo agregar líneas guía al gráfico y personalizar el resultado
  en un documento de Word.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Crear gráfico circular en Word con Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  headline: Create pie chart in Word with Aspose.Words
  type: TechArticle
- description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  name: Create pie chart in Word with Aspose.Words
  steps:
  - name: – Create a new blank document
    text: First, instantiate a `Document` object and a `DocumentBuilder`. The builder
      gives you a fluent API for inserting content.
  - name: – Insert the pie chart into the Word document
    text: Aspose.Words provides `InsertChart` which creates a chart of the requested
      type and size. Here we ask for a **Pie** chart that is 400 × 300 points.
  - name: – Access the chart’s data series
    text: A pie chart contains a single data series by default. You retrieve it through
      the `Series` collection, which allows you to modify slice behavior and label
      options.
  - name: – Customize the series – explode slices and add leader lines
    text: 'Now we apply three common customizations:'
  - name: – Save the document containing the chart
    text: Finally, write the document to disk. The file can be opened in Microsoft
      Word, Google Docs, or any compatible viewer.
  - name: Add data to the pie series
    text: 'By default the chart contains placeholder data. Replace it with real values:'
  - name: Change chart size dynamically
    text: 'If the document layout requires a different size, adjust the dimensions
      when you call `InsertChart`:'
  - name: Use a doughnut chart instead of a pie
    text: 'Switch the chart type and keep the same series customizations:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Chart
- Word automation
title: Crear gráfico circular en Word con Aspose.Words
url: /es/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crear gráfico circular en Word con Aspose.Words

Si necesitas **crear un gráfico circular en Word**, esta guía te muestra los pasos exactos para generar un gráfico de aspecto profesional directamente desde C#. También aprenderás cómo **agregar líneas guía al gráfico**, lo que mejora la legibilidad de las etiquetas, y verás cómo incrustar el gráfico dentro de un documento Word.

Generar un gráfico en un archivo Word a menudo parece un proceso de varios pasos, pero Aspose.Words abstrae la complejidad. Al final de este tutorial podrás **crear un gráfico en un documento Word** de forma programática, personalizar su apariencia y guardar el resultado como un archivo .docx listo para distribuir.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

* .NET 6.0 (o posterior) instalado – Aspose.Words es compatible con .NET Standard 2.0 y versiones superiores.
* Una copia con licencia de **Aspose.Words for .NET** (la versión de prueba gratuita sirve para experimentar).
* Un IDE como Visual Studio 2022 o Visual Studio Code.

No se requieren paquetes NuGet adicionales más allá de `Aspose.Words`.

## Cómo crear un gráfico circular en Word

El flujo de trabajo central consta de cuatro pasos lógicos: crear un documento, insertar un gráfico circular, formatear la serie y guardar el archivo. Cada paso se explica a continuación.

### Paso 1 – Crear un documento nuevo en blanco

Primero, instancia un objeto `Document` y un `DocumentBuilder`. El builder te brinda una API fluida para insertar contenido.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Por qué es importante*: El `Document` representa el contenedor que alojará el gráfico, mientras que el `DocumentBuilder` rastrea el punto de inserción. Comenzar con un documento limpio garantiza que el gráfico aparezca en la primera página.

### Paso 2 – Insertar el gráfico circular en el documento Word

Aspose.Words proporciona `InsertChart`, que crea un gráfico del tipo y tamaño solicitados. Aquí pedimos un gráfico **Pie** de 400 × 300 puntos.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Por qué es importante*: `InsertChart` agrega automáticamente un nuevo párrafo, coloca el gráfico dentro de él y devuelve un objeto `Chart` que puedes personalizar más adelante. El gráfico ahora forma parte de la capa de dibujo del documento Word.

### Paso 3 – Acceder a la serie de datos del gráfico

Un gráfico circular contiene una única serie de datos por defecto. La recuperas a través de la colección `Series`, lo que te permite modificar el comportamiento de las porciones y las opciones de etiquetas.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Por qué es importante*: El objeto `ChartSeries` expone propiedades que controlan aspectos visuales como la explosión de porciones, el tamaño del agujero del donut y las líneas guía. Ajustar estas propiedades adapta el gráfico a tu estilo de informe.

### Paso 4 – Personalizar la serie – explotar porciones y agregar líneas guía

Ahora aplicamos tres personalizaciones comunes:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Por qué es importante*:  

* **Explotar porciones** llama la atención sobre cada segmento, lo cual es útil en presentaciones.  
* **DoughnutHoleSize** solo afecta a los gráficos de donut, pero la propiedad se mantiene por completitud.  
* **ShowLeaderLines** (el paso **agregar líneas guía al gráfico**) hace visibles las líneas de etiqueta, evitando superposiciones cuando las etiquetas son largas.

### Paso 5 – Guardar el documento que contiene el gráfico

Finalmente, escribe el documento en disco. El archivo puede abrirse en Microsoft Word, Google Docs o cualquier visor compatible.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

Al abrir `PieChart.docx`, verás un gráfico circular con porciones explotadas y líneas guía claras que conectan cada etiqueta con su porción.

## Crear gráfico en documento Word – escenarios alternativos

A continuación se presentan algunas variantes que podrías encontrar al **crear un gráfico en un documento Word** para diferentes necesidades empresariales.

### Agregar datos a la serie circular

Por defecto el gráfico contiene datos de marcador de posición. Reemplázalos con valores reales:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Cambiar el tamaño del gráfico dinámicamente

Si el diseño del documento requiere un tamaño diferente, ajusta las dimensiones al llamar a `InsertChart`:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Usar un gráfico de donut en lugar de un gráfico circular

Cambia el tipo de gráfico y conserva las mismas personalizaciones de serie:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Aunque el enfoque principal de este tutorial es **crear un gráfico circular en Word**, el mismo patrón funciona para otros tipos de gráficos compatibles con Aspose.Words.

## Resultado esperado

Ejecutar el programa completo produce un archivo `PieChart.docx`. Al abrir el archivo se muestra:

* Una sola página que contiene un gráfico circular centrado.
* Cada porción explotada outward en un 15 %.
* Líneas guía dibujadas desde cada etiqueta de datos hasta su porción.
* Sin agujero de donut (porque el tipo de gráfico es Pie).

El resultado visual coincide con los estándares típicos de informes empresariales y puede copiarse, redimensionarse o estilizarse más dentro de Word.

## Código fuente completo

A continuación se muestra el ejemplo completo, listo para ejecutar, que incorpora cada paso descrito anteriormente.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

class Program
{
    static void Main()
    {
        // 1️⃣ Create a new blank document and a DocumentBuilder
        Document document = new Document();
        DocumentBuilder builder = new DocumentBuilder(document);

        // 2️⃣ Insert a Pie chart with the desired size
        Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);

        // 3️⃣ Access the first series of the chart (the data series)
        ChartSeries pieSeries = pieChart.Series[0];

        // 4️⃣ Apply formatting to the series
        pieSeries.PieSliceExplosion = 15;   // explode each slice by 15 %
        pieSeries.DoughnutHoleSize = 30;    // ignored for Pie, kept for completeness
        pieSeries.ShowLeaderLines = true;   // **add leader lines to chart**

        // Optional: replace placeholder data with real values
        pieSeries.DataLabelCollection.ShowCategoryName = true;
        pieSeries.DataLabelCollection.ShowValue = true;
        pieSeries.Clear();
        pieSeries.Add(40, "Apples");
        pieSeries.Add(30, "Bananas");
        pieSeries.Add(30, "Cherries");

        // 5️⃣ Save the document containing the chart
        document.Save("PieChart.docx");
    }
}
```

> **Consejo:** Si encuentras una excepción de licencia, asegúrate de aplicar tu licencia de Aspose.Words antes de crear el objeto `Document`:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Conclusión

Ahora sabes cómo **crear un gráfico circular en Word** de forma programática con Aspose.Words, cómo **agregar líneas guía al gráfico** y cómo incrustar el resultado en un documento Word. El mismo enfoque te permite **crear un gráfico en un documento Word** para otros tipos de gráficos, ajustar datos y afinar propiedades visuales.

Desde aquí podrías explorar:

* Agregar títulos y


## ¿Qué deberías aprender a continuación?


Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [How to create pie chart in a Word document with Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Create pie chart Word document with Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [How to add a pie chart to a Word document using Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}