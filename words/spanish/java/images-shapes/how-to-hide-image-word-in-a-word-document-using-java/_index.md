---
category: general
date: 2026-11-28
description: ocultar la palabra “image” en un documento Word con Java – guía paso
  a paso que incluye el código para ocultar la imagen, cómo ocultar la imagen, eliminar
  la palabra “image” y hacer invisible la forma.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- hide image word
- how to hide picture
- remove image word
- make shape invisible
- hide picture code
language: es
lastmod: 2026-11-28
og_description: ocultar imagen en un documento Word usando Java. Sigue este tutorial
  para aprender el código para ocultar imágenes, cómo ocultar una imagen, eliminar
  la imagen y hacer que la forma sea invisible.
og_image_alt: Screenshot of a Word document after hide image word operation
og_title: Ocultar la palabra de imagen en Word con Java – guía completa de código
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: hide image word in a Word document with Java – step‑by‑step guide that
    includes hide picture code, how to hide picture, remove image word and make shape
    invisible.
  headline: How to hide image word in a Word document using Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Cómo ocultar la palabra “imagen” en un documento de Word usando Java
url: /es/java/images-shapes/how-to-hide-image-word-in-a-word-document-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo ocultar la imagen en un documento Word usando Java

Si necesitas **ocultar la imagen** en un documento Word, esta guía te muestra exactamente cómo hacerlo con Java. También aprenderás **cómo ocultar una imagen** programáticamente, verás el **código para ocultar imágenes** y comprenderás cómo **eliminar la imagen** o **hacer que la forma sea invisible** cuando sea necesario.

En este tutorial tú:

* Cargarás un archivo `.docx` con Aspose.Words para Java.  
* Ubicarás la primera imagen (o cualquier forma) en el documento.  
* Establecerás la propiedad `hidden` de la forma para que la imagen no se muestre en la interfaz.  
* Guardarás el archivo modificado preservando todo el contenido restante.

Los pasos funcionan con Aspose.Words 23.12 (la última versión al momento de escribir) y requieren solo un runtime de Java 8 o superior.

## Requisitos previos

* Java 8 o superior instalado.  
* Maven o Gradle para la gestión de dependencias (el ejemplo usa Maven).  
* Biblioteca Aspose.Words para Java – agrega la siguiente dependencia a tu `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>23.12</version>
</dependency>
```

* Un documento Word (`input.docx`) que contenga al menos una imagen o forma que desees ocultar.

## Ocultar la imagen usando Aspose.Words

El núcleo de la solución son unas cuantas llamadas a la API que **ocultan la imagen** marcando la forma como oculta. El mismo enfoque también satisface el requisito de **hacer que la forma sea invisible**.

```java
import com.aspose.words.*;

public class HideImageWordExample {
    public static void main(String[] args) throws Exception {
        // Step 1: Load the Word document
        Document doc = new Document("YOUR_DIRECTORY/input.docx");

        // Step 2: Retrieve the first shape (e.g., a picture) in the document
        Shape picture = (Shape) doc.getChild(NodeType.SHAPE, 0, true);
        if (picture == null) {
            System.out.println("No shape found – nothing to hide.");
            return;
        }

        // Step 3: Hide the shape so it will not be visible in the UI
        picture.setHidden(true);

        // Step 4: Save the modified document
        doc.save("YOUR_DIRECTORY/output.docx");
        System.out.println("Document saved. The image is now hidden.");
    }
}
```

### Por qué funciona

* `Document.getChild(NodeType.SHAPE, 0, true)` recorre el árbol del documento y devuelve el primer nodo `Shape`, que representa imágenes, dibujos o cualquier objeto gráfico.  
* `Shape.setHidden(true)` establece el atributo *Hidden* subyacente de Word. Los procesadores de texto tratan los objetos ocultos como invisibles en la UI mientras los mantienen en la estructura del archivo, cumpliendo **hacer que la forma sea invisible**.  
* Guardar el documento escribe el atributo actualizado de vuelta al paquete `.docx`, de modo que cualquier consumidor que respete la bandera oculta (p. ej., Microsoft Word, LibreOffice) no mostrará la imagen.

## Cómo ocultar una imagen programáticamente

Si prefieres dirigirte a imágenes por nombre, tipo alternativo o un párrafo específico, puedes iterar sobre todas las formas y ocultar solo las que coincidan. Esto demuestra el patrón **cómo ocultar una imagen** y amplía el básico **código para ocultar imágenes**.

```java
for (Shape shape : (Iterable<Shape>) doc.getChildNodes(NodeType.SHAPE, true)) {
    if (shape.getShapeType() == ShapeType.IMAGE) {
        // Optional: hide only pictures that contain a specific file name
        String fileName = shape.getImageData().getFileName();
        if (fileName != null && fileName.endsWith(".png")) {
            shape.setHidden(true);
        }
    }
}
```

