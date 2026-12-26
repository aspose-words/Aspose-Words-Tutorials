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
language: ja
lastmod: 2026-12-20
og_description: Java を使用して Word で円グラフを作成する方法。このチュートリアルでは、Aspose.Words を使って円グラフを挿入および書式設定する手順を解説し、スライスを分離（エクスプロード）する方法も含めています。
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: JavaでWordに円グラフを作成する – ステップバイステップガイド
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
title: Java を使用して Word で円グラフを作成する方法
url: /ja/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java を使用して Word に円グラフを作成する方法

Java を使用して Word に円グラフを作成することは、レポートやダッシュボードをプログラムで生成する際の一般的な要件です。このチュートリアルでは、**Aspose.Words for Java** を使って Word 文書に円グラフを挿入し、書式設定を行い、スライスの爆発距離を設定して強調表示する方法を学びます。

最終的に、完全にスタイルが適用された円グラフを含む `.docx` ファイルが生成され、Microsoft Word や互換ビューアで開くことができます。コード実行後に手動で編集する必要はありません。本ガイドは、基本的な Java の知識と、Aspose.Words（24.10 以降）の最新バージョンがインストールされていることを前提としています。

## 必要なもの

* Java 17（またはサポートされている JDK）
* Aspose.Words for Java 24.10+ – `setExplosion` メソッドはこのリリースで追加されました
* IDE またはビルドツール（Maven/Gradle）で Aspose.Words JAR を管理
* Word ファイルを保存する出力ディレクトリへの書き込み権限

## 手順 1: Aspose.Words for Java のセットアップ

プロジェクトに Aspose.Words の依存関係を追加します。Maven を使用する場合は、`pom.xml` に以下のスニペットを含めてください。

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Gradle を使用する場合は、次のように追加します。

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

ライブラリがクラスパスに追加されたら、必要なクラスをインポートできます。

```java
import com.aspose.words.*;
```

> **プロのコツ:** 実行時に Aspose.Words JAR をクラスパスに保持してください。そうしないと `DocumentBuilder` や `Chart` クラスが見つからなくなります。

## 手順 2: 空の Word 文書を作成

`Document` オブジェクトは、`.docx` パッケージ全体を表します。空の文書から開始することで、追加するコンテンツを完全にコントロールできます。

```java
// Create a new blank document
Document document = new Document();
```

`Document` コンストラクタは、Word ファイルのメモリ内表現を作成します。この時点ではファイル I/O は発生せず、操作は高速かつ安全です。

## 手順 3: コンテンツ追加用の DocumentBuilder を取得

`DocumentBuilder` は、テキスト、テーブル、チャートを挿入するための主要 API です。文書内を歩くカーソルのように機能します。

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

ビルダーは自動的に最初のセクションの先頭に配置され、次の挿入コマンドの準備が整います。

## 手順 4: 特定のサイズで円グラフを挿入

Aspose.Words の `insertChart` メソッドを使用すると、指定した `ChartType` のチャートが作成されます。このメソッドは、さらにカスタマイズできる `Chart` オブジェクトを返します。

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*なぜこのサイズか？* 幅 400 pt（約 5.5 インチ）・高さ 300 pt（約 4.2 インチ）は、標準的な A4 または Letter 用紙に余分なスケーリングなしで快適に収まります。

## 手順 5: スライスの爆発距離を設定して強調

`Explosion` プロパティは、円グラフのスライスを中心から離すことで、読者の視線をそのセグメントに引き付けます。この機能は Aspose.Words 24.10 で導入されたため、該当バージョン以降を使用してください。

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*動作概要:* `getSeries()` はデータ系列のコレクションを返します。円グラフは通常 1 系列です。`setExplosion(15)` はスライスを 15 pt 外側へ移動させ、視覚的にハイライトします。

### 追加の書式設定オプション（任意）

`ChartData` や `ChartTitle` オブジェクトにアクセスして、チャートをさらにカスタマイズできます。

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

これらの呼び出しは「Word で円グラフを作成する」基本シナリオには必須ではありませんが、**Word 文書チャート API** の柔軟性を示す例です。

## 手順 6: 書式設定済み円グラフを含む文書を保存

最後に、文書をディスクに書き出します。Java プロセスが書き込み可能な場所を選んでください。

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

`PieChart.docx` を Microsoft Word で開くと、最初のスライスが 15 pt 爆発した円グラフと、タイトルやデータ ラベル（追加した場合）が表示されます。

## 結果の検証

1. 生成されたファイルを Word で開く  
2. チャートが期待通りのサイズ（≈5.5 × 4.2 インチ）で表示されていることを確認  
3. 最初のスライスが他と明確に分離している（爆発効果）ことを確認  
4. タイトルやデータ ラベルを追加した場合、正しく表示されているか検証  

チャートが表示されない、またはスライスが爆発していない場合は、Aspose.Words 24.10+ を使用しているか、`setExplosion` 呼び出しがチャート作成後に実行されているかを再確認してください。

## よくある落とし穴と回避策

| 問題 | 発生原因 | 対策 |
|------|----------|------|
| `setExplosion` の `NoSuchMethodError` | 古い Aspose.Words バージョンを使用 | 24.10 以降にアップグレード |
| チャートが空白になる | データ系列が追加されていない、または空 | `setExplosion` を呼び出す前に少なくとも 1 つのデータポイントを系列に設定 |
| 保存時にファイルが見つからない | 出力ディレクトリが存在しない、または書き込み権限がない | `new File("output").mkdirs()` でディレクトリ作成、または書き込み可能なパスを指定 |
| チャートサイズがページに対して大きすぎる | 幅/高さがページ余白を超えている | サイズを縮小（例: 350 × 250 pt）するか、ページ余白を調整 |

## 完全な実行可能サンプル



## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを扱っています。各リソースには、ステップバイステップの解説と完全なコード例が含まれており、追加の API 機能を習得したり、独自プロジェクトで代替実装アプローチを探求したりするのに役立ちます。

- [How to explode pie slice in Java – Aspose.Words chart tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [How to create pie chart in Word and save docx as PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [How to insert a pie chart into a Word document using Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}