---
category: general
date: 2026-12-01
description: C#でカスタムシェイプ（Word）を使用して矩形シェイプを挿入し、複数のシェイプをグループ化し、Word文書内のシェイプを非表示にする方法を学びます。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: ja
lastmod: 2026-12-01
og_description: C# の Custom Shapes Word を使用すると、矩形シェイプを挿入したり、複数のシェイプをグループ化したり、数行のコードで
  Word シェイプを非表示にしたりできます。
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: C#でWordのカスタムシェイプ – 挿入、グループ化、非表示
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
title: C#でカスタムシェイプのWordを操作する方法
url: /ja/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C#でカスタムシェイプ（Word）を扱う方法

.custom shapes word を .docx ファイルで扱う必要がある場合、このガイドでは全工程を示します。Aspose.Words for .NET を使用して、矩形シェイプの挿入、複数シェイプのグループ化、Word シェイプの非表示方法を学べます。

Word ドキュメント内でシェイプを作成・管理する作業は、別個の UI 操作のように感じられることがありますが、プログラムで制御すれば繰り返し可能で自動化された結果が得られます。このチュートリアルでは、プロジェクトのセットアップから完全に実行可能なサンプルまで、必要なすべてをカバーします。

## 前提条件

* .NET 6.0 SDK 以降がインストールされていること  
* Visual Studio 2022（または .NET をサポートする任意の IDE）  
* Aspose.Words for .NET のライセンス（無料トライアルでもテストは可能）  

`Aspose.Words` NuGet パッケージへの参照も必要です：

```bash
dotnet add package Aspose.Words
```

## C#でWordにカスタムシェイプを作成する

最初のステップは、新しい `Document` オブジェクトと `DocumentBuilder` を作成することです。ビルダーは、ドキュメント内の任意の場所にシェイプを配置するためのメソッドを提供します。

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

`Document` クラスは .docx ファイル全体を表し、`DocumentBuilder` はカーソルのように機能して段落、テーブル、シェイプの追加を可能にします。

## 矩形シェイプを挿入する

**insert rectangle shape** を実演するには、`InsertShape` に `ShapeType.Rectangle` を渡して呼び出します。このメソッドはシェイプの種類と幅・高さ（ポイント単位、1 pt = 1/72 inch）を受け取ります。

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

これで矩形は現在のページに配置されます。必要に応じて `Left` と `Top` プロパティを調整すれば、後から位置を変更できます。

## 楕円シェイプを挿入する（オプション）

矩形に対する一般的な仲間が楕円です。楕円の追加も同じパターンで行います。

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

両方のシェイプは独立したオブジェクトであり、個別に操作できます。

## 複数シェイプをグループ化する

複数のシェイプを 1 つの単位として扱いたいときは、`GroupShape` を作成して **how to group shapes** を行います。グループはコンテナとして機能し、グループ全体に適用した変形はすべての子シェイプに反映されます。

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

この時点で矩形と楕円は **group multiple shapes** されました。グループ全体を回転、サイズ変更、移動することができます。

## Wordシェイプを非表示にする

シェイプをドキュメント構造内に残したまま、読者には見えないようにしたい場合があります。`Hidden` プロパティを使用して **hide word shape** を実装します。

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

`Hidden` が `true` のとき、シェイプはレンダリングされたドキュメントに表示されませんが、XML には残ります。これはメタデータや後でプログラムから表示させるプレースホルダーを格納するのに便利です。

## グループ化されたシェイプを含むドキュメントを保存する

最後に、ドキュメントを書き出します。ファイルには非表示のグループが含まれ、Microsoft Word で「非表示テキストの表示」（ファイル → オプション → 表示）を切り替えることで確認できます。

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

プログラムを実行すると、出力フォルダーに `GroupedShapes.docx` が作成されます。ファイルを開くと、グループが非表示のためシェイプは見えませんが、XML には矩形と楕円の参照が残っています。

![カスタムシェイプ（Word）例](https://example.com/images/custom-shapes-word.png "カスタムシェイプ（Word）例")

*スクリーンショットは非表示グループを示しています（非表示テキストを有効にしたときだけ表示されます）。*

## 一般的なバリエーションとエッジケース

### 2つ以上のシェイプを追加する

任意の数のシェイプを `GroupShape` に追加できます。新しいシェイプごとに `groupShape.AppendChild` を呼び出してください。各子シェイプは同じ `DocumentBuilder` インスタンスで作成する必要があることに注意してください。そうしないと `ArgumentException` がスローされます。

### 保存後に可視性を変更する

後で非表示シェイプを表示したい場合は、ドキュメントを読み込み、グループを特定し、`Hidden = false` に設定します。

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### テキストに対するシェイプの位置指定

デフォルトでは、挿入されたシェイプはビルダーが位置している段落にアンカーされます。特定のページや余白に固定したい場合は、`RelativeHorizontalPosition` と `RelativeVerticalPosition` プロパティを調整してください。

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### 古いWordバージョンとの互換性

Aspose.Words は最新の Open XML 形式で書き出すため、Word 2007 以降で読み取れます。Word 2003 互換が必要な場合は、`.docx` の代わりに `.doc` として保存してください。シェイプ API は同じです。

## 実践的なヒント

* **Pro tip:** テキストのレイアウトに影響させずにシェイプをテキスト上に浮かせたい場合は、`Shape.WrapType = WrapType.None` を設定します。  
* **Watch out for:** すでに同じシェイプインスタンスを含むグループにシェイプを追加しようとすると `InvalidOperationException` がスローされます。必ず新しいシェイプを作成してから追加してください。  
* **Performance note:** 多数のシェイプをグループ化すると、各シェイプのジオメトリが個別に保存されるためファイルサイズが増加します。ビジュアル的な合成だけが必要な場合は、グループ化せずに複雑なパスを持つ単一シェイプを描画することを検討してください。

## 完全なソースリスト

以下は完全に実行可能なプログラムです。新しいコンソールプロジェクトにコピーし、NuGet パッケージを復元して実行してください。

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

プログラムを実行すると `GroupedShapes.docx` が生成されます。Word でファイルを開くと、非表示テキストが表示されていない限りシェイプは見えません。これにより **hide word shape** が期待通りに機能したことが確認できます。

## 結論

これで C# で **custom shapes word** を使用して矩形シェイプを挿入し、**group multiple shapes** を行い、必要に応じて **hide word shape** できるようになりました。完全なサンプルは、動的ダイアグラムや後からデータを埋め込むプレースホルダー、インタラクティブなテンプレートなど、より複雑なドキュメント生成シナリオに適用できる実用的なワークフローを示しています。

**次のステップ**

* `ShapeType.Polygon` や `ShapeType.Line` など、他のシェイプタイプを調査する。  
* グループ化されたシェイプとコンテンツコントロールを組み合わせて再利用可能なテンプレートを作成する。  
* シェイプのプロパティを保持したまま PDF へエクスポートする方法を学ぶ。

コードを自由に試し、サイズを調整したりシェイプ内部にテキストを追加したりしてください。カスタムシェイプ（Word）をマスターすれば、プレーンテキストを超える高度な Word 自動化の扉が開きます。Happy coding!

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックをカバーしています。各リソースには、完全な動作コード例とステップバイステップの解説が含まれており、追加の API 機能を習得したり、プロジェクトで代替実装アプローチを探求したりするのに役立ちます。

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create rectangle shape and group multiple shapes in C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [How to group shapes in Word using C# and Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}