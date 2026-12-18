---
category: general
date: 2026-12-01
description: Aspose.Words C# を使用して Word で図形をグループ化する方法を学びましょう。このステップバイステップガイドでは、図形の作成、グループ化、ドキュメントの保存について説明します。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: ja
lastmod: 2026-12-01
og_description: Aspose.Words C# を使用して Word で図形をグループ化する方法。チュートリアルに従って、長方形や円を作成し、プログラムでグループ化します。
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Aspose.WordsでWordの図形をグループ化する方法 – 完全なC#ガイド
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
title: Aspose.Words C# を使用して Word で図形をグループ化する方法
url: /ja/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Words C# を使用した Word での図形のグループ化方法

レポートやチラシ、あるいは自動生成ドキュメントで **Word の図形をグループ化する方法** が必要な場合、本ガイドはすぐに実行できるソリューションを提供します。Aspose.Words C# API を使用すれば、矩形、楕円、またはカスタム描画を任意の組み合わせで作成し、単一のグループ図形にまとめて、1 つのユニットとして扱うことができます。

図形をグループ化すると、位置合わせやサイズ変更、まとめての書式設定が簡単になります。これは、Word の UI で複数のオブジェクトを手動で選択したときと同じ動作です。以下のセクションでは、手順をすべて解説し、各呼び出しが何故重要かを説明し、完全に実行可能なコードを示します。

また、**Aspose.Words の図形グループ化**機能が **C# Word shape API** とどのように統合されるか、**InsertGroupShape メソッド** の使い方、ネストされたグループや異なるドキュメント形式といったエッジケースに対する考慮点も紹介します。

## 前提条件

開始する前に、以下を確認してください。

* .NET 6.0（またはそれ以降） – Aspose.Words は .NET Standard 2.0+ をサポートしています。  
* 有効な Aspose.Words ライセンス（または無料評価キー） – ウォーターマークを回避するために必要です。  
* Visual Studio 2022（または任意の C# IDE） – サンプルのビルドと実行に使用します。  
* C# の基本構文と Word オブジェクトモデルに関する基礎知識。

`Aspose.Words` 以外に追加の NuGet パッケージは必要ありません。

## 手順 1: プロジェクトの作成と名前空間のインポート

新しいコンソールプロジェクトを作成し、Aspose.Words パッケージを追加します。

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

次に `Program.cs` を開き、必要な `using` ディレクティブを追加します。

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

これらの名前空間は、**C# Word shape API** を公開し、図形の作成・配置・グループ化を可能にします。

## 手順 2: 空白ドキュメントと DocumentBuilder の作成

`Document` は Word ファイルを表し、`DocumentBuilder` はコンテンツ挿入用のフルエントインターフェイスを提供します。

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*重要ポイント*: ビルダーは挿入位置を追跡するため、追加した図形はカーソルが現在ある場所に配置されます。

## 手順 3: 個々の図形を定義する

### 3.1 矩形図形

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

### 3.2 円（楕円）図形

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

*重要ポイント*: `Left` を設定すると、円は矩形の原点に対して相対的に配置され、グループ化した際の重なり具合が決まります。

## 手順 4: 図形をグループ化する

Aspose.Words は `InsertGroupShape` メソッドを提供しており、`Shape` オブジェクトの配列を受け取り、これらを含む新しい親 `Shape` を返します。

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### グループの動作概要

* グループ内のすべての子図形は、Word でグループをドラッグすると一緒に移動します。  
* グループのサイズ変更は、各子図形を比例的にスケーリングします。  
* 後で個別に制御したい場合は、`group.GetChildNodes(NodeType.Shape, true)` で子図形にアクセスできます。

## 手順 5: ドキュメントの保存

最後にドキュメントをディスクに書き出します。サポートされている任意の形式（`.docx`, `.pdf`, `.html` など）を選択できます。ここでは Word 文書として保存します。

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

`GroupShapeExample.docx` を Microsoft Word で開くと、矩形に円が部分的に重なった状態が、単一のグループとしてロックされていることが確認できます。

## 完全な実行可能サンプル

以下は、ライセンス設定（必要な場合）を除き、コピー＆ペーストだけで動作する完全プログラムです。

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

### 期待される出力

プログラム実行時に次のような確認メッセージがコンソールに表示されます。

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

生成された `.docx` を開くと、説明通りにグループ化された図形が表示されます。

## よくある質問とエッジケースの対処

| 質問 | 回答 |
|----------|--------|
| **2 つ以上の図形をグループ化できますか？** | はい。任意の数の `Shape` オブジェクトを `InsertGroupShape` に渡すだけです。 |
| **ネストされたグループが必要な場合は？** | まずグループを作成し、そのグループを図形として扱い、別の `InsertGroupShape` 呼び出しに渡します。 |
| **古い Word バージョン（例: Word 2003）でもグループは機能しますか？** | Aspose.Words は Office Open XML スキーマでグループを保存します。これは Word 2007 以降でサポートされています。レガシー `.doc` ファイルの場合は、まず新しい形式に変換する必要があります。 |
| **プログラムでグループを解除する方法は？** | `group.GetChildNodes(NodeType.Shape, true)` を列挙し、各子図形をドキュメントに再挿入した後、グループ図形自体を削除します。 |
| **多数のグループがあるとパフォーマンスに影響しますか？** | グループ化自体は軽量です。数千の図形を扱う場合のみレイアウトの簡素化を検討すべきです。 |

## 安定した図形グループ化のためのプロティップ

* 子図形それぞれに **WrapType** を設定し、グループ化後のテキスト折り返し動作を制御します。  
* **RelativeHorizontalPosition** と **RelativeVerticalPosition** を使用して、ページ余白や段組に対してグループを相対配置できます。  
* 背景色が不要な場合は、グループに対して透明な塗りつぶし（`FillColor = System.Drawing.Color.Transparent`）を適用します。  
* **ライセンスは早めに設定**: `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` をドキュメント作成前に呼び出し、評価版のウォーターマークを回避します。

## 結論

本チュートリアルでは、Aspose.Words C# ライブラリを使用して **Word の図形をグループ化する方法** を学びました。個々の図形作成、配置、**InsertGroupShape メソッド** の使用、そして保存までを網羅しました。提供したコードを活用すれば、複雑な図表の自動生成やブランドテンプレートの作成、関連グラフィックを一括管理した動的レポートの生成が可能になります。

次は、**グループ化された図形へのテキスト追加**、**アニメーション効果の適用**、または **グループ化されたドキュメントの PDF へのエクスポート** など、同じ **Aspose.Words shape grouping** API で実現できる関連トピックを探求してください。

Happy coding, and feel free to experiment with different shapes, colors, and group hierarchies to fit your document automation needs!

## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示した手法を基にした、密接に関連するトピックをカバーしています。各リソースには、ステップバイステップの解説と完全なコード例が含まれており、API の追加機能習得や代替実装アプローチの探求に役立ちます。

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}