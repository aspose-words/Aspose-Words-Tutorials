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
language: pt
lastmod: 2026-12-20
og_description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Create rectangle shape and group shapes in Word with Java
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
title: Criar forma de retângulo e agrupar formas no Word com Java
url: /pt/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Criar forma retangular e agrupar formas no Word com Java

Se você precisa **criar forma retangular** em um documento Word usando Java, este guia mostra exatamente como fazer. Você também aprenderá a **agrupar formas no Word**, **adicionar forma de linha**, **definir cor de preenchimento** e **definir cor da linha** — tudo em um único exemplo executável.

Trabalhar programaticamente com Word muitas vezes parece manipular muitos objetos pequenos. Este tutorial elimina as suposições, guiando‑o passo a passo, desde a inicialização do documento até a gravação do arquivo final. Ao final, você terá um arquivo `.docx` que contém um retângulo e uma linha, ambos dentro de um `GroupShape`.

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

* Java 17 (ou qualquer JDK recente) instalado.  
* A biblioteca Aspose.Words for Java adicionada ao seu projeto (coordenadas do Maven Central: `com.aspose:aspose-words:23.12`).  
* Familiaridade básica com a sintaxe Java e programação orientada a objetos.

Nenhuma ferramenta adicional é necessária; o código funciona em qualquer plataforma que suporte Java.

## Etapa 1: Criar forma retangular com DocumentBuilder

A primeira tarefa é criar um documento em branco e inserir um retângulo. O retângulo mais tarde fará parte de uma forma agrupada.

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

*Por que esta etapa importa:* `DocumentBuilder` fornece uma API de alto nível para inserir objetos diretamente no fluxo do documento. Ao criar um `GroupShape` primeiro, você garante que tanto o retângulo quanto a linha compartilhem o mesmo espaço de coordenadas, tornando o posicionamento posterior previsível.

## Etapa 2: Agrupar formas no Word usando um GroupShape

Um `GroupShape` funciona como uma tela que pode conter várias formas filhas. Adicionar o retângulo ao grupo mantém a organização e permite transformações coletivas (por exemplo, mover ambas as formas juntas).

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

*Dica:* Ajuste `setLeft` e `setTop` para posicionar o retângulo exatamente onde você precisa dentro do grupo.

## Etapa 3: Adicionar forma de linha ao grupo

Agora inserimos uma linha que compartilhará o mesmo sistema de coordenadas do retângulo. Isso demonstra como **adicionar forma de linha** a uma coleção agrupada.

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

*Por que isso funciona:* A aparência visual de uma linha é definida por sua largura e pelas propriedades `LineFormat`, não por altura. Definindo a altura como `0`, a linha permanece perfeitamente horizontal.

## Etapa 4: Definir cor de preenchimento para o retângulo

Um retângulo sem preenchimento é invisível em uma página branca. Use **set fill color** para fazê‑lo se destacar.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Observação prática:* `java.awt.Color` oferece uma ampla gama de cores predefinidas. Você também pode criar cores personalizadas com `new Color(r, g, b)`.

## Etapa 5: Definir cor da linha para a linha

Da mesma forma, uma linha precisa de uma cor de traço para ser visível. Esta etapa demonstra **set line color**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Dica:* `LineFormat` controla não apenas a cor, mas também o estilo de traço, espessura e extremidades. Sinta‑se à vontade para explorar `setWeight`, `setDashStyle`, etc., para visuais mais ricos.

## Etapa 6: Salvar o documento com as formas agrupadas

Por fim, grave o documento no disco. O arquivo resultante contém o retângulo e a linha, ambos dentro de um único grupo.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Resultado esperado:** Ao abrir `GroupShapeDemo.docx` no Microsoft Word, você verá um retângulo cinza‑claro e uma linha horizontal azul, ambos selecionáveis como um único objeto agrupado. Você pode mover, redimensionar ou girar ambos juntos, o que é ideal para criar diagramas complexos programaticamente.

## Exemplo completo e executável

Abaixo está o programa completo sem partes omitidas. Copie‑o para um arquivo `InsertGroupShapeDemo.java`, adicione a dependência Aspose.Words e execute.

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

Execute o programa com:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

O `GroupShapeDemo.docx` gerado será localizado no diretório atual.

## Perguntas frequentes e casos de borda

| Pergunta | Resposta |
|----------|----------|
| **Posso adicionar mais de duas formas?** | Sim. Chame `group.appendChild(yourShape)` para cada forma adicional. |
| **E se eu precisar de um grupo rotacionado?** | Após criar o grupo, use `group.setRotationAngle(angleInDegrees)` para girar toda a coleção. |
| **Existe um limite para o tamanho do grupo?** | O tamanho do grupo é definido pelas dimensões que você passa para `insertGroupShape(width, height)`. Aumente esses valores se suas formas ultrapassarem os limites atuais. |
| **Como altero a borda do retângulo?** | Use `rectangle.getLineFormat().setColor(Color.BLACK)` e `rectangle.getLineFormat().setWeight(1.0)` para definir a cor e a espessura da borda. |
| **Qual versão do Aspose.Words é necessária?** | O código funciona com Aspose.Words for Java 23.12 ou posterior; versões anteriores podem ter assinaturas de método diferentes. |

## Conclusão

Você aprendeu a **criar forma retangular** em um documento Word com Java, **agrupar formas no Word**, **adicionar forma de linha**, **definir cor de preenchimento** e **definir cor da linha**. Este exemplo de ponta a ponta fornece uma base sólida para criar documentos Word mais ricos programaticamente.

Em seguida, considere explorar:

* **Aplicar texto às formas** (`Shape.setText`).  
* **Usar `ShapeType.OVAL` ou `ShapeType.PICTURE`** para maior variedade visual.  
* **Exportar o documento para PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

Sinta‑se à vontade para experimentar diferentes cores, tamanhos e transformações de grupo para atender às suas necessidades de relatórios ou geração de diagramas. Feliz codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui código completo e funcional com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas em seus próprios projetos.

- [Add rectangle shape and group shapes in Java](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create word document java – hide shape and set fill color](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}