---
category: general
date: 2026-12-20
description: How to create pie chart in Word using Java. Follow this step‑by‑step
  guide to insert and format a pie chart with Aspose.Words, including slice explosion.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: es
lastmod: 2026-12-20
og_description: How to create pie chart in Word using Java. This tutorial walks you
  through inserting and formatting a pie chart with Aspose.Words, including exploding
  a slice.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Crear un gráfico circular en Word con Java – guía paso a paso
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: Cómo crear un gráfico de pastel en Word usando Java
url: /es/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo crear un gráfico circular en Word usando Java

Crear un gráfico circular en Word usando Java es un requisito frecuente cuando generas informes o paneles de forma programática. En este tutorial aprenderás a insertar un gráfico circular en un documento Word con **Aspose.Words for Java**, formatearlo y enfatizar una porción estableciendo su distancia de explosión.

Al final tendrás un archivo `.docx` que contiene un gráfico circular completamente estilizado, listo para abrirse en Microsoft Word o cualquier visor compatible. No se necesita edición manual después de ejecutar el código. La guía asume que tienes conocimientos básicos de Java y una versión reciente de Aspose.Words (24.10 o posterior) instalada.

## Lo que necesitarás

* Java 17 (o cualquier JDK compatible)
* Aspose.Words for Java 24.10+ – el método `setExplosion` se añadió en esta versión
* Un IDE o herramienta de compilación (Maven/Gradle) para gestionar el JAR de Aspose.Words
* Permiso de escritura en el directorio de salida donde se guardará el archivo Word

## Paso 1: Configurar Aspose.Words para Java

Agrega la dependencia de Aspose.Words a tu proyecto. Si usas Maven, incluye el siguiente fragmento en `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Para Gradle, agrega:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

Una vez que la biblioteca esté en el classpath, puedes importar las clases requeridas:

```java
import com.aspose.words.*;
```

> **Consejo profesional:** Mantén el JAR de Aspose.Words en tu classpath en tiempo de ejecución; de lo contrario las clases `DocumentBuilder` y `Chart` no se encontrarán.

## Paso 2: Crear un documento Word en blanco

Un objeto `Document` representa todo el paquete `.docx`. Comenzar con un documento vacío te brinda control total sobre el contenido que añadas.

```java
// Create a new blank document
Document document = new Document();
```

El constructor de `Document` crea una representación en memoria de un archivo Word. No se realiza I/O de archivo en este punto, por lo que la operación es rápida y segura.

## Paso 3: Obtener un DocumentBuilder para añadir contenido

`DocumentBuilder` es la API principal para insertar texto, tablas y gráficos. Funciona como un cursor que recorre el documento.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

El builder se posiciona automáticamente al inicio de la primera sección, listo para el siguiente comando de inserción.

## Paso 4: Insertar un gráfico circular con un tamaño específico

Aspose.Words proporciona el método `insertChart`, que crea un gráfico del `ChartType` solicitado. El método devuelve un objeto `Chart` que puedes personalizar más adelante.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*¿Por qué este tamaño?* Un ancho de 400 pt (~5.5 in) y una altura de 300 pt (~4.2 in) producen un gráfico que cabe cómodamente en una página estándar A4 o Letter sin necesidad de escalar adicionalmente.

## Paso 5: Enfatizar una porción estableciendo su distancia de explosión

La propiedad `Explosion` aleja una porción del centro del círculo, atrayendo la atención del lector a ese segmento. Esta característica se introdujo en Aspose.Words 24.10, así que asegúrate de estar usando esa versión o una posterior.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Cómo funciona:* `getSeries()` devuelve una colección de series de datos; un gráfico circular suele tener una sola serie. `setExplosion(15)` desplaza la porción 15 pt hacia afuera, creando un resaltado visual.

### Opciones de formato adicionales (opcional)

Puedes personalizar aún más el gráfico accediendo a sus objetos `ChartData` y `ChartTitle`:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

Estas llamadas no son obligatorias para el escenario básico de "cómo crear un gráfico circular en Word", pero demuestran la flexibilidad de la **API de gráficos de documentos Word**.

## Paso 6: Guardar el documento que contiene el gráfico circular formateado

Finalmente, escribe el documento en disco. Elige una ubicación a la que tu proceso Java pueda escribir.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

Al abrir `PieChart.docx` en Microsoft Word, verás un gráfico circular con la primera porción explotada 15 pts, un título y etiquetas de datos si las añadiste.

## Verificar el resultado

1. Abre el archivo generado en Word.  
2. Confirma que el gráfico aparece con el tamaño esperado (≈5.5 × 4.2 pulgadas).  
3. Verifica que la primera porción esté visiblemente separada del resto (efecto de explosión).  
4. Si añadiste un título o etiquetas de datos, comprueba que se muestren correctamente.

Si el gráfico falta o la porción no está explotada, revisa que estés usando Aspose.Words 24.10+ y que la llamada a `setExplosion` se ejecute después de crear el gráfico.

## Problemas comunes y cómo evitarlos

| Problema | Por qué ocurre | Solución |
|----------|----------------|----------|
| `NoSuchMethodError` para `setExplosion` | Uso de una versión anterior de Aspose.Words | Actualiza a 24.10 o posterior |
| El gráfico aparece vacío | No se añadió una serie de datos o la serie está vacía | Pobla la serie con al menos un punto de datos antes de llamar a `setExplosion` |
| Archivo no encontrado al guardar | El directorio de salida no existe o carece de permiso de escritura | Crea el directorio (`new File("output").mkdirs()`) o elige una ruta escribible |
| El tamaño del gráfico es demasiado grande para la página | Ancho/alto exceden los márgenes de la página | Reduce las dimensiones (p. ej., 350 × 250 pt) o ajusta los márgenes de la página |

## Ejemplo completo y ejecutable



## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [How to explode pie slice in Java – Aspose.Words chart tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [How to create pie chart in Word and save docx as PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [How to insert a pie chart into a Word document using Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}