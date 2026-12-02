---
category: general
date: 2026-12-01
description: Aprenda a agrupar formas no Word com Aspose.Words C#. Este guia passo
  a passo aborda a criação de formas, o agrupamento e a gravação do documento.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: pt
lastmod: 2026-12-01
og_description: Como agrupar formas no Word usando Aspose.Words C#. Siga este tutorial
  para criar retângulos, círculos e agrupá‑los programaticamente.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Como agrupar formas no Word com Aspose.Words – guia completo em C#
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Como agrupar formas no Word usando Aspose.Words C#
url: /pt/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como agrupar formas no Word usando Aspose.Words C#

Se você precisa **como agrupar formas no Word** para um relatório, folheto ou documento automatizado, este guia fornece uma solução pronta‑para‑executar. Usando a API Aspose.Words C# você pode criar qualquer combinação de retângulos, elipses ou desenhos personalizados e então agrupá‑los em uma única forma de grupo que se comporta como uma unidade.

Agrupar formas simplifica o posicionamento, redimensionamento e a aplicação de formatação coletiva — exatamente o que você esperaria ao selecionar manualmente vários objetos na interface do Word. Nas seções a seguir, percorreremos cada passo, explicaremos por que cada chamada é importante e mostraremos o código completo e executável.

Você também verá como o recurso **agrupamento de formas do Aspose.Words** se integra com a **API de formas do Word em C#**, como usar o **método InsertGroupShape** e o que considerar para casos de borda, como grupos aninhados ou diferentes formatos de documento.

## Pré-requisitos

* .NET 6.0 (ou posterior) instalado – Aspose.Words suporta .NET Standard 2.0+.
* Uma licença válida do Aspose.Words (ou uma chave de avaliação gratuita) para evitar marcas d’água.
* Visual Studio 2022 (ou qualquer IDE C#) para compilar e executar o exemplo.
* Familiaridade básica com a sintaxe C# e o modelo de objetos do Word.

Nenhum pacote NuGet adicional é necessário além de `Aspose.Words`.

## Etapa 1: Configurar o projeto e importar namespaces

Crie um novo projeto de console e adicione o pacote Aspose.Words:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Em seguida, abra `Program.cs` e adicione as diretivas `using` necessárias:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Esses namespaces expõem a **API de formas do Word em C#** que permite criar, posicionar e agrupar formas.

## Etapa 2: Criar um documento em branco e um DocumentBuilder

Um `Document` representa o arquivo Word, enquanto um `DocumentBuilder` fornece uma interface fluente para inserir conteúdo.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Por que isso importa*: O builder rastreia o ponto de inserção, de modo que qualquer forma que você adicionar aparecerá onde o cursor está no momento.

## Etapa 3: Definir as formas individuais

### 3.1 Forma retângulo

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 Forma círculo (elipse)

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*Por que isso importa*: Definir `Left` posiciona o círculo em relação à origem do retângulo, o que determina como as duas formas se sobrepõem quando são agrupadas.

## Etapa 4: Agrupar as formas juntas

Aspose.Words fornece o método `InsertGroupShape`, que aceita um array de objetos `Shape` e retorna uma nova `Shape` pai que os contém.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### O que o grupo faz

* Todas as formas filhas se movem juntas ao arrastar o grupo no Word.  
* Redimensionar o grupo escala proporcionalmente cada filho.  
* Você ainda pode acessar membros individuais via `group.GetChildNodes(NodeType.Shape, true)` caso precise de controle mais granular posteriormente.

## Etapa 5: Salvar o documento

Por fim, grave o documento no disco. Você pode escolher qualquer formato suportado (`.docx`, `.pdf`, `.html`, etc.). Aqui salvamos como documento Word:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

Ao abrir `GroupShapeExample.docx` no Microsoft Word, você verá um retângulo com um círculo parcialmente sobreposto, ambos bloqueados dentro de um único grupo.

## Exemplo completo e executável

Abaixo está o programa completo que você pode copiar, colar e executar sem modificações (exceto a licença, se houver).

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### Saída esperada

Executar o programa imprime uma linha de confirmação semelhante a:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

Abrir o `.docx` gerado mostra as formas agrupadas exatamente como descrito.

## Perguntas comuns e tratamento de casos de borda

| Pergunta | Resposta |
|----------|----------|
| **Posso agrupar mais de duas formas?** | Sim. Passe qualquer número de objetos `Shape` para `InsertGroupShape`. |
| **E se eu precisar de grupos aninhados?** | Crie um grupo, trate esse grupo como uma forma e passe‑o para outra chamada `InsertGroupShape`. |
| **O grupo funcionará em versões antigas do Word (ex.: Word 2003)?** | Aspose.Words salva o grupo usando o esquema Office Open XML, que é suportado pelo Word 2007+. Para arquivos legados `.doc`, você deve primeiro converter o documento para o formato mais recente. |
| **Como desagrupar programaticamente?** | Itere sobre `group.GetChildNodes(NodeType.Shape, true)` e insira cada filho de volta no documento, então remova a forma de grupo. |
| **Existe impacto de desempenho com muitos grupos?** | Agrupar em si é barato; preocupações de desempenho surgem apenas ao lidar com milhares de formas, caso em que você deve considerar simplificar o layout. |

## Dicas profissionais para agrupamento robusto de formas

* **Defina `WrapType`** em cada forma filha se precisar de comportamento específico de quebra de texto após o agrupamento.  
* **Use `RelativeHorizontalPosition`** e `RelativeVerticalPosition` para tornar o grupo responsivo às margens da página ou colunas.  
* **Aplique um preenchimento transparente** (`FillColor = System.Drawing.Color.Transparent`) ao grupo se não quiser que nenhuma cor de fundo interfira no conteúdo subjacente.  
* **Licencie cedo**: Chame `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` antes de criar qualquer documento para evitar marcas d’água de avaliação.

## Conclusão

Neste tutorial você aprendeu **como agrupar formas no Word** usando a biblioteca Aspose.Words C#. Cobriram a criação de formas individuais, o posicionamento delas, o uso do **método InsertGroupShape** e a gravação do resultado. Com o código fornecido, você pode agora automatizar a criação de diagramas complexos, gerar modelos de marca ou construir relatórios dinâmicos que mantêm gráficos relacionados juntos.

Em seguida, explore tópicos relacionados como **adicionar texto a uma forma agrupada**, **aplicar efeitos de animação** ou **exportar o documento agrupado para PDF** — tudo realizável com a mesma **API de agrupamento de formas do Aspose.Words**.

Boa codificação, e sinta‑se à vontade para experimentar diferentes formas, cores e hierarquias de grupos para atender às suas necessidades de automação de documentos!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Criar Forma de Grupo em Documento Word Usando Aspose.Words para .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Como inserir forma e agrupar várias formas usando Aspose.Words DocumentBuilder em C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Agrupar Formas no Word com Aspose.Words – Guia Completo em C#](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}