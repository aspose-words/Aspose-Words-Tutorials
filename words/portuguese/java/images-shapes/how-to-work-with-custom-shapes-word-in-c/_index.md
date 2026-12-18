---
category: general
date: 2026-12-01
description: Aprenda a usar formas personalizadas do Word em C# para inserir uma forma
  retangular, agrupar várias formas e ocultar a forma do Word em um documento do Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: pt
lastmod: 2026-12-01
og_description: Custom shapes word em C# permite inserir forma retangular, agrupar
  múltiplas formas e ocultar a forma de palavra com poucas linhas de código.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Formas personalizadas no Word em C# – inserir, agrupar e ocultar formas
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Como trabalhar com formas personalizadas no Word em C#
url: /pt/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como trabalhar com formas personalizadas no Word em C#

Se você precisa trabalhar com formas personalizadas no Word em um arquivo .docx, este guia mostra o processo completo. Você aprenderá como inserir uma forma retangular, agrupar várias formas e ocultar uma forma no Word usando Aspose.Words para .NET.

Criar e gerenciar formas em documentos Word costuma parecer uma tarefa de interface separada, mas o controle programático oferece resultados repetíveis e automatizados. Este tutorial cobre tudo o que você precisa, desde a configuração do projeto até um exemplo totalmente executável.

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

* .NET 6.0 SDK ou posterior instalado  
* Visual Studio 2022 (ou qualquer IDE que suporte .NET)  
* Uma licença do Aspose.Words para .NET (a versão de avaliação gratuita funciona para testes)  

Você também precisa de uma referência ao pacote NuGet `Aspose.Words`:

```bash
dotnet add package Aspose.Words
```

## Criar formas personalizadas no Word com C#

O primeiro passo é criar um novo objeto `Document` e um `DocumentBuilder`. O builder fornece métodos para posicionar formas em qualquer lugar do documento.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

A classe `Document` representa o arquivo .docx completo, enquanto `DocumentBuilder` funciona como um cursor que permite adicionar parágrafos, tabelas e formas.

## Inserir uma forma retangular

Para demonstrar **inserir forma retangular**, chame `InsertShape` com `ShapeType.Rectangle`. O método recebe o tipo da forma e sua largura/altura em pontos (1 pt = 1/72 polegada).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

O retângulo agora está na página atual. Você pode movê‑lo posteriormente ajustando as propriedades `Left` e `Top`, se necessário.

## Inserir uma forma elíptica (opcional)

Um companheiro comum de um retângulo é uma elipse. Adicionar uma elipse segue o mesmo padrão.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Ambas as formas são objetos independentes que podem ser manipulados individualmente.

## Agrupar várias formas

Quando você deseja tratar várias formas como uma única unidade, **como agrupar formas** criando um `GroupShape`. O grupo atua como um contêiner; qualquer transformação aplicada ao grupo afeta todas as formas filhas.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

Neste ponto o retângulo e a elipse estão **agrupados** juntos. Você pode girar, redimensionar ou mover o grupo como um todo.

## Ocultar uma forma no Word

Às vezes você precisa que uma forma exista na estrutura do documento, mas permaneça invisível para o leitor. A propriedade `Hidden` implementa **ocultar forma no Word**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

Quando `Hidden` é `true`, a forma não aparece no documento renderizado, porém permanece no XML. Isso é útil para armazenar metadados ou marcadores de posição que você revelará programaticamente mais tarde.

## Salvar o documento contendo as formas agrupadas

Por fim, grave o documento no disco. O arquivo conterá o grupo oculto, que pode ser verificado abrindo o documento no Microsoft Word e ativando “Mostrar texto oculto” (Arquivo → Opções → Exibição).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

Executar o programa cria `GroupedShapes.docx` na pasta de saída. Abrir o arquivo não mostra formas visíveis porque o grupo está oculto, mas o XML ainda referencia o retângulo e a elipse.

![Exemplo de formas personalizadas no Word](https://example.com/images/custom-shapes-word.png "Exemplo de formas personalizadas no Word")

*A captura de tela ilustra o grupo oculto (visível somente quando o texto oculto está habilitado).*

## Variações comuns e casos de borda

### Adicionar mais de duas formas

Você pode acrescentar qualquer número de formas a um `GroupShape`. Basta chamar `groupShape.AppendChild` para cada nova forma. Lembre‑se de que cada filho deve ser criado com a mesma instância de `DocumentBuilder`; caso contrário, você receberá um `ArgumentException`.

### Alterar a visibilidade após salvar

Se precisar revelar uma forma oculta posteriormente, carregue o documento, localize o grupo e defina `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Posicionar formas em relação ao texto

Por padrão, as formas inseridas são ancoradas ao parágrafo onde o builder está posicionado. Para ancorá‑las a uma página ou margem específica, ajuste as propriedades `RelativeHorizontalPosition` e `RelativeVerticalPosition`.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Compatibilidade com versões mais antigas do Word

Aspose.Words grava o formato Open XML moderno, que o Word 2007 e posteriores conseguem ler. Se precisar suportar o Word 2003, salve o documento como `.doc` em vez de `.docx`. As APIs de forma permanecem as mesmas.

## Dicas práticas

* **Dica profissional:** Defina `Shape.WrapType = WrapType.None` quando quiser que a forma flutue acima do texto sem afetar o layout.  
* **Cuidado com:** Adicionar uma forma a um grupo que já contém a mesma instância de forma lançará uma `InvalidOperationException`. Sempre crie uma nova forma antes de acrescentar.  
* **Observação de desempenho:** Agrupar muitas formas pode aumentar o tamanho do arquivo porque a geometria de cada forma é armazenada separadamente. Se precisar apenas de um composto visual, considere desenhar uma única forma com um caminho complexo em vez de um grupo.

## Listagem completa do código‑fonte

A seguir está o programa completo, pronto‑para‑executar. Copie‑o para um novo projeto de console, restaure o pacote NuGet e execute.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

Executar o programa produz `GroupedShapes.docx`. Abrir o arquivo no Word não mostra formas visíveis, a menos que o texto oculto esteja exibido, confirmando que **ocultar forma no Word** funcionou como esperado.

## Conclusão

Agora você sabe como usar **formas personalizadas no Word** em C# para inserir uma forma retangular, **agrupar várias formas** e **ocultar forma no Word** quando necessário. O exemplo completo demonstra um fluxo de trabalho prático que pode ser adaptado a cenários de geração de documentos mais complexos, como diagramas dinâmicos, marcadores de posição para dados posteriores ou modelos interativos.

**Próximos passos**

* Explore outros tipos de forma, como `ShapeType.Polygon` ou `ShapeType.Line`.  
* Combine formas agrupadas com controles de conteúdo para criar modelos reutilizáveis.  
* Aprenda a exportar o documento para PDF preservando as propriedades das formas.

Sinta‑se à vontade para experimentar o código, ajustar dimensões ou adicionar texto dentro das formas. Dominar formas personalizadas no Word abre a porta para automação avançada que vai além do texto simples. Boa codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui código completo e funcional com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create rectangle shape and group multiple shapes in C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [How to group shapes in Word using C# and Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}