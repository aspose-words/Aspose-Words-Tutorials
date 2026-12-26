---
category: general
date: 2026-12-20
description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: es
lastmod: 2026-12-20
og_description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Crear forma de rectángulo y agrupar formas en Word con Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create rectangle shape in a Word document using Java, then group shapes
    in Word, add line shape, set fill color, and set line color.
  headline: Create rectangle shape and group shapes in Word with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Crear forma de rectángulo y agrupar formas en Word con Java
url: /es/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crear forma rectangular y agrupar formas en Word con Java

Si necesitas **crear una forma rectangular** en un documento de Word usando Java, esta guía te muestra exactamente cómo hacerlo. También aprenderás a **agrupar formas en Word**, **agregar una forma de línea**, **establecer el color de relleno** y **establecer el color de línea**, todo en un único ejemplo ejecutable.

Trabajar con Word de forma programática a menudo se siente como manejar muchos objetos pequeños. Este tutorial elimina la incertidumbre guiándote paso a paso, desde la inicialización del documento hasta el guardado del archivo final. Al final tendrás un archivo `.docx` que contiene un rectángulo y una línea, ambos dentro de un `GroupShape`.

## Prerrequisitos

Antes de comenzar, asegúrate de tener:

* Java 17 (o cualquier JDK reciente) instalado.  
* La biblioteca Aspose.Words for Java añadida a tu proyecto (coordenadas de Maven Central: `com.aspose:aspose-words:23.12`).  
* Familiaridad básica con la sintaxis de Java y la programación orientada a objetos.

No se requieren herramientas adicionales; el código se ejecuta en cualquier plataforma que soporte Java.

## Paso 1: Crear forma rectangular con DocumentBuilder

La primera tarea es crear un documento en blanco e insertar un rectángulo. El rectángulo más adelante formará parte de una forma agrupada.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Initialize a new empty document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Insert a rectangle shape (300 × 200 points) as a container
        // This container will later hold the rectangle and the line.
        GroupShape group = builder.insertGroupShape(300, 200);
```

*Por qué este paso es importante:* `DocumentBuilder` proporciona una API de alto nivel para insertar objetos directamente en el flujo del documento. Al crear primero un `GroupShape`, garantizas que tanto el rectángulo como la línea compartan el mismo espacio de coordenadas, lo que hace que el posicionamiento posterior sea predecible.

## Paso 2: Agrupar formas en Word usando un GroupShape

Un `GroupShape` actúa como un lienzo que puede contener múltiples formas hijas. Añadir el rectángulo al grupo lo mantiene organizado y permite transformaciones colectivas (p. ej., mover ambas formas juntas).

```java
        // Create a rectangle shape
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);          // Width in points
        rectangle.setHeight(80);          // Height in points
        rectangle.setLeft(10);            // X‑offset inside the group
        rectangle.setTop(10);             // Y‑offset inside the group

        // Add the rectangle to the group
        group.appendChild(rectangle);
```

*Consejo:* Ajusta `setLeft` y `setTop` para posicionar el rectángulo exactamente donde lo necesites dentro del grupo.

## Paso 3: Agregar forma de línea al grupo

Ahora insertamos una línea que compartirá el mismo sistema de coordenadas que el rectángulo. Esto demuestra cómo **agregar una forma de línea** a una colección agrupada.

```java
        // Create a line shape
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);               // Length of the line
        line.setHeight(0);                // Height is zero for a straight line
        line.setLeft(120);                // Position it to the right of the rectangle
        line.setTop(40);                  // Align vertically with the rectangle

        // Add the line to the same group
        group.appendChild(line);
