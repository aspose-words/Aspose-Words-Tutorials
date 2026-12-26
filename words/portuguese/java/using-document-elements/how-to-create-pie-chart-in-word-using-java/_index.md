---
category: general
date: 2026-12-20
description: How to create pie chart in Word using Java. Follow this step‑by‑step
  guide to insert and format a pie chart with Aspose.Words, including slice explosion.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: pt
lastmod: 2026-12-20
og_description: Como criar um gráfico de pizza no Word usando Java. Este tutorial
  orienta você na inserção e formatação de um gráfico de pizza com Aspose.Words, incluindo
  a explosão de uma fatia.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Crie um gráfico de pizza no Word com Java – guia passo a passo
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: Como criar um gráfico de pizza no Word usando Java
url: /pt/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como criar um gráfico de pizza no Word usando Java

Criar um gráfico de pizza no Word usando Java é uma necessidade comum ao gerar relatórios ou dashboards programaticamente. Neste tutorial você aprenderá como inserir um gráfico de pizza em um documento Word com **Aspose.Words for Java**, formatá‑lo e enfatizar uma fatia definindo sua distância de explosão.

Você obterá um arquivo `.docx` que contém um gráfico de pizza totalmente estilizado, pronto para ser aberto no Microsoft Word ou em qualquer visualizador compatível. Nenhuma edição manual é necessária após a execução do código. O guia assume que você tem conhecimentos básicos de Java e uma versão recente do Aspose.Words (24.10 ou posterior) instalada.

## O que você precisará

* Java 17 (ou qualquer JDK suportado)
* Aspose.Words for Java 24.10+ – o método `setExplosion` foi adicionado nesta versão
* Uma IDE ou ferramenta de build (Maven/Gradle) para gerenciar o JAR do Aspose.Words
* Permissão de gravação no diretório de saída onde o arquivo Word será salvo

## Etapa 1: Configurar o Aspose.Words para Java

Adicione a dependência do Aspose.Words ao seu projeto. Se você usa Maven, inclua o seguinte trecho em `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Para Gradle, adicione:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

Depois que a biblioteca estiver no classpath, você pode importar as classes necessárias:

```java
import com.aspose.words.*;
```

> **Dica profissional:** Mantenha o JAR do Aspose.Words no seu classpath em tempo de execução; caso contrário, as classes `DocumentBuilder` e `Chart` não serão encontradas.

## Etapa 2: Criar um documento Word em branco

Um objeto `Document` representa todo o pacote `.docx`. Começar com um documento vazio lhe dá controle total sobre o conteúdo que você adiciona.

```java
// Create a new blank document
Document document = new Document();
```

O construtor `Document` cria uma representação em memória de um arquivo Word. Nenhuma operação de I/O de arquivo ocorre neste ponto, portanto a operação é rápida e segura.

## Etapa 3: Obter um DocumentBuilder para adicionar conteúdo

`DocumentBuilder` é a API principal para inserir texto, tabelas e gráficos. Ele funciona como um cursor que percorre o documento.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

O builder é posicionado automaticamente no início da primeira seção, pronto para o próximo comando de inserção.

## Etapa 4: Inserir um gráfico de pizza com tamanho específico

Aspose.Words fornece o método `insertChart`, que cria um gráfico do `ChartType` solicitado. O método retorna um objeto `Chart` que você pode personalizar ainda mais.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Por que este tamanho?* Uma largura de 400 pt (~5,5 pol) e altura de 300 pt (~4,2 pol) produzem um gráfico que se encaixa confortavelmente em uma página padrão A4 ou Letter sem necessidade de escala adicional.

## Etapa 5: Enfatizar uma fatia definindo sua distância de explosão

A propriedade `Explosion` afasta uma fatia do centro da pizza, chamando a atenção do leitor para esse segmento. Esse recurso foi introduzido no Aspose.Words 24.10, portanto, certifique‑se de estar usando essa versão ou posterior.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Como funciona:* `getSeries()` retorna uma coleção de séries de dados; um gráfico de pizza geralmente tem uma única série. `setExplosion(15)` move a fatia 15 pt para fora, criando um destaque visual.

### Opções adicionais de formatação (opcional)

Você pode personalizar ainda mais o gráfico acessando seus objetos `ChartData` e `ChartTitle`:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

Essas chamadas não são necessárias para o cenário básico de "como criar um gráfico de pizza no Word", mas demonstram a flexibilidade da **API de gráficos de documentos Word**.

## Etapa 6: Salvar o documento contendo o gráfico de pizza formatado

Finalmente, grave o documento no disco. Escolha um local onde seu processo Java possa gravar.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

Ao abrir `PieChart.docx` no Microsoft Word, você verá um gráfico de pizza com a primeira fatia explodida em 15 pts, um título e rótulos de dados se você os adicionou.

## Verificar o resultado

1. Abra o arquivo gerado no Word.  
2. Confirme que o gráfico aparece com o tamanho esperado (≈5,5 × 4,2 polegadas).  
3. Verifique se a primeira fatia está visivelmente separada das demais (efeito de explosão).  
4. Se você adicionou um título ou rótulos de dados, verifique se eles são exibidos corretamente.

Se o gráfico estiver ausente ou a fatia não estiver explodida, verifique novamente se você está usando Aspose.Words 24.10+ e se a chamada `setExplosion` é executada após a criação do gráfico.

## Armadilhas comuns e como evitá‑las

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| `NoSuchMethodError` for `setExplosion` | Usando uma versão mais antiga do Aspose.Words | Atualize para 24.10 ou posterior |
| Chart appears blank | Nenhuma série de dados adicionada ou a série está vazia | Preencha a série com pelo menos um ponto de dados antes de chamar `setExplosion` |
| File not found on save | O diretório de saída não existe ou não tem permissão de gravação | Crie o diretório (`new File("output").mkdirs()`) ou escolha um caminho gravável |
| Chart size is too large for the page | Largura/altura excedem as margens da página | Reduza as dimensões (por exemplo, 350 × 250 pt) ou ajuste as margens da página |

## Exemplo completo e executável



## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como explodir uma fatia de pizza em Java – tutorial de gráfico Aspose.Words](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [Como criar um gráfico de pizza no Word e salvar docx como PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [Como inserir um gráfico de pizza em um documento Word usando Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}