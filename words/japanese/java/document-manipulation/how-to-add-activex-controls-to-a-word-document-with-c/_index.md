---
category: general
date: 2026-11-28
description: C#でActiveXコントロールを追加する方法を学びましょう—ActiveXコントロールの挿入、コマンドボタンの追加、そして文書をDOCXとして保存します。インタラクティブなWordファイルのためのステップバイステップガイド。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: ja
lastmod: 2026-11-28
og_description: C#でActiveXコントロールを追加する方法—ActiveXコントロールを挿入し、コマンドボタンを追加して文書をDOCXとして保存します。インタラクティブなWordファイルのための完全ガイドをご覧ください。
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: C#でWord文書にActiveXコントロールを追加する方法
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: C#でWord文書にActiveXコントロールを追加する方法
url: /ja/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# で Word 文書に ActiveX コントロールを追加する方法

Microsoft Word ファイルに **how to add activex** を追加する必要がある場合、このガイドでは正確な手順を示します。ActiveX コントロールの挿入方法、コマンドボタンの追加方法、そして最終的に IDE を離れずに **save document as docx** する方法が分かります。

Word 文書にインタラクティブなボタンを追加することは、ユーザーがマクロや外部プロセスをファイルから直接トリガーできるようにしたい場合に一般的な要件です。以下のセクションでは、前提条件、完全なコードリスト、エッジケースの対処法など、必要なすべてをカバーします。

## 前提条件

開始する前に、以下が揃っていることを確認してください。

* .NET 6.0 以降（例は .NET Core と .NET Framework の両方で動作します）
* **Aspose.Words for .NET** のライセンス（評価用の無料トライアルでも可）
* Visual Studio 2022 または任意の C# 対応エディタ
* C# と Word オブジェクトモデルに関する基本的な知識

> **Pro tip:** `dotnet add package Aspose.Words` で Aspose.Words NuGet パッケージをインストールすると、DLL の手動管理を回避できます。

## 手順 1: プロジェクトをセットアップし名前空間をインポート

新しいコンソール アプリケーションを作成し、必要な `using` ディレクティブを追加します。この手順で Word 文書を操作する環境が整います。

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

`Aspose.Words` 名前空間は、**insert activex control** に使用する `Document`、`DocumentBuilder`、`Forms2OleControl` クラスを提供します。

## 手順 2: 空の Word 文書を作成

チュートリアルの最初の実行行は、新しい空の `Document` オブジェクトを作成します。このオブジェクトはメモリ上の `.docx` ファイル全体を表します。

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

新しい `Document` を作成することで、後で追加する ActiveX コントロールに隠れた書式設定が干渉するのを防げます。

## 手順 3: DocumentBuilder を初期化

`DocumentBuilder` は Aspose.Words のフルエント API で、コンテンツの挿入に使用します。初期化すると、先ほど作成したドキュメントにビルダーが紐付けられます。

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

ビルダーがあればカーソル位置の制御や段落の追加、そして最も重要な **add interactive button** 要素の追加が可能になります。

## 手順 4: ActiveX コマンド ボタンを挿入

ここで実際に **add command button** を追加します。これは Word 内にクリック可能なボタンとして表示される ActiveX コントロールです。`InsertForms2OleControl` メソッドは設定可能な `Forms2OleControl` オブジェクトを返します。

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

`Forms2OleControlType.CommandButton` 列挙値は、Aspose.Words に標準的な Windows コマンド ボタンを作成させます。チェックボックスなど別のコントロールが必要な場合は、列挙値を適宜置き換えてください。

### Forms2OleControl を使用する理由

* **Compatibility** – ActiveX コントロールは Windows 上の Microsoft Word で完全にサポートされています。
* **Interactivity** – ユーザーはボタンをクリックしてマクロを実行したり、URL を開いたり、COM オブジェクトを起動したりできます。
* **Portability** – コントロールは `.docx` パッケージ内に格納されるため、ファイルは単一の自己完結型ドキュメントのままです。

## 手順 5: ボタンのキャプションを設定

テキストのないボタンは分かりにくいです。`SetCaption` メソッドでエンドユーザーに表示されるラベルを定義します。

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

サイズ、フォント、マクロ名など他のプロパティも調整できます。デモとしてはキャプション “Click Me” で十分です。

## 手順 6: DOCX ファイルとして保存

