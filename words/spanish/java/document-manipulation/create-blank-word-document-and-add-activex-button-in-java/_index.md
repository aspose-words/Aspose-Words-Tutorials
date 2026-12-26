---
category: general
date: 2026-12-20
description: Create blank Word document in Java with Aspose.Words and learn how to
  insert an ActiveX command button, set button dimensions, and save the file.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: es
lastmod: 2026-12-20
og_description: Crear un documento Word en blanco en Java usando Aspose.Words, luego
  insertar un botón de comando ActiveX, establecer sus dimensiones y guardar el resultado.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Create blank Word document and add ActiveX button in Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create blank Word document in Java with Aspose.Words and learn how
    to insert an ActiveX command button, set button dimensions, and save the file.
  headline: Create blank Word document and add ActiveX button in Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- ActiveX
- Word automation
title: Create blank Word document and add ActiveX button in Java
url: /es/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crear documento Word en blanco y agregar un botón ActiveX en Java

Si necesitas **crear un documento Word en blanco** en Java, esta guía te muestra cómo hacerlo usando Aspose.Words. También aprenderás **cómo insertar un botón ActiveX**, configurar su tamaño y guardar el archivo final. Los pasos funcionan con cualquier JDK reciente y la versión de prueba gratuita de Aspose.Words for Java.

Crear un archivo Word programáticamente te evita el formateo manual y permite la generación automática de informes. Al final de este tutorial tendrás un archivo `.docx` que contiene un botón de comando ActiveX etiquetado como “Click Me”.

## Requisitos previos

- Java 17 o posterior instalado
- Maven o Gradle para la gestión de dependencias
- Una licencia de Aspose.Words for Java (o la versión de evaluación)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Conocimientos básicos de programación en Java

> **Consejo profesional:** Cuando ejecutes el ejemplo por primera vez, Aspose.Words escribe un archivo de licencia temporal. Mantén el archivo junto a tu JAR compilado para evitar advertencias de evaluación.

## Crear documento Word en blanco con Aspose.Words

El primer paso es instanciar un objeto `Document`. Un `Document` vacío representa un archivo Word recién creado que no contiene párrafos, tablas ni otros elementos.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` proporciona una API fluida para agregar contenido, insertar controles y navegar por el árbol del documento. En este punto el archivo sigue en memoria; nada se ha escrito en disco.

## Cómo insertar un botón ActiveX en el documento Word

Aspose.Words expone la clase `Forms2OleControl` para trabajar con controles ActiveX heredados. La siguiente llamada crea un control **CommandButton** y coloca el cursor en el punto de inserción.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

El método `insertForms2OleControl` devuelve un manejador que puedes configurar antes de guardar el documento. Este es el núcleo de **cómo insertar un botón activex** en un archivo Word usando Java.

## Cómo establecer las dimensiones del botón

Un botón demasiado pequeño o desalineado se ve poco profesional. Puedes ajustar su ancho, alto y coordenadas mediante las propiedades del control.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Estas cuatro líneas responden **cómo establecer dimensiones del botón** de forma fiable. Los valores se expresan en puntos (1 pt = 1/72 pulgada), que coincide con el sistema de medición interno de Word.

## Establecer el texto del botón

El texto que aparece en el botón se controla mediante la propiedad `Caption`. Asignar una etiqueta clara mejora la usabilidad.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

Puedes reemplazar `"Click Me"` por cualquier cadena que se ajuste a tu aplicación, como `"Submit"` o `"Generate Report"`.

## Guardar y verificar el archivo Word

Finalmente, persiste el documento en disco. El archivo contendrá la página en blanco y el botón ActiveX recién insertado.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

Después de ejecutar el programa, abre `output/CommandButton.docx` en Microsoft Word. Deberías ver una sola página con un botón posicionado en las coordenadas que especificaste. Al hacer clic en el botón dentro de Word se activará el comportamiento predeterminado de ActiveX (que normalmente no hace nada a menos que adjuntes una macro).

### Resultado esperado

- Un archivo llamado `CommandButton.docx` ubicado en la carpeta `output`.
- El documento contiene una página en blanco.
- Un **CommandButton** ActiveX se muestra en (100 pt, 150 pt) con un tamaño de 120 pt × 30 pt y la etiqueta “Click Me”.

## Ejemplo completo y ejecutable

A continuación se muestra el archivo fuente completo que puedes copiar a tu IDE. Todas las importaciones necesarias están incluidas, y el código sigue la estructura paso a paso descrita arriba.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // 1. Create a new blank document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2. Insert an ActiveX CommandButton control
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);

        // 3. Set button dimensions and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin

        // 4. Define the button caption
        commandBtn.setCaption("Click Me");

        // 5. Save the document
        doc.save("output/CommandButton.docx");
    }
}
```

## Preguntas frecuentes y casos límite

| Pregunta | Respuesta |
|----------|-----------|
| **¿El botón funcionará en todas las versiones de Word?** | El CommandButton es un control ActiveX heredado compatible con las versiones de escritorio de Word en Windows. No aparece en Word para macOS ni en Word Online. |
| **¿Puedo agregar una macro manejadora de clics programáticamente?** | Aspose.Words no incrusta código VBA. Debes añadir una macro manualmente o mediante el modelo de objetos de Word después de generar el documento. |
| **¿Qué pasa si necesito un tipo de control diferente?** | Reemplaza `Forms2OleControlType.COMMAND_BUTTON` por cualquier otro valor del enum, como `CHECK_BOX` o `OPTION_BUTTON`. |
| **¿Cómo cambiar la fuente o el color del botón?** | Usa los métodos `setFontName`, `setFontSize` y `setForeColor` en el objeto `Forms2OleControl`. |
| **¿Existe una forma de insertar el botón en un documento existente?** | Carga el archivo existente con `new Document("Existing.docx")` y luego sigue los mismos pasos de inserción. |

## Próximos pasos

- Explora técnicas de **create word document java** para agregar tablas, imágenes y texto con estilo.
- Combina el botón con una macro VBA para ejecutar acciones personalizadas cuando el usuario haga clic.
- Utiliza la función de combinación de correspondencia de Aspose.Words para generar cartas personalizadas que incluyan controles ActiveX.
- Para soluciones multiplataforma, considera usar Content Controls (`StructuredDocumentTag`) en lugar de ActiveX, que son compatibles con Word para la web.

---

Al seguir este tutorial ahora sabes cómo **crear un documento Word en blanco**, **insertar un botón de comando ActiveX** y **establecer las dimensiones del botón** usando Java. El enfoque funciona con cualquier JDK reciente y te brinda control total programático sobre archivos Word, permitiendo la generación automática de documentos para informes, formularios y plantillas interactivas.


## ¿Qué deberías aprender a continuación?


Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Create a blank Word document and add an ActiveX button (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [How to insert command button in a Word document using Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [How to create blank word document with Aspose.Words for Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}