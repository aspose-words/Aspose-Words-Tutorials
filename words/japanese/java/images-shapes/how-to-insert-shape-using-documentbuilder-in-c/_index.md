---
category: general
date: 2026-11-28
description: C# の DocumentBuilder を使用してシェイプを挿入し、DOCX ファイル内でグループ化されたシェイプを作成します。完全なコード付きのステップバイステップ
  Aspose.Words ガイドに従ってください。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: ja
lastmod: 2026-11-28
og_description: C# の DocumentBuilder を使用して DOCX ファイル内にグループ化された矩形シェイプを挿入します。完全なコード、各ステップの重要性、拡張方法を学びましょう。
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: C# の DocumentBuilder を使用した図形の挿入 – 完全ガイド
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
title: C# の DocumentBuilder を使用してシェイプを挿入する方法
url: /ja/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# DocumentBuilder を使用したシェイプの挿入方法（C#）

.docx ファイルに **DocumentBuilder を使用してシェイプを挿入** したい場合、本チュートリアルでは Aspose.Words for .NET を使った具体的な手順を示します。契約書、レポート、カスタム図表の生成に関わらず、グループシェイプの作成、矩形の追加、結果の保存を数行の C# コードで実現できます。

**DocumentBuilder**、**GroupShape**、個々の **Rectangle shape** オブジェクト間の関係を理解すれば、シェイプ操作はシンプルになります。本ガイドの最後までに、再利用可能なコードスニペットを手に入れ、各呼び出しが必要な理由を把握し、他のシェイプタイプにも応用できるようになります。

## Prerequisites

開始する前に、以下が揃っていることを確認してください。

* .NET 6.0（またはそれ以降）がインストール済み
* 有効な Aspose.Words for .NET ライセンス、または一時的な評価ライセンス
* C# と Visual Studio（またはお好みの IDE）に関する基本的な知識

`Aspose.Words` 以外に追加の NuGet パッケージは必要ありません。

## What the tutorial covers

* 空の `Document` と `DocumentBuilder` の作成
* コンテナとして機能する **グループシェイプ** の挿入
* コンテナに **矩形シェイプ** を追加
* ドキュメントをディスクに保存
* パターンを他のシェイプタイプへ拡張する方法

完全に実行可能なプログラムと、各ステップの目的に関する簡潔な解説を示します。

## Step 1: Set up the project and import namespaces

新しいコンソールプロジェクトを作成し、Aspose.Words への参照を追加します。

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

`Program.cs` で必要な名前空間をインポートします。

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

これらの名前空間により、**C# シェイプ挿入** に必要な `Document`、`DocumentBuilder`、シェイプ関連クラスへアクセスできます。

## Step 2: Initialize the document and DocumentBuilder

**DocumentBuilder を使用してシェイプを挿入** する最初のステップは、空の `Document` を作成し、そこに `DocumentBuilder` を紐付けることです。ビルダーはコンテンツ（シェイプを含む）を追加するためのフルエント API を提供します。

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Why this matters*: `Document` はメモリ上の Word ファイル全体を表します。`DocumentBuilder` はそのドキュメントに内容を投入する主要 API です。ビルダーがなければ `InsertShape` や `InsertGroupShape` を呼び出すことはできません。

## Step 3: Insert a group shape to act as a container

