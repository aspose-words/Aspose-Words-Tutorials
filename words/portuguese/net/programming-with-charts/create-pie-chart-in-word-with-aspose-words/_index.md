---
category: general
date: 2026-11-28
description: Aprenda como criar um gráfico de pizza no Word usando Aspose.Words, adicionar
  linhas de ligação ao gráfico e personalizar totalmente um gráfico em um documento
  do Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: pt
lastmod: 2026-11-28
og_description: Crie rapidamente um gráfico de pizza no Word com Aspose.Words. Este
  guia mostra como adicionar linhas de ligação ao gráfico e personalizar o resultado
  em um documento do Word.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Criar gráfico de pizza no Word com Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  headline: Create pie chart in Word with Aspose.Words
  type: TechArticle
- description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  name: Create pie chart in Word with Aspose.Words
  steps:
  - name: – Create a new blank document
    text: First, instantiate a `Document` object and a `DocumentBuilder`. The builder
      gives you a fluent API for inserting content.
  - name: – Insert the pie chart into the Word document
    text: Aspose.Words provides `InsertChart` which creates a chart of the requested
      type and size. Here we ask for a **Pie** chart that is 400 × 300 points.
  - name: – Access the chart’s data series
    text: A pie chart contains a single data series by default. You retrieve it through
      the `Series` collection, which allows you to modify slice behavior and label
      options.
  - name: – Customize the series – explode slices and add leader lines
    text: 'Now we apply three common customizations:'
  - name: – Save the document containing the chart
    text: Finally, write the document to disk. The file can be opened in Microsoft
      Word, Google Docs, or any compatible viewer.
  - name: Add data to the pie series
    text: 'By default the chart contains placeholder data. Replace it with real values:'
  - name: Change chart size dynamically
    text: 'If the document layout requires a different size, adjust the dimensions
      when you call `InsertChart`:'
  - name: Use a doughnut chart instead of a pie
    text: 'Switch the chart type and keep the same series customizations:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Chart
- Word automation
title: Criar gráfico de pizza no Word com Aspose.Words
url: /pt/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Criar gráfico de pizza no Word com Aspose.Words

Se você precisa **create pie chart in Word**, este guia mostra os passos exatos para gerar um gráfico com aparência profissional diretamente de C#. Você também aprenderá como **add leader lines to chart**, o que melhora a legibilidade dos rótulos, e verá como incorporar o gráfico dentro de um documento Word.

Gerar um gráfico em um arquivo Word muitas vezes parece um processo de múltiplas etapas, mas o Aspose.Words abstrai a complexidade. Ao final deste tutorial, você será capaz de **create chart in Word document** programaticamente, personalizar sua aparência e salvar o resultado como um arquivo .docx pronto para distribuição.

## Pré-requisitos

* .NET 6.0 (ou posterior) instalado – o Aspose.Words suporta .NET Standard 2.0 e superior.
* Uma cópia licenciada do **Aspose.Words for .NET** (a versão de avaliação gratuita funciona para experimentação).
* Uma IDE como o Visual Studio 2022 ou o Visual Studio Code.

Nenhum pacote NuGet adicional é necessário além de `Aspose.Words`.

## Como criar gráfico de pizza no Word

O fluxo de trabalho principal consiste em quatro etapas lógicas: criar um documento, inserir um gráfico de pizza, formatar a série e salvar o arquivo. Cada etapa é explicada abaixo.

### Etapa 1 – Criar um novo documento em branco

Primeiro, instancie um objeto `Document` e um `DocumentBuilder`. O builder fornece uma API fluente para inserção de conteúdo.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Por que isso importa*: O `Document` representa o contêiner que conterá o gráfico, enquanto o `DocumentBuilder` rastreia o ponto de inserção. Começar com um documento limpo garante que o gráfico apareça na primeira página.

### Etapa 2 – Inserir o gráfico de pizza no documento Word

O Aspose.Words fornece `InsertChart` que cria um gráfico do tipo e tamanho solicitados. Aqui pedimos um gráfico **Pie** com 400 × 300 pontos.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Por que isso importa*: `InsertChart` adiciona automaticamente um novo parágrafo, coloca o gráfico dentro dele e retorna um objeto `Chart` que você pode personalizar ainda mais. O gráfico agora faz parte da camada de desenho do documento Word.

### Etapa 3 – Acessar a série de dados do gráfico

