---
category: general
date: 2026-12-31
description: Aprenda a criar um documento Word em branco, agrupar formas e ocultá‑las
  usando Java. Este guia aborda o agrupamento e a ocultação de formas no Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: pt
lastmod: 2026-12-31
og_description: Crie um documento Word em branco, agrupe formas e oculte-as com Java.
  Siga este tutorial completo para dominar o manuseio de formas no Aspose.Words.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Crie um documento Word em branco e gerencie formas em Java – guia passo
  a passo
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
title: Como criar um documento Word em branco e manipular formas com Java
url: /pt/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Como criar um documento Word em branco e manipular formas com Java

Se você precisa **criar um documento Word em branco** que mais tarde contenha gráficos personalizados, este tutorial mostra exatamente como fazer. Você verá como agrupar vários objetos de desenho, ocultar todo o grupo e, finalmente, salvar o resultado como um arquivo `.docx` — tudo com Java e Aspose.Words.

Além do objetivo principal, abordaremos **como agrupar formas** e **como ocultar formas** para que não apareçam quando o documento for aberto. Ao final deste guia, você terá um trecho de código reutilizável que pode inserir em qualquer projeto Java.

## Pré-requisitos

| Requisito | Motivo |
|-------------|--------|
| Java 17 ou posterior | Os recursos mais recentes da linguagem e melhor desempenho |
| Aspose.Words for Java 24.10 (ou mais recente) | Fornece as APIs `Document`, `DocumentBuilder`, `GroupShape` e `Shape` usadas no exemplo |
| Ferramenta de build Maven ou Gradle | Simplifica a adição da dependência Aspose.Words |
| Uma IDE como IntelliJ IDEA ou Eclipse | Para compilação e depuração fáceis |

Adicione a dependência Aspose.Words ao seu `pom.xml` se você usar Maven:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Ou ao `build.gradle` para Gradle:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## Etapa 1: Criar um documento Word em branco

O primeiro passo é instanciar um objeto `Document` vazio. Esse objeto representa todo o arquivo Word e começa sem conteúdo.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Por que isso importa*: Um documento em branco fornece uma tela limpa. O `DocumentBuilder` simplifica a inserção de formas, parágrafos e outros nós sem precisar navegar manualmente na árvore do documento.

## Etapa 2: Inserir um group shape para conter outros objetos de desenho

Um **group shape** funciona como um contêiner; qualquer forma que você adicionar a ele se move e formata em conjunto. Isso é o núcleo de **como agrupar formas** no Aspose.Words.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Por que isso importa*: Agrupar formas é útil quando você precisa tratar vários gráficos como uma única unidade — por exemplo, mover um logotipo e sua legenda juntos.

## Etapa 3: Adicionar uma forma retangular dentro do grupo

Agora criamos um retângulo, definimos suas dimensões e o anexamos ao grupo criado anteriormente.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Por que isso importa*: Ao anexar o retângulo ao `GroupShape`, ele herda a visibilidade e o posicionamento do grupo. Você pode adicionar quantas formas precisar — linhas, imagens, caixas de texto — usando o mesmo método `appendChild`.

## Etapa 4: Ocultar todo o grupo para que não seja visível quando o documento for aberto

Às vezes você precisa armazenar metadados ou gráficos de espaço reservado que devem permanecer invisíveis até uma etapa posterior. Essa é a essência de **como ocultar formas**.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Por que isso importa*: Definir `Hidden` como `true` marca o grupo como invisível na interface do Word. Os dados da forma permanecem no arquivo, permitindo que você o torne visível programaticamente mais tarde, se necessário.

## Etapa 5: Salvar o documento no disco

Finalmente, persista o documento em um local de sua escolha. O arquivo conterá o group shape oculto.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Por que isso importa*: Salvar finaliza todas as alterações. A pasta `output` deve existir ou você pode criá‑la programaticamente com `new File("output").mkdirs();`.

## Exemplo completo e executável

Juntando tudo, aqui está um programa Java autônomo que você pode compilar e executar diretamente.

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

**Saída esperada**

Ao abrir `GroupShapeExample.docx` no Microsoft Word, o documento aparece completamente vazio porque o group shape está oculto. Se você inspecionar o arquivo com o “Painel de Seleção” do Word (`Home → Editing → Select → Selection Pane…`), verá um grupo oculto chamado “GroupShape”. Desmarcar o ícone de olho revelará o retângulo.

## Perguntas comuns e tratamento de casos extremos

| Pergunta | Resposta |
|----------|----------|
| *Posso tornar o grupo visível novamente mais tarde?* | Sim. Recupere o grupo via `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` e chame `setHidden(false)`. |
| *E se eu precisar de várias formas no mesmo grupo?* | Chame `group.appendChild(otherShape)` para cada forma adicional. Todos os filhos compartilham a visibilidade e a transformação do grupo. |
| *A flag hidden afeta a impressão?* | Formas ocultas **não** são impressas por padrão, correspondendo ao comportamento do Word. |
| *Existe impacto de desempenho quando existem muitos grupos ocultos?* | Mínimo. Nós ocultos ainda fazem parte da árvore do documento, mas não aumentam o tempo de renderização de forma perceptível. |
| *Posso definir outras propriedades (por exemplo, rotação) no grupo?* | Absolutamente. Use `group.setRotation(double angle)` ou `group.setLeft(double x)`, `group.setTop(double y)` para reposicionar ou girar todo o grupo. |

## Dicas profissionais

- **Use nomes descritivos**: Atribua um nome significativo ao grupo (`group.setName("LogoGroup")`) para facilitar a recuperação posterior.
- **Ocultar/mostrar em lote**: Se precisar alternar a visibilidade de vários grupos, percorra‑os em loop e defina `Hidden` de uma só vez para reduzir chamadas à API.
- **Combine com marcadores**: Associe grupos ocultos a marcadores para criar modelos interativos que podem ser revelados programaticamente com base na entrada do usuário.

## Próximos passos

Agora que você dominou **criar documento Word em branco**, **como agrupar formas**, e **como ocultar formas**, você pode explorar:

- Adicionar imagens a um group shape (`ShapeType.IMAGE`).
- Aplicar bordas e cores de preenchimento às formas para visuais mais ricos.
- Usar o **Painel de Seleção** programaticamente para listar todos os objetos ocultos.
- Converter o `.docx` resultante para PDF preservando os elementos ocultos (use `doc.save("output.pdf")`).

Essas extensões permitem criar modelos de documentos sofisticados, geradores de relatórios automatizados e componentes de UI dinâmicos baseados em Word.

---

*Você aprendeu como criar um documento Word em branco, agrupar objetos de desenho, ocultá‑los e salvar o arquivo usando Java. Sinta‑se à vontade para adaptar o código para seus próprios cenários de automação e compartilhe seus resultados nos comentários!*

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como criar um documento Word em branco e agrupar formas em Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [Como criar e inserir formas de elipse e retângulo dentro de um group shape em um documento Word usando Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Criar um documento Word programaticamente, adicionar e ocultar uma forma em Java usando Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)