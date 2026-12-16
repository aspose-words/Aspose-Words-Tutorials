---
category: general
date: 2026-11-28
description: C# を使用して Word 文書に ActiveX コマンドボタンを挿入する方法を学びます。コマンドボタンを追加し、ボタンのキャプションを設定し、Aspose.Words
  でインタラクティブなボタンを生成します。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: ja
lastmod: 2026-11-28
og_description: C# を使用して Word 文書に ActiveX コマンドボタンを挿入する方法。ステップバイステップのガイドに従ってボタンを追加し、キャプションを設定し、インタラクティブなボタンを生成します。
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Word文書にActiveXボタンを挿入する方法（C#） – 完全ガイド
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: Word文書にActiveXボタンを挿入する方法（C#）
url: /ja/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Word ドキュメントに ActiveX ボタンを挿入する方法 (C#)

Word ファイルに **ActiveX を挿入する方法** を知りたい場合は、このガイドで Aspose.Words for .NET を使用した正確な手順を示します。**コマンドボタンを追加し**、**ボタンのキャプションを設定**、そしてドキュメントを開いたときに機能する **インタラクティブなボタンを生成** します。

Word ドキュメントにインタラクティブなボタンを作成することは、フォームやテンプレート、またはエンドユーザーがマクロや外部アクションをトリガーしなければならないシナリオで便利です。以下のセクションでは、プロジェクトのセットアップから最終的な *.docx* ファイルのテストまで、すべての詳細を順を追って説明します。

## 前提条件

開始する前に、以下がインストールされていることを確認してください。

- .NET 6.0 SDK 以降がインストールされていること  
- Visual Studio 2022（または C# をサポートする任意の IDE）  
- 有効な Aspose.Words for .NET ライセンス（評価用に無料トライアルも使用可能）  
- C# と Word ドキュメントの概念に関する基本的な知識  

**Aspose.Words** 以外に追加の NuGet パッケージは必要ありません。

## ステップ 1: プロジェクトに Aspose.Words を設定する

1. 新しいコンソールプロジェクトを作成します:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Aspose.Words パッケージを追加します:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. 生成された `Program.cs` ファイルを開きます。簡潔にするため、すべてのコードをここに記述します。

> **プロのコツ:** 有料ライセンスをお持ちの場合は、`Main` の先頭で `License license = new License(); license.SetLicense("Aspose.Words.lic");` を呼び出して、評価版の透かしを回避してください。

## ステップ 2: 新しい空白ドキュメントを作成する

**ActiveX を挿入する方法** の最初のステップは、操作対象となる `Document` オブジェクトを用意することです。

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` はカーソル位置の設定、テキストや画像の挿入、そして本ガイドで重要になる ActiveX コントロールの挿入を行います。

## ステップ 3: コマンドボタンを追加する（「add command button」ステップ）

ActiveX コントロールは `InsertForms2OleControl` メソッドを通じて挿入します。ここではページ上の特定位置に **コマンドボタン** を配置します。

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

`OleControlType.CommandButton` 列挙値により、Aspose.Words は Word で開いたときにクリックイベントを発生させるボタンを作成します。

## ステップ 4: ボタンのキャプションを設定する（「set button caption」ステップ）

ラベルのないボタンは分かりにくいです。`Caption` プロパティを使用して、ユーザーに表示されるテキストを定義します。

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

`ForeColor`、`BackColor`、`Font` などの他の視覚プロパティも調整できます。これらは `Forms2OleControl` クラスの一部で、標準的な WinForms コントロールと同様に動作します。

## ステップ 5: ボタンを含むドキュメントを保存する

ボタンの設定が完了したら、ドキュメントをディスクに保存します。

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

`CommandButton.docx` を Microsoft Word で開くと、**Click Me!** と表示されたクリック可能なボタンが見えるはずです。マクロのセキュリティが許可されていれば、ボタンをクリックするとデフォルトの Action が発生します（後で VBA マクロにバインド可能）。

## ステップ 6: インタラクティブなボタンを生成 – 結果のテスト

ボタンが実際にインタラクティブであることを確認する手順:

1. 保存したファイルを Microsoft Word で開く。  
2. **Design Mode** がオフの場合、通常のクリック可能ボタンが表示されます。  
3. **Design Mode**（開発タブ → デザインモード）に切り替えて、プロパティの編集やマクロの割り当てを行う。

> **なぜ機能するか:** ActiveX コントロールは *.docx* パッケージ内の OLE オブジェクトとして保存されます。Word は OLE データを解釈し、実行時にコントロールを描画するため、ライブなインタラクティブ UI 要素が得られます。

## ActiveX 挿入を学習する際の一般的な落とし穴

| 症状 | 原因 | 対策 |
|------|------|------|
| ボタンが Word に表示されない | 四角形の座標がページ余白の外にある | `builder.PageSetup` でページサイズを取得し、矩形を余白内に収める |
| キャプションが空 | `Caption` プロパティをドキュメント保存後に設定した | `doc.Save` を呼び出す **前に** 必ず `Caption` を設定する |
| 開くとセキュリティ警告が表示される | Word のマクロ/ActiveX セキュリティ設定 | ユーザーにドキュメントの場所で ActiveX を有効にするよう指示するか、デジタル署名を付与する |
| コントロールが歪んで見える | 幅・高さの比率が不正確 | `RectangleF` の値を調整し、適切なアスペクト比（例: 120 × 30 ポイント）を保つ |

## 完全なソースコード – 1 ファイルで Word ドキュメントにボタンを作成

以下は **ActiveX を挿入する方法**、**コマンドボタンを追加**、**ボタンのキャプションを設定**、そして **インタラクティブなボタンを生成** するフル実装例です。`Program.cs` として保存し、`dotnet run` を実行してください。

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**期待される出力:** プログラム実行後、コンソールにファイルパスが表示されます。生成された `CommandButton.docx` を開くと、ページ左端・上端から 100 pt の位置に **Click Me!** とラベル付けされたボタンが表示されます。

## ソリューションの拡張 – 次のステップ

ActiveX 挿入方法と **Word ドキュメントにボタンを作成** のサンプルが動作したので、以下を検討できます:

- ボタンに **VBA マクロを割り当てる**（Word のマクロエディタで `commandButton.OnClick = "MyMacro"`）  
- `CheckBox`、`ComboBox`、`TextBox` など **他の ActiveX コントロールを追加**（`OleControlType` 列挙値を変更）  
- **ボタンのスタイリング**  

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示したテクニックを基にした関連トピックを扱っています。各リソースには完全なコード例とステップバイステップの解説が含まれており、API の追加機能を習得したり、独自プロジェクトで代替実装を試したりするのに役立ちます。

- [Aspose.Words を使用した Word ドキュメントへの ActiveX ボタンの追加方法](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [ActiveX ボタン付き Word ドキュメントの作成 – C# ガイド](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}