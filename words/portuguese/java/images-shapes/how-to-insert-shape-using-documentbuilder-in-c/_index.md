---
category: general
date: 2026-11-28
description: Inserir forma usando DocumentBuilder em C# para criar formas agrupadas
  em um arquivo DOCX. Siga este guia passo a passo do Aspose.Words com código completo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: pt
lastmod: 2026-11-28
og_description: Inserir forma usando DocumentBuilder em C# para criar formas retangulares
  agrupadas em um arquivo DOCX. Aprenda o código completo, por que cada passo importa
  e como estendê-lo.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Inserir forma usando DocumentBuilder em C# – guia completo
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: Como inserir forma usando DocumentBuilder em C#
url: /pt/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como inserir shape using DocumentBuilder em C#

Se você precisa **insert shape using DocumentBuilder** em um arquivo .docx, este tutorial mostra exatamente como fazer isso com Aspose.Words para .NET. Seja gerando contratos, relatórios ou diagramas personalizados, você aprenderá a criar um group shape, adicionar um retângulo e salvar o resultado — tudo em algumas linhas concisas de C#.

Trabalhar com formas torna‑se simples assim que você entende a relação entre **DocumentBuilder**, **GroupShape** e objetos individuais **Rectangle shape**. Ao final deste guia, você terá um trecho de código reutilizável, saberá por que cada chamada é necessária e estará pronto para adaptar o padrão a outros tipos de forma.

## Pré-requisitos

* .NET 6.0 (ou posterior) instalado.
* Uma licença válida do Aspose.Words para .NET ou uma licença de avaliação temporária.
* Familiaridade básica com C# e Visual Studio (ou qualquer IDE de sua preferência).

Nenhum pacote NuGet adicional é necessário além de `Aspose.Words`.

## O que o tutorial cobre

* Criar um `Document` em branco e um `DocumentBuilder`.
* Inserir um **group shape** que atua como contêiner.
* Adicionar um **rectangle shape** ao contêiner.
* Salvar o documento no disco.
* Estender o padrão para outros tipos de forma.

Você verá o programa completo e executável e uma breve discussão sobre o propósito de cada etapa.

## Etapa 1: Configurar o projeto e importar namespaces

Crie um novo projeto de console e adicione a referência ao Aspose.Words:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

No `Program.cs` importe os namespaces necessários:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Esses namespaces dão acesso a `Document`, `DocumentBuilder` e às classes relacionadas a formas necessárias para **C# shape insertion**.

## Etapa 2: Inicializar o documento e o DocumentBuilder

A primeira coisa que você faz quando deseja **insert shape using DocumentBuilder** é criar um `Document` em branco e anexar um `DocumentBuilder` a ele. O builder fornece métodos fluentes para adicionar conteúdo, incluindo formas.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Por que isso importa*: `Document` representa todo o arquivo Word na memória. `DocumentBuilder` é a API principal para preencher esse documento. Sem um builder você não pode chamar `InsertShape` ou `InsertGroupShape`.

## Etapa 3: Inserir um group shape para atuar como contêiner

Um **group shape** agrupa múltiplos objetos de desenho para que eles se movam e escalem juntos. Isso é útil para diagramas compostos ou quando você deseja tratar várias formas como uma única unidade.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` retorna um objeto `GroupShape` posicionado na localização atual do cursor. Você pode ajustar seu tamanho, posição ou rotação posteriormente.

## Etapa 4: Inserir um rectangle shape e adicioná‑lo ao grupo

Agora adicionamos um **rectangle shape** — um dos tipos de forma mais comuns. Você pode substituir `ShapeType.RECTANGLE` por qualquer outro `ShapeType` (por exemplo, `ELLIPSE`, `POLYLINE`) para criar gráficos diferentes.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Por que usamos `AppendChild`*: O retângulo é criado na história principal do documento, mas queremos que ele pertença ao grupo. `AppendChild` move o retângulo para a coleção interna do grupo, garantindo que ele herde as transformações do grupo.

Você também pode definir a cor de preenchimento, o estilo da linha ou texto dentro do retângulo:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Essas configurações opcionais ilustram como personalizar a aparência da forma.

## Etapa 5: Salvar o documento

Finalmente, persista o documento no disco. O método `Save` grava automaticamente o arquivo DOCX, incluindo todas as formas agrupadas.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Ao abrir o arquivo gerado no Microsoft Word, você verá um único objeto agrupado contendo um retângulo azul‑claro rotulado como “Demo”.

## Exemplo completo e executável

Abaixo está o programa completo que você pode copiar, colar e executar. Ele inclui todas as etapas acima mais alguns comentários úteis.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### Saída esperada

Executar o programa cria `GroupShape.docx`. Abrir o arquivo mostra:

* Um único **group shape** contendo um **rectangle shape**.
* O retângulo tem 100 pt × 50 pt, preenchimento azul‑claro, borda azul‑escura e o texto “Demo”.
* O grupo pode ser selecionado como um todo e redimensionado ou rotacionado, afetando o retângulo uniformemente.

## Extendendo o padrão

### Adicionando mais formas

Você pode acrescentar formas adicionais (por exemplo, `ShapeType.Ellipse`) ao mesmo `GroupShape`:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Alterando o posicionamento do grupo

Depois de adicionar todas as formas filhas, você pode querer mover o grupo inteiro:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Usando outros tipos de forma

Aspose.Words suporta muitos valores de `ShapeType`, como `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Substitua `ShapeType.Rectangle` por qualquer outro membro do enum para obter diferentes visuais.

## Armadilhas comuns e dicas profissionais

| Problema | Por que acontece | Correção |
|----------|------------------|----------|
| Formas aparecem na página errada | O cursor do builder foi movido antes de inserir o grupo | Chame `builder.MoveToDocumentEnd()` ou defina `builder.CurrentParagraph` antes de `InsertGroupShape`. |
| O grupo não contém a forma | Você chamou `InsertShape` após o grupo, mas esqueceu `AppendChild` | Sempre use `groupShape.AppendChild(shape)` para anexar a forma ao grupo. |
| Arquivo salvo está corrompido | Falta de licença gera marcas d'água de avaliação que truncam o arquivo | Aplique uma licença válida (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Conclusão

Agora você sabe como **insert shape using DocumentBuilder** para criar gráficos agrupados em um documento Word com C#. A solução completa cria um `GroupShape`, adiciona um `Rectangle shape`, personaliza sua aparência e salva o arquivo. A partir daqui você pode experimentar outros tipos de forma, múltiplos grupos ou posicionamento dinâmico para atender às suas necessidades de geração de documentos.

---

*Próximos passos*: Explore transformações de **group shape** (rotação, dimensionamento), incorpore **pictures** dentro de grupos, ou gere diagramas estilo fluxograma combinando várias formas. Tudo isso se baseia nos mesmos fundamentos do **Aspose.Words DocumentBuilder** demonstrados aqui.

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como inserir shape and group multiple shapes using Aspose.Words DocumentBuilder em C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Criar Group Shape em Documento Word Usando Aspose.Words para .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Inserir Conteúdo Usando DocumentBuilder em Aspose.Words para .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}