**グループシェイプ** は複数の描画オブジェクトをまとめて、同時に移動・拡大縮小できるようにします。複合図や、複数シェイプを 1 つの単位として扱いたい場合に便利です。

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` は現在のカーソル位置に配置された `GroupShape` オブジェクトを返します。後からサイズ、位置、回転を調整できます。

## Step 4: Insert a rectangle shape and add it to the group

次に、最も一般的なシェイプのひとつである **矩形シェイプ** を追加します。`ShapeType.RECTANGLE` を `ShapeType.ELLIPSE` や `ShapeType.POLYLINE` などに置き換えれば、別の図形を作成できます。

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Why we use `AppendChild`*: 矩形はドキュメントのメインストーリーに作成されますが、グループに所属させる必要があります。`AppendChild` によって矩形がグループの内部コレクションに移動し、グループの変換（サイズ変更や回転）を継承します。

矩形の塗りつぶし色や線スタイル、テキストを設定することも可能です。

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

これらのオプション設定は、シェイプの外観をカスタマイズする方法を示しています。

## Step 5: Save the document

最後に、ドキュメントをディスクに保存します。`Save` メソッドは DOCX ファイルを書き出し、グループ化されたシェイプもすべて含めます。

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

生成されたファイルを Microsoft Word で開くと、淡い青色の矩形に「Demo」というラベルが付いた単一のグループオブジェクトが表示されます。

## Full, runnable example

以下に、上記手順をすべて含んだ完全なプログラムを示します。コピーして貼り付け、実行できます。コメントもいくつか入れています。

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

### Expected output

プログラムを実行すると `GroupShape.docx` が作成されます。ファイルを開くと次のようになります。

* 1 つの **グループシェイプ** があり、その中に **矩形シェイプ** が 1 つ含まれる
* 矩形は 100 pt × 50 pt、淡い青で塗りつぶされ、濃い青の枠線とテキスト「Demo」が設定されている
* グループ全体を選択してサイズ変更や回転が可能で、矩形は一括して変形される

## Extending the pattern

### Adding more shapes

同じ `GroupShape` に追加のシェイプ（例: `ShapeType.Ellipse`）を付加できます。

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Changing group positioning

すべての子シェイプを追加した後、グループ全体を移動したい場合があります。

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Using other shape types

Aspose.Words は `ShapeType.Line`、`ShapeType.Arrow`、`ShapeType.Picture` など多数の `ShapeType` をサポートしています。`ShapeType.Rectangle` を別の列挙メンバーに置き換えるだけで、異なるビジュアルを得られます。

## Common pitfalls and pro tips

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| Shapes appear on the wrong page | ビルダーのカーソルがグループ挿入前に移動している | `builder.MoveToDocumentEnd()` を呼び出すか、`InsertGroupShape` 前に `builder.CurrentParagraph` を設定する |
| Group does not contain the shape | `InsertShape` 後に `AppendChild` を忘れている | 常に `groupShape.AppendChild(shape)` を使用してシェイプをグループに紐付ける |
| Saved file is corrupted | ライセンス未設定により評価版の透かしがファイルを切り詰める | 有効なライセンスを適用する（`License license = new License(); license.SetLicense("Aspose.Words.lic");`） |

## Conclusion

これで **DocumentBuilder を使用したシェイプの挿入** 方法をマスターし、C# で Word 文書にグループ化されたグラフィックを作成できるようになりました。`GroupShape` を作成し、`Rectangle shape` を追加、外観をカスタマイズし、ファイルを保存する一連の流れが完了です。ここからは、他のシェイプタイプや複数のグループ、動的な位置指定などを試して、ドキュメント生成のニーズに合わせて応用してください。

---

*Next steps*: **グループシェイプ** の変換（回転、拡大縮小）を探求したり、グループ内に **画像** を埋め込んだり、複数シェイプを組み合わせてフローチャート風図を生成したりできます。すべては本稿で示した **Aspose.Words DocumentBuilder** の基本に基づいています。

## What Should You Learn Next?

以下のチュートリアルは、本ガイドで扱ったテクニックを踏まえてさらに深く学べる内容です。各リソースには完全なコード例とステップバイステップの解説が含まれています。

- [C# で Aspose.Words DocumentBuilder を使用してシェイプを挿入し、複数シェイプをグループ化する方法](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Aspose.Words for .NET を使用した Word 文書へのグループシェイプ作成](/words/english/net/working-with-shapes/add-group-shape/)
- [Aspose.Words for .NET の DocumentBuilder を使用したコンテンツ挿入](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}