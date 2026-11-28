---
category: general
date: 2026-11-28
description: Aspose.Words を使用して Word で円グラフを作成し、リーダーラインを追加し、Word 文書内のグラフを完全にカスタマイズする方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: ja
lastmod: 2026-11-28
og_description: Aspose.Words を使用して Word で簡単に円グラフを作成します。このガイドでは、チャートにリーダーラインを追加し、Word
  文書内で結果をカスタマイズする方法を示します。
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Aspose.WordsでWordに円グラフを作成する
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
title: Aspose.Words を使用して Word に円グラフを作成する
url: /ja/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Words を使用して Word に円グラフを作成する

Wordで**create pie chart in Word**が必要な場合、このガイドでは C# から直接プロフェッショナルな外観のチャートを生成する正確な手順を示します。また、**add leader lines to chart**の方法も学び、ラベルの可読性を向上させ、チャートを Word 文書に埋め込む方法も確認できます。

Word ファイル内でチャートを生成するのは多くの手順が必要に思えることがありますが、Aspose.Words がその複雑さを抽象化します。このチュートリアルの最後までに、プログラムで **create chart in Word document** を作成し、外観をカスタマイズし、配布用に .docx ファイルとして保存できるようになります。

## 前提条件

* .NET 6.0（またはそれ以降）がインストールされていること – Aspose.Words は .NET Standard 2.0 以上をサポートします。
* **Aspose.Words for .NET** のライセンス版（無料トライアルでも実験は可能）。
* Visual Studio 2022 や Visual Studio Code などの IDE。

`Aspose.Words` 以外に追加の NuGet パッケージは必要ありません。

## Word で円グラフを作成する方法

基本的なワークフローは 4 つの論理的なステップで構成されます：ドキュメントの作成、円グラフの挿入、シリーズの書式設定、ファイルの保存です。各ステップは以下で説明します。

### ステップ 1 – 新しい空白ドキュメントを作成する

まず、`Document` オブジェクトと `DocumentBuilder` をインスタンス化します。ビルダーはコンテンツ挿入のためのフルエント API を提供します。

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Why this matters*: `Document` はチャートを保持するコンテナを表し、`DocumentBuilder` は挿入位置を追跡します。クリーンなドキュメントから開始することで、チャートが最初のページに表示されることが保証されます。

### ステップ 2 – Word 文書に円グラフを挿入する

Aspose.Words の `InsertChart` は、指定されたタイプとサイズのチャートを作成します。ここでは 400 × 300 ポイントの **Pie** チャートを要求しています。

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Why this matters*: `InsertChart` は自動的に新しい段落を追加し、その中にチャートを配置し、さらにカスタマイズ可能な `Chart` オブジェクトを返します。これにより、チャートは Word 文書の描画レイヤーの一部となります。

### ステップ 3 – チャートのデータシリーズにアクセスする

円グラフはデフォルトで単一のデータシリーズを持ちます。`Series` コレクションを介して取得でき、スライスの動作やラベルオプションを変更できます。

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Why this matters*: `ChartSeries` オブジェクトは、スライスの爆発（explosion）、ドーナツホールのサイズ、リーダーラインなどの視覚的側面を制御するプロパティを公開します。これらのプロパティを調整することで、レポートのスタイルに合わせてチャートをカスタマイズできます。

### ステップ 4 – シリーズをカスタマイズ – スライスを爆発させ、リーダーラインを追加する

ここでは、一般的なカスタマイズを 3 つ適用します。

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Why this matters*:  

* **Exploding slices** は各セグメントに注意を引き付け、プレゼンテーションで有用です。  
* **DoughnutHoleSize** はドーナツチャートでのみ意味がありますが、完全性のためにプロパティは保持されています。  
* **ShowLeaderLines**（**add leader lines to chart** のステップ）はラベルラインを表示し、スライスラベルが長い場合の重なりを防ぎます。

### ステップ 5 – チャートを含む文書を保存する

最後に、文書をディスクに書き込みます。このファイルは Microsoft Word、Google Docs、または任意の互換ビューアで開くことができます。

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

`PieChart.docx` を開くと、スライスが爆発し、各ラベルとスライスを結ぶ明確なリーダーラインが付いた円グラフが表示されます。

## Word 文書でチャートを作成する – 代替シナリオ

以下は、さまざまなビジネスニーズに対して **create chart in Word document** を行う際に遭遇する可能性のあるいくつかのバリエーションです。

### ピーシリーズにデータを追加する

デフォルトではチャートはプレースホルダー データを含んでいます。実際の値に置き換えます：

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### チャートサイズを動的に変更する

文書のレイアウトで別のサイズが必要な場合、`InsertChart` 呼び出し時に寸法を調整します：

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### 円グラフの代わりにドーナツチャートを使用する

チャートタイプを切り替え、同じシリーズのカスタマイズを保持します：

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

このチュートリアルの主な焦点は **create pie chart in Word** ですが、同じパターンは Aspose.Words がサポートする他のチャートタイプでも機能します。

## 期待される出力

完全なプログラムを実行すると `PieChart.docx` ファイルが生成されます。ファイルを開くと以下が表示されます：

- 中央に配置された円グラフを含む 1 ページ。
- 各スライスが外側へ 15 % 爆発しています。
- 各データラベルからスライスへリーダーラインが描画されています。
- ドーナツホールはありません（チャートタイプが Pie のため）。

このビジュアル結果は一般的なビジネスレポートの標準に合致しており、Word 内でコピー、サイズ変更、さらなるスタイル設定が可能です。

## 完全なソースコード

以下は、上記で説明したすべてのステップを組み込んだ、完全に実行可能なサンプルです。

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

> **Tip:** ライセンス例外が発生した場合は、`Document` オブジェクトを作成する前に Aspose.Words のライセンスを適用してください：

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## 結論

これで、Aspose.Words を使用してプログラムで **create pie chart in Word** を作成し、**add leader lines to chart** を追加し、結果を Word 文書に埋め込む方法が分かりました。同じアプローチにより、他のチャートタイプ向けに **create chart in Word document** を作成し、データを調整し、視覚プロパティを微調整できます。

ここからは以下を検討できます：

* タイトルの追加と

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを取り上げています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得し、独自プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [How to create pie chart in a Word document with Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Create pie chart Word document with Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [How to add a pie chart to a Word document using Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}