```

*Por qué funciona:* La apariencia visual de una línea se define por su ancho y las propiedades de `LineFormat`, no por la altura. Al establecer la altura en `0`, la línea permanece perfectamente horizontal.

## Paso 4: Establecer color de relleno para el rectángulo

Un rectángulo sin relleno es invisible sobre una página blanca. Usa **set fill color** para que destaque.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Nota práctica:* `java.awt.Color` ofrece una amplia gama de colores predefinidos. También puedes crear colores personalizados con `new Color(r, g, b)`.

## Paso 5: Establecer color de línea para la línea

De manera similar, una línea necesita un color de trazo para ser visible. Este paso muestra **set line color**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Consejo:* `LineFormat` controla no solo el color sino también el estilo de guión, el grosor y los extremos. Siéntete libre de explorar `setWeight`, `setDashStyle`, etc., para obtener visuales más ricos.

## Paso 6: Guardar el documento con las formas agrupadas

Finalmente, escribe el documento en disco. El archivo resultante contiene el rectángulo y la línea, ambos dentro de un solo grupo.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Resultado esperado:** Al abrir `GroupShapeDemo.docx` en Microsoft Word se muestra un rectángulo gris claro y una línea horizontal azul, ambos seleccionables como un único objeto agrupado. Puedes mover, redimensionar o rotarlos juntos, lo que es ideal para crear diagramas complejos de forma programática.

## Ejemplo completo y ejecutable

A continuación se muestra el programa completo sin partes omitidas. Cópialo en un archivo `InsertGroupShapeDemo.java`, agrega la dependencia de Aspose.Words y ejecútalo.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Step 2: Insert a GroupShape that will act as a container
        GroupShape group = builder.insertGroupShape(300, 200);

        // Step 3: Create a rectangle, configure its size, position and fill
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);
        rectangle.setHeight(80);
        rectangle.setLeft(10);
        rectangle.setTop(10);
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
        group.appendChild(rectangle);

        // Step 4: Create a line, set its dimensions, position and color
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);
        line.setHeight(0);
        line.setLeft(120);
        line.setTop(40);
        line.getLineFormat().setColor(java.awt.Color.BLUE);
        group.appendChild(line);

        // Step 5: Save the document
        doc.save("GroupShapeDemo.docx");
    }
}
```

Ejecuta el programa con:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

El `GroupShapeDemo.docx` generado se encontrará en el directorio actual.

## Preguntas frecuentes y casos especiales

| Pregunta | Respuesta |
|----------|-----------|
| **¿Puedo añadir más de dos formas?** | Sí. Llama a `group.appendChild(yourShape)` por cada forma adicional. |
| **¿Qué pasa si necesito un grupo rotado?** | Después de crear el grupo, usa `group.setRotationAngle(angleInDegrees)` para rotar toda la colección. |
| **¿Existe un límite para el tamaño del grupo?** | El tamaño del grupo se define por las dimensiones que pasas a `insertGroupShape(width, height)`. Incrementa esos valores si tus formas se extienden más allá de los límites actuales. |
| **¿Cómo cambio el borde del rectángulo?** | Usa `rectangle.getLineFormat().setColor(Color.BLACK)` y `rectangle.getLineFormat().setWeight(1.0)` para establecer el color y el grosor del borde. |
| **¿Qué versión de Aspose.Words se requiere?** | El código funciona con Aspose.Words for Java 23.12 y posteriores; versiones anteriores pueden tener firmas de método diferentes. |

## Conclusión

Has aprendido a **crear una forma rectangular** en un documento de Word con Java, **agrupar formas en Word**, **agregar una forma de línea**, **establecer color de relleno** y **establecer color de línea**. Este ejemplo de extremo a extremo te brinda una base sólida para crear documentos de Word más ricos de forma programática.

A continuación, considera explorar:

* **Aplicar texto a formas** (`Shape.setText`).  
* **Usar `ShapeType.OVAL` o `ShapeType.PICTURE`** para mayor variedad visual.  
* **Exportar el documento a PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

Siéntete libre de experimentar con diferentes colores, tamaños y transformaciones de grupo para adaptarlos a tus necesidades de informes o generación de diagramas. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los tutoriales siguientes cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Add rectangle shape and group shapes in Java](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create word document java – hide shape and set fill color](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}