*El bucle itera a través de cada forma, verifica si es una imagen y luego la oculta según criterios personalizados. Esto es útil cuando necesitas **eliminar la imagen** solo bajo ciertas condiciones.*

## Eliminar la imagen del documento

A veces puede que quieras borrar la imagen completamente en lugar de solo ocultarla. El fragmento siguiente muestra cómo **eliminar la imagen** manteniendo intacto el texto circundante.

```java
// Remove the shape from its parent node
Node parent = picture.getParentNode();
if (parent != null) {
    parent.removeChild(picture);
}
```

*Eliminar el nodo suprime los datos de la imagen del paquete del documento, lo que puede reducir el tamaño del archivo si se eliminan muchas imágenes.*

## Hacer que la forma sea invisible – opciones adicionales

Word también soporta una propiedad *Visible* en las formas. Establecer `Visible` a `false` es otra forma de lograr el efecto **hacer que la forma sea invisible**, especialmente para documentos heredados que ignoran la bandera oculta.

```java
picture.setVisible(false);
```

*Utiliza esta propiedad cuando encuentres un documento que aún muestra imágenes ocultas en ciertos visores.*

## Código para ocultar imágenes explicado línea por línea

| Línea | Explicación |
|------|-------------|
| `Document doc = new Document("YOUR_DIRECTORY/input.docx");` | Carga el archivo `.docx` fuente en memoria. |
| `Shape picture = (Shape) doc.getChild(NodeType.SHAPE, 0, true);` | Obtiene la primera forma (usualmente la primera imagen). |
| `picture.setHidden(true);` | Marca la forma como oculta, cumpliendo el requisito **ocultar la imagen**. |
| `doc.save("YOUR_DIRECTORY/output.docx");` | Escribe el documento modificado en disco, preservando el atributo oculto. |

Ejecutar el programa produce `output.docx` donde la imagen original es invisible en la UI de Word pero sigue presente en el archivo, permitiéndote volver a mostrarla más tarde si lo deseas.

## Resultado esperado

Abre `output.docx` en Microsoft Word:

* La imagen que originalmente era visible ahora se omite en la vista de página.  
* Si habilitas “Mostrar texto oculto” (Word → Opciones → Mostrar), la imagen oculta reaparecerá, confirmando que la forma solo se ocultó, no se eliminó.  

Este comportamiento coincide con la intención del **código para ocultar imágenes** y demuestra cómo **hacer que la forma sea invisible** sin perder los datos subyacentes.

## Errores comunes y consejos profesionales

* **Comprobaciones de nulo** – Siempre verifica que `doc.getChild(NodeType.SHAPE, …)` devuelva un objeto distinto de null; de lo contrario obtendrás una `NullPointerException`.  
* **Múltiples imágenes** – El ejemplo oculta solo la primera forma. Usa el patrón de iteración de la sección **cómo ocultar una imagen** cuando los documentos contienen varias imágenes.  
* **Rendimiento** – Para documentos muy grandes, considera cargar solo las secciones necesarias con `LoadOptions` para reducir el consumo de memoria.  
* **Compatibilidad** – La bandera oculta es respetada por Word 2010 y versiones posteriores. Visores más antiguos pueden seguir mostrando la imagen; en ese caso, usa `setVisible(false)` como alternativa.

## Conclusión

Ahora sabes cómo **ocultar la imagen** en un documento Word usando Java, cómo escribir el **código para ocultar imágenes**, y cómo **eliminar la imagen** o **hacer que la forma sea invisible** cuando tu escenario lo requiera. Al aprovechar Aspose.Words para Java, la solución se mantiene concisa, fiable y fácil de integrar en pipelines de automatización más amplios.

**Próximos pasos**

* Explora la API de Aspose.Words para ocultar o mostrar formas de forma condicional basada en metadatos personalizados.  
* Combina esta técnica con la conversión de documentos (p. ej., DOCX → PDF) para producir PDFs limpios sin gráficos ocultos.  
* Investiga el patrón **cómo ocultar una imagen** para otros tipos de archivo como Excel o PowerPoint usando las bibliotecas Aspose correspondientes.

¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Create new Word document with a hidden picture – step‑by‑step guide](/words/english/java/images-shapes/create-new-word-document-with-a-hidden-picture-step-by-step/)
- [Create Word Document Java – Insert and Hide Images with Aspose.Words](/words/english/java/images-shapes/create-word-document-java-insert-and-hide-images-with-aspose/)
- [How to hide shape in a Word document using Java](/words/english/java/images-shapes/how-to-hide-shape-in-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}