最後に **save document as docx** します。`Save` メソッドはメモリ上の表現をディスクに書き込み、ActiveX コントロールをファイルに埋め込みます。

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

`ActiveXExample.docx` には、Microsoft Word（Windows のみ）で動作するインタラクティブなボタンが含まれます。Word で開くとクリック可能な **add interactive button** が表示されます。

> **Note:** 生成されたファイルを macOS や Office Online で開くと、ActiveX コントロールは無効化されます。これらのプラットフォームは ActiveX をサポートしていないためです。

## 完全な実行可能サンプル

すべてのパーツを組み合わせた、コピー＆ペーストで実行できる完全プログラムは以下の通りです。

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### 期待される出力

プログラムを実行すると次のように表示されます。

```
Document created successfully: ActiveXExample.docx
```

`ActiveXExample.docx` を Windows の Microsoft Word で開くと、**Click Me** とラベル付けされたボタンが表示されます。デフォルトではマクロが割り当てられていないためクリックしても何も起きませんが、コントロール自体は完全に機能し、後から VBA マクロに接続できます。

## 典型的なバリエーションとエッジケース

| シナリオ | 対処方法 |
|----------|----------|
| **ボタンにマクロを追加** | コントロール挿入後、Word オブジェクトモデル（`Microsoft.Office.Interop.Word`）を使用して `commandButton.MacroName = "MyMacro"` と設定します（COM インターオプが必要）。 |
| **ボタンサイズを変更** | `commandButton.SetSize(width, height)` を呼び出します。`width` と `height` はポイント単位です。 |
| **他の ActiveX タイプを挿入** | `Forms2OleControlType.CommandButton` を `Forms2OleControlType.CheckBox`、`ComboBox` などに置き換えます。 |
| **非 Windows プラットフォーム向け** | ActiveX は Windows 専用です。クロスプラットフォームのインタラクティブ性が必要な場合は `InsertContentControl` を使用したコンテンツ コントロールを検討してください。 |
| **1 文書に複数ボタン** | 各ボタンごとに手順 3‑5 を繰り返し、必要に応じてビルダーのカーソルを移動させます（例: `builder.Writeln();`）。 |

## 安定した実装のためのプロ・ティップ

* **Dispose オブジェクト** – 大規模アプリケーション内で作業する場合は、`Document` と `DocumentBuilder` を `using` 文で囲み、アンマネージド リソースを速やかに解放します。 |
* **バージョン互換性** – Aspose.Words 24.10 以降は ActiveX 挿入を完全にサポートしています。古いバージョンでは別の API 呼び出しが必要になる場合があります。 |
* **テスト** – セキュリティ設定により ActiveX がデフォルトでブロックされることがあるため、対象となる Word バージョンで必ず生成された DOCX をテストしてください。 |
* **セキュリティ** – 文書を外部に配布する場合は、マクロがある場合は署名し、ファイルに ActiveX コンポーネントが含まれる旨をユーザーに通知してください。 |

## 結論

これで C# を使用して Word 文書に **how to add activex** コントロールを追加する方法が分かりました。チュートリアルでは、ドキュメントの作成、**insert activex control**、**add command button**、ボタンキャプションのカスタマイズ、そして **save document as docx** までを網羅しました。完全な実行可能コードがあれば、社内ツールやレポート、データ入力フォーム向けのインタラクティブな Word ファイルをすぐに構築できます。

### 次のステップ

* VBA マクロをリンクさせて **add interactive button** のイベントを調査する。 |
* コマンド ボタンを **insert activex control** → `Forms2OleControlType.CheckBox` などの他の ActiveX タイプに置き換える。 |
* ActiveX コントロールと **Aspose.Words** のコンテンツ コントロールを組み合わせ、よりリッチなユーザー体験を実現する。 |
* 詳細なカスタマイズについては、Aspose.Words のドキュメント [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) を参照してください。

ぜひコードを試し、独自のワークフローに合わせて調整し、コメントで結果を共有してください！

## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示したテクニックを基にした、密接に関連するトピックを扱っています。各リソースには完全な動作コード例とステップバイステップの解説が含まれており、追加の API 機能を習得したり、代替実装アプローチを探求したりするのに役立ちます。

- [How to add an ActiveX control word in Word with C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [How to add a command button programmatically in a Word document](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Create word document programmatically and add ActiveX button](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}