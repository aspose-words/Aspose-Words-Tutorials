---
category: general
date: 2026-11-28
description: ocultar imagem em um documento Word com Java – guia passo a passo que
  inclui código para ocultar a imagem, como ocultar a imagem, remover a imagem e tornar
  a forma invisível.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- hide image word
- how to hide picture
- remove image word
- make shape invisible
- hide picture code
language: pt
lastmod: 2026-11-28
og_description: ocultar imagem em um documento Word usando Java. Siga este tutorial
  para aprender o código de ocultar imagem, como ocultar imagem, remover imagem e
  tornar a forma invisível.
og_image_alt: Screenshot of a Word document after hide image word operation
og_title: Ocultar palavra de imagem no Word com Java – guia completo de código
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
title: Como ocultar a imagem em um documento Word usando Java
url: /pt/java/images-shapes/how-to-hide-image-word-in-a-word-document-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como ocultar imagem word em um documento Word usando Java

Se você precisa **hide image word** em um documento Word, este guia mostra exatamente como fazer isso com Java. Você também aprenderá **how to hide picture** programaticamente, verá o **hide picture code** e entenderá como **remove image word** ou **make shape invisible** quando necessário.

Neste tutorial você irá:

* Carregar um arquivo `.docx` com Aspose.Words for Java.  
* Localizar a primeira imagem (ou qualquer forma) no documento.  
* Definir a propriedade `hidden` da forma para que a imagem não seja exibida na interface.  
* Salvar o arquivo modificado preservando todo o restante do conteúdo.

As etapas funcionam com Aspose.Words 23.12 (a versão mais recente no momento da escrita) e requerem apenas um runtime Java 8 ou superior.

## Pré-requisitos

* Java 8 ou superior instalado.  
* Maven ou Gradle para gerenciamento de dependências (o exemplo usa Maven).  
* Biblioteca Aspose.Words for Java – adicione a seguinte dependência ao seu `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>23.12</version>
</dependency>
```

* Um documento Word (`input.docx`) que contém ao menos uma imagem ou forma que você deseja ocultar.

## Ocultar imagem word usando Aspose.Words

O núcleo da solução consiste em algumas chamadas de API que **hide image word** marcando a forma como oculta. A mesma abordagem também atende ao requisito de **make shape invisible**.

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

### Por que isso funciona

* `Document.getChild(NodeType.SHAPE, 0, true)` percorre a árvore do documento e retorna o primeiro nó `Shape`, que representa imagens, desenhos ou qualquer objeto gráfico.  
* `Shape.setHidden(true)` define o atributo *Hidden* subjacente do Word. Os processadores de texto tratam objetos ocultos como invisíveis na interface, mantendo-os na estrutura do arquivo, atendendo ao requisito de **make shape invisible**.  
* Salvar o documento grava o atributo atualizado de volta ao pacote `.docx`, de modo que qualquer consumidor que respeite a flag oculta (por exemplo, Microsoft Word, LibreOffice) não exibirá a imagem.

## Como ocultar imagem programaticamente

Se você prefere direcionar imagens por nome, tipo alternativo ou um parágrafo específico, pode iterar sobre todas as formas e ocultar apenas as correspondentes. Isso demonstra o padrão **how to hide picture** e amplia o **hide picture code** básico.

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

*O loop itera por cada forma, verifica se é uma imagem e então a oculta com base em critérios personalizados. Isso é útil quando você precisa **remove image word** apenas sob certas condições.*

## Remover imagem word do documento

Às vezes você pode querer excluir a imagem completamente ao invés de apenas ocultá‑la. O trecho a seguir mostra como **remove image word** mantendo o texto ao redor intacto.

```java
// Remove the shape from its parent node
Node parent = picture.getParentNode();
if (parent != null) {
    parent.removeChild(picture);
}
```

*Remover o nó elimina os dados da imagem do pacote do documento, o que pode reduzir o tamanho do arquivo se muitas imagens forem removidas.*

## Tornar forma invisível – opções adicionais

O Word também suporta a propriedade *Visible* em formas. Definir `Visible` como `false` é outra forma de alcançar o efeito **make shape invisible**, especialmente em documentos legados que ignoram a flag oculta.

```java
picture.setVisible(false);
```

*Use esta propriedade quando encontrar um documento que ainda exibe imagens ocultas em determinados visualizadores.*

## Código de ocultar imagem explicado linha por linha

| Linha | Explicação |
|------|-------------|
| `Document doc = new Document("YOUR_DIRECTORY/input.docx");` | Carrega o `.docx` de origem na memória. |
| `Shape picture = (Shape) doc.getChild(NodeType.SHAPE, 0, true);` | Recupera a primeira forma (geralmente a primeira imagem). |
| `picture.setHidden(true);` | Marca a forma como oculta, atendendo ao requisito **hide image word**. |
| `doc.save("YOUR_DIRECTORY/output.docx");` | Grava o documento modificado no disco, preservando o atributo oculto. |

Executar o programa produz `output.docx` onde a imagem original está invisível na interface do Word, mas ainda presente no arquivo, permitindo que você a torne visível novamente mais tarde, se necessário.

## Resultado esperado

Abra `output.docx` no Microsoft Word:

* A imagem que estava originalmente visível agora está omitida da visualização da página.  
* Se você habilitar “Mostrar texto oculto” (Word → Opções → Exibição), a imagem oculta reaparecerá, confirmando que a forma foi apenas ocultada, não removida.

## Armadilhas comuns e dicas profissionais

* **Verificações de null** – Sempre verifique se `doc.getChild(NodeType.SHAPE, …)` retorna um objeto não‑null; caso contrário, você receberá um `NullPointerException`.  
* **Múltiplas imagens** – O exemplo oculta apenas a primeira forma. Use o padrão de iteração da seção **how to hide picture** quando os documentos contêm várias imagens.  
* **Desempenho** – Para documentos muito grandes, considere carregar apenas as seções necessárias com `LoadOptions` para reduzir o consumo de memória.  
* **Compatibilidade** – A flag oculta é respeitada pelo Word 2010 e posteriores. Visualizadores mais antigos podem ainda exibir a imagem; nesse caso, use `setVisible(false)` como alternativa.

## Conclusão

Agora você sabe como **hide image word** em um documento Word usando Java, como escrever o **hide picture code**, e como **remove image word** ou **make shape invisible** quando seu cenário exigir. Ao aproveitar o Aspose.Words for Java, a solução permanece concisa, confiável e fácil de integrar em pipelines de automação maiores.

**Próximos passos**

* Explore a API Aspose.Words para ocultar ou tornar visíveis formas condicionalmente com base em metadados personalizados.  
* Combine esta técnica com a conversão de documentos (por exemplo, DOCX → PDF) para produzir PDFs limpos sem gráficos ocultos.  
* Investigue o padrão **how to hide picture** para outros tipos de arquivo, como Excel ou PowerPoint, usando as bibliotecas Aspose correspondentes.

Feliz codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Criar novo documento Word com uma imagem oculta – guia passo a passo](/words/english/java/images-shapes/create-new-word-document-with-a-hidden-picture-step-by-step/)
- [Criar documento Word Java – Inserir e ocultar imagens com Aspose.Words](/words/english/java/images-shapes/create-word-document-java-insert-and-hide-images-with-aspose/)
- [Como ocultar forma em um documento Word usando Java](/words/english/java/images-shapes/how-to-hide-shape-in-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}