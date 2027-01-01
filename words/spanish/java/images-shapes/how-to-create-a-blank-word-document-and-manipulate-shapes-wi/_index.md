---
category: general
date: 2026-12-31
description: Aprenda a crear un documento Word en blanco, agrupar formas y ocultarlas
  usando Java. Esta guía cubre la agrupación y ocultación de formas en Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: es
lastmod: 2026-12-31
og_description: Crea un documento Word en blanco, agrupa formas y escóndelas con Java.
  Sigue este tutorial completo para dominar el manejo de formas en Aspose.Words.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Crea un documento Word en blanco y gestiona formas en Java – guía paso a
  paso
schemas:
- author: Aspose
  dateModified: '2026-12-31'
  description: Learn how to create a blank Word document, group shapes, and hide them
    using Java. This guide covers shape grouping and hiding in Aspose.Words.
  headline: How to create a blank Word document and manipulate shapes with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Cómo crear un documento Word en blanco y manipular formas con Java
url: /es/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Cómo crear un documento Word en blanco y manipular formas con Java

Si necesitas **crear un documento Word en blanco** que luego contenga gráficos personalizados, este tutorial te muestra exactamente cómo. Verás cómo agrupar varios objetos de dibujo, ocultar todo el grupo y, finalmente, guardar el resultado como un archivo `.docx`, todo con Java y Aspose.Words.

Además del objetivo principal, cubriremos **cómo agrupar formas** y **cómo ocultar formas** para que no aparezcan al abrir el documento. Al final de esta guía tendrás un fragmento de código reutilizable que podrás insertar en cualquier proyecto Java.

## Requisitos previos

| Requisito | Razón |
|-------------|--------|
| Java 17 or later | Las últimas características del lenguaje y mejor rendimiento |
| Aspose.Words for Java 24.10 (or newer) | Proporciona las APIs `Document`, `DocumentBuilder`, `GroupShape` y `Shape` usadas en el ejemplo |
| Maven or Gradle build tool | Simplifica la adición de la dependencia Aspose.Words |
| An IDE such as IntelliJ IDEA or Eclipse | Para una compilación y depuración fáciles |

Agrega la dependencia Aspose.Words a tu `pom.xml` si usas Maven:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

O a `build.gradle` para Gradle:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## Paso 1: Crear un documento Word en blanco

El primer paso es instanciar un objeto `Document` vacío. Este objeto representa todo el archivo Word y comienza sin contenido.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Por qué es importante*: Un documento en blanco te brinda un lienzo limpio. El `DocumentBuilder` simplifica la inserción de formas, párrafos y otros nodos sin navegar manualmente el árbol del documento.

## Paso 2: Insertar una forma de grupo para contener otros objetos de dibujo

Una **group shape** actúa como un contenedor; cualquier forma que añadas a ella se mueve y formatea junto con el resto. Esto es el núcleo de **cómo agrupar formas** en Aspose.Words.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Por qué es importante*: Agrupar formas es útil cuando necesitas tratar varios gráficos como una sola unidad, por ejemplo, mover un logotipo y su leyenda juntos.

## Paso 3: Añadir una forma rectangular dentro del grupo

Ahora creamos un rectángulo, establecemos sus dimensiones y lo adjuntamos al grupo creado previamente.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Por qué es importante*: Al agregar el rectángulo al `GroupShape`, hereda la visibilidad y posición del grupo. Puedes añadir tantas formas como necesites—líneas, imágenes, cuadros de texto—usando el mismo método `appendChild`.

## Paso 4: Ocultar todo el grupo para que no sea visible cuando se abra el documento

A veces necesitas almacenar metadatos o gráficos de marcador de posición que deben permanecer invisibles hasta un paso posterior. Esta es la esencia de **cómo ocultar formas**.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Por qué es importante*: Establecer `Hidden` a `true` marca el grupo como invisible en la interfaz de Word. Los datos de la forma permanecen en el archivo, lo que permite volver a mostrarlos programáticamente más tarde si es necesario.

## Paso 5: Guardar el documento en disco

Finalmente, persiste el documento en la ubicación que elijas. El archivo contendrá la forma de grupo oculta.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Por qué es importante*: Guardar finaliza todos los cambios. La carpeta `output` debe existir o puedes crearla programáticamente con `new File("output").mkdirs();`.