Um gráfico de pizza contém uma única série de dados por padrão. Você a recupera através da coleção `Series`, que permite modificar o comportamento das fatias e as opções de rótulo.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Por que isso importa*: O objeto `ChartSeries` expõe propriedades que controlam aspectos visuais como explosão de fatias, tamanho do buraco do donut e linhas de líder. Ajustar essas propriedades adapta o gráfico ao seu estilo de relatório.

### Etapa 4 – Personalizar a série – explodir fatias e adicionar linhas de líder

Agora aplicamos três personalizações comuns:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Por que isso importa*:  

* **Exploding slices** chama a atenção para cada segmento, o que é útil em apresentações.  
* **DoughnutHoleSize** só tem relevância para gráficos de donut, mas a propriedade é mantida por completude.  
* **ShowLeaderLines** (a etapa **add leader lines to chart**) torna as linhas de rótulo visíveis, evitando sobreposição quando os rótulos das fatias são longos.

### Etapa 5 – Salvar o documento contendo o gráfico

Finalmente, grave o documento no disco. O arquivo pode ser aberto no Microsoft Word, Google Docs ou qualquer visualizador compatível.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

Ao abrir `PieChart.docx`, você verá um gráfico de pizza com fatias explosas e linhas de líder claras conectando cada rótulo à sua fatia.

## Criar gráfico no documento Word – cenários alternativos

Abaixo estão algumas variações que você pode encontrar ao **create chart in Word document** para diferentes necessidades de negócios.

### Adicionar dados à série de pizza

Por padrão, o gráfico contém dados de espaço reservado. Substitua-os por valores reais:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Alterar o tamanho do gráfico dinamicamente

Se o layout do documento exigir um tamanho diferente, ajuste as dimensões ao chamar `InsertChart`:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Usar um gráfico de donut em vez de pizza

Altere o tipo de gráfico e mantenha as mesmas personalizações de série:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Embora o foco principal deste tutorial seja **create pie chart in Word**, o mesmo padrão funciona para outros tipos de gráficos suportados pelo Aspose.Words.

## Resultado esperado

Executar o programa completo produz um arquivo `PieChart.docx`. Abrir o arquivo mostra:

* Uma única página contendo um gráfico de pizza centralizado.
* Cada fatia explodida para fora em 15 %.
* Linhas de líder desenhadas de cada rótulo de dados até sua fatia.
* Nenhum buraco de donut (porque o tipo de gráfico é Pie).

O resultado visual corresponde aos padrões típicos de relatórios empresariais e pode ser copiado, redimensionado ou estilizado ainda mais dentro do Word.

## Código-fonte completo

Abaixo está o exemplo completo, pronto‑para‑executar, que incorpora todas as etapas descritas acima.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

class Program
{
    static void Main()
    {
        // 1️⃣ Create a new blank document and a DocumentBuilder
        Document document = new Document();
        DocumentBuilder builder = new DocumentBuilder(document);

        // 2️⃣ Insert a Pie chart with the desired size
        Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);

        // 3️⃣ Access the first series of the chart (the data series)
        ChartSeries pieSeries = pieChart.Series[0];

        // 4️⃣ Apply formatting to the series
        pieSeries.PieSliceExplosion = 15;   // explode each slice by 15 %
        pieSeries.DoughnutHoleSize = 30;    // ignored for Pie, kept for completeness
        pieSeries.ShowLeaderLines = true;   // **add leader lines to chart**

        // Optional: replace placeholder data with real values
        pieSeries.DataLabelCollection.ShowCategoryName = true;
        pieSeries.DataLabelCollection.ShowValue = true;
        pieSeries.Clear();
        pieSeries.Add(40, "Apples");
        pieSeries.Add(30, "Bananas");
        pieSeries.Add(30, "Cherries");

        // 5️⃣ Save the document containing the chart
        document.Save("PieChart.docx");
    }
}
```

> **Dica:** Se você encontrar uma exceção de licença, certifique‑se de aplicar sua licença Aspose.Words antes de criar o objeto `Document`:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Conclusão

Agora você sabe como **create pie chart in Word** programaticamente com Aspose.Words, como **add leader lines to chart**, e como incorporar o resultado em um documento Word. A mesma abordagem permite que você **create chart in Word document** para outros tipos de gráficos, ajuste os dados e refine as propriedades visuais.

A partir daqui você pode explorar:

* Adicionar títulos e

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [How to create pie chart in a Word document with Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Create pie chart Word document with Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [How to add a pie chart to a Word document using Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}