## Ejemplo completo y ejecutable

Uniendo todo, aquí tienes un programa Java autónomo que puedes compilar y ejecutar directamente.

```java
import com.aspose.words.*;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class GroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Ensure output directory exists
        Path outDir = Path.of("output");
        if (!Files.exists(outDir)) {
            Files.createDirectory(outDir);
        }

        // 1️⃣ Create a blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Insert a group shape (400x300 points)
        GroupShape group = builder.insertGroupShape(400, 300);

        // 3️⃣ Create a rectangle (200x100 points) and add it to the group
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(200);
        rectangle.setHeight(100);
        group.appendChild(rectangle);

        // 4️⃣ Hide the whole group
        group.setHidden(true);

        // 5️⃣ Save the file
        String outputFile = outDir.resolve("GroupShapeExample.docx").toString();
        doc.save(outputFile);
        System.out.println("Document successfully created at: " + outputFile);
    }
}
```

**Salida esperada**

Al abrir `GroupShapeExample.docx` en Microsoft Word, el documento aparece completamente vacío porque la forma de grupo está oculta. Si inspeccionas el archivo con el “Panel de selección” de Word (`Home → Editing → Select → Selection Pane…`), verás un grupo oculto llamado “GroupShape”. Desmarcar el ícono del ojo revelará el rectángulo.

## Preguntas comunes y manejo de casos límite

| Pregunta | Respuesta |
|----------|-----------|
| *¿Puedo volver a mostrar el grupo más tarde?* | Sí. Recupera el grupo mediante `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` y llama a `setHidden(false)`. |
| *¿Qué pasa si necesito varias formas en el mismo grupo?* | Llama a `group.appendChild(otherShape)` para cada forma adicional. Todos los hijos comparten la visibilidad y transformación del grupo. |
| *¿Afecta la propiedad hidden a la impresión?* | Las formas ocultas **no** se imprimen por defecto, coincidiendo con el comportamiento de Word. |
| *¿Hay un impacto de rendimiento cuando existen muchos grupos ocultos?* | Mínimo. Los nodos ocultos siguen formando parte del árbol del documento, pero no aumentan notablemente el tiempo de renderizado. |
| *¿Puedo establecer otras propiedades (p.ej., rotación) en el grupo?* | Absolutamente. Usa `group.setRotation(double angle)` o `group.setLeft(double x)`, `group.setTop(double y)` para reposicionar o rotar todo el grupo. |

## Consejos profesionales

- **Usa nombres descriptivos**: Asigna un nombre significativo al grupo (`group.setName("LogoGroup")`) para facilitar su recuperación posterior.
- **Ocultar/mostrar en lote**: Si necesitas alternar la visibilidad de varios grupos, recorre cada uno y establece `Hidden` en una sola pasada para reducir llamadas a la API.
- **Combinar con marcadores**: Empareja grupos ocultos con bookmarks para crear plantillas interactivas que pueden revelarse programáticamente según la entrada del usuario.

## Próximos pasos

Ahora que dominas **crear un documento Word en blanco**, **cómo agrupar formas**, y **cómo ocultar formas**, podrías explorar:

- Añadir imágenes a una group shape (`ShapeType.IMAGE`).
- Aplicar bordes y colores de relleno a las formas para visuales más ricos.
- Usar el **Selection Pane** programáticamente para listar todos los objetos ocultos.
- Convertir el `.docx` resultante a PDF manteniendo los elementos ocultos (usa `doc.save("output.pdf")`).

Estas extensiones te permiten crear plantillas de documentos sofisticadas, generadores de informes automatizados y componentes de UI basados en Word dinámicos.

---

*Has aprendido cómo crear un documento Word en blanco, agrupar objetos de dibujo, ocultarlos y guardar el archivo usando Java. Siéntete libre de adaptar el código a tus propios escenarios de automatización, ¡y comparte tus resultados en los comentarios!*

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo crear un documento Word en blanco y agrupar formas en Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [Cómo crear e insertar formas de elipse y rectángulo dentro de una group shape en un documento Word usando Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Crear un documento Word programáticamente, añadir y ocultar una forma en Java usando Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)