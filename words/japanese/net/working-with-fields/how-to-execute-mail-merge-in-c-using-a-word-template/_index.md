---
category: general
date: 2026-12-20
description: C#でメールマージを素早く実行 – Wordテンプレートを読み込み、データで埋め、数分でマージを自動化する方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: ja
lastmod: 2026-12-20
og_description: C#でメールマージを実行し、Wordテンプレートを読み込み、データで埋め、マージを自動化します。完全で実行可能なソリューションのステップバイステップガイドに従ってください。
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Execute mail merge in C# – load, fill, and automate a Word template
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  headline: How to execute mail merge in C# using a Word template
  type: TechArticle
- description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  name: How to execute mail merge in C# using a Word template
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 or later |
      Provides modern language features and long‑term support. | | Aspose.Words for
      .NET (NuGet `Aspose.Words`) | Supplies the `Document` class and mail‑merge functionality.
      | | A Word template (`template.docx`) containing merge field'
  - name: – Load the Word template
    text: '```csharp using Aspose.Words; using System.IO;'
  - name: – Create and populate a `DataTable`
    text: '```csharp using System.Data;'
  - name: – Execute the mail‑merge
    text: '```csharp // Step 3: Perform the mail merge using the prepared DataTable
      doc.MailMerge.Execute(dataTable); ```'
  - name: – Save the merged result
    text: '```csharp // Step 4: Save the merged document to a new file string outputPath
      = Path.Combine(AppContext.BaseDirectory, "merged.docx"); doc.Save(outputPath);
      ```'
  - name: – Verify the operation
    text: '```csharp Console.WriteLine($"Merged document saved to: {outputPath}");
      ```'
  type: HowTo
tags:
- C#
- Aspose.Words
- Document Automation
title: How to execute mail merge in C# using a Word template
url: /ja/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# で Word テンプレートを使用してメールマージを実行する方法

.NET アプリケーションで **メールマージを実行** する必要がある場合、このガイドでは **Word テンプレートをロード** し、`DataTable` で埋め、数行のコードだけで **word merge を自動化** する方法を示します。パーソナライズされた手紙、請求書、証明書を生成する場合でも、ここで示すパターンはあらゆる **mail merge word document** に適用できます。

チュートリアルの最後には、テンプレートからマージされた `.docx` ファイルを作成する、完全で実行可能なプログラムが完成します。必要条件は、最新の .NET SDK と Aspose.Words for .NET ライブラリだけです。

## 学習できること

* 安全に **word template** ファイルを **ロード** する方法。  
* `DataTable` を使用して **word template** のフィールドを **埋める** 方法。  
* 組み込みの `Document.MailMerge` API を使用して **mail merge を実行** する方法。  
* バッチ処理やスケジュールジョブ向けに **word merge を自動化** する方法。  
* 欠落フィールドや大規模データセットなどのエッジケースを処理するためのヒント。

### 前提条件

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 or later | 最新の言語機能と長期サポートを提供します。 |
| Aspose.Words for .NET (NuGet `Aspose.Words`) | `Document` クラスとメールマージ機能を提供します。 |
| A Word template (`template.docx`) containing merge fields like `«FirstName»` and `«LastName»` | **mail merge word document** のソースです。 |
| Basic C# knowledge | コードの流れを理解するために必要です。 |

> **Pro tip:** テンプレートをプロジェクト内のフォルダーに置き、*Copy to Output Directory* プロパティを *Copy always* に設定してください。これにより、Visual Studio 内でも公開後でもパスが正しく機能します。

## Aspose.Words を使用したメールマージの実行

このソリューションの核心は、以下のコードスニペットに対応する 5 ステップのフローです。各ステップを説明し、続いて完全な実行可能プログラムを示します。

### ステップ 1 – Word テンプレートのロード

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Why this matters*: テンプレートをロードすると、**mail merge word document** を表すインメモリの `Document` オブジェクトが作成されます。ファイルが見つからない場合、Aspose.Words は `FileNotFoundException` をスローするため、`Path.Combine` と `AppContext.BaseDirectory` を使用すると信頼できるパスが確保できます。

### ステップ 2 – `DataTable` の作成とデータ投入

```csharp
using System.Data;

// Step 2: Build a DataTable that matches the merge fields
DataTable dataTable = new DataTable();
dataTable.Columns.Add("FirstName");
dataTable.Columns.Add("LastName");

// Add rows – each row becomes one merged document instance
dataTable.Rows.Add("John", "Doe");
dataTable.Rows.Add("Jane", "Smith");
```

*Why this matters*: `DataTable` は **fill word template** 操作のデータソースとして機能します。列名はテンプレート内のマージフィールド名と完全に一致する必要があり、そうでない場合は出力でフィールドが変更されません。

### ステップ 3 – メールマージの実行

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

**メールマージを実行** すると、Aspose.Words は各 `DataRow` を反復処理し、対応するマージフィールドを置換し、結果を `doc` に書き戻します。テンプレートに存在しない列名がある場合、メソッドは `ArgumentException` をスローし、ミスマッチを早期に検出できます。

### ステップ 4 – マージ結果の保存

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

ドキュメントを保存すると、**automate word merge** の出力がディスクに書き込まれます。結果のファイルは、すべての行が順番にマージされた 1 つの連続したドキュメントになります。行ごとに別々のファイルが必要な場合は、行をループし、各イテレーションでテンプレートをクローンできます（下記「Advanced scenario」セクション参照）。

### ステップ 5 – 操作の検証

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

コンソールメッセージはマージが成功したことを確認し、ファイルの場所を示します。

## Word テンプレートのロード – ベストプラクティス

* **Absolute vs. relative paths** – 信頼性のあるデプロイのために `Path.Combine(AppContext.BaseDirectory, "template.docx")` を使用してください。  
* **Encoding** – テンプレートは有効な Open XML `.docx` である必要があります。バイナリの `.doc` ファイルもサポートされていますが、変換が必要になる場合があります。  
* **Read‑only protection** – テンプレートが読み取り専用でも Aspose.Words はロードできますが、出力パスが書き込み可能な場所を指すようにしてください。

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## 動的データで Word テンプレートを埋める

単純な `DataTable` だけでなく、プレーンな CLR オブジェクトのコレクションを提供することもできます。Aspose.Words はプロパティ名を自動的にマージフィールドにマッピングします。

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }
}

// Example usage
var people = new List<Person>
{
    new Person { FirstName = "Alice", LastName = "Brown" },
    new Person { FirstName = "Bob",   LastName = "White" }
};

Document doc = new Document(templatePath);
doc.MailMerge.Execute(people);
doc.Save(Path.Combine(AppContext.BaseDirectory, "merged_people.docx"));
```

データが Entity Framework などの ORM から取得される場合、このアプローチの方が自然に感じられます。

## バッチジョブ向けに word merge を自動化

毎晩数千通のパーソナライズされた手紙を生成する必要がある場合、マージロジックをバックグラウンドサービスまたはスケジュールされた Azure Function にラップします。重要なポイントは次のとおりです。

* **Reuse the template** – テンプレートは一度ロードし、各イテレーションでクローンして繰り返し I/O を回避します。  
* **Stream the output** – 結果をメールやクラウドストレージに直接送信する場合は、`MemoryStream` を使用してディスク I/O を回避します。  
* **Handle missing fields** – 未知のフィールドをそのまま残すには `doc.MailMerge.UseNonMergeFields = true` を設定するか、後で修正できるようにログに記録します。

```csharp
foreach (var person in people)
{
    // Clone the original template to keep it pristine
    Document clone = (Document)doc.Clone();

    // Execute the merge for a single record
    clone.MailMerge.Execute(new[] { person });

    // Write to a memory stream instead of a file
    using var stream = new MemoryStream();
    clone.Save(stream, SaveFormat.Docx);
    // Send `stream` to an email service or upload to Azure Blob Storage
}
```

## 完全な実行可能サンプル

以下のコードを新しい `.NET 6` コンソールプロジェクトにコピーし、`Aspose.Words` NuGet パッケージを追加し、プロジェクトルートに `template.docx` ファイルを配置してください。

```csharp
using System;
using System.Data;
using System.IO;
using Aspose.Words;

namespace MailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // Step 1: Load the Word template that contains merge fields
            // -----------------------------------------------------------------
            string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
            Document doc = new Document(templatePath);

            // -----------------------------------------------------------------
            // Step 2: Build the data source (DataTable) for the merge fields
            // -----------------------------------------------------------------
            DataTable dataTable = new DataTable();
            dataTable.Columns.Add("FirstName");
            dataTable.Columns.Add("LastName");
            dataTable.Rows.Add("John", "Doe");
            dataTable.Rows.Add("Jane", "Smith");

            // -----------------------------------------------------------------
            // Step 3: Execute the mail‑merge – this is where we *execute mail merge*
            // -----------------------------------------------------------------
            doc.MailMerge.Execute(dataTable);

            // -----------------------------------------------------------------
            // Step 4: Save the merged document – the result of the *automate word merge* step
            // -----------------------------------------------------------------
            string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
            doc.Save(outputPath);

            // -----------------------------------------------------------------
            // Step 5: Verify the operation
            // -----------------------------------------------------------------
            Console.WriteLine($"Merged document saved to: {outputPath}");
        }
    }
}
```

**Expected output**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

`merged.docx` を開くと、**John Doe** 用と **Jane Smith** 用の 2 通の手紙が表示され、マージフィールドがそれぞれ置換されています。

## よくある質問とエッジケースの対処

| Question | Answer |
|----------|--------|
| *テンプレートにマージフィールドが欠落している場合はどうなりますか？* | `doc.MailMerge.Execute` は `ArgumentException` をスローします。まず列名を検証するか、`doc.MailMerge.UseNonMergeFields = true` を設定して欠落フィールドを無視してください。 |
| *画像やリッチコンテンツをマージできますか？* | はい。`doc.MailMerge.FieldMergingCallback` を実装し、コールバック内で `DocumentBuilder.InsertImage` を呼び出します。 |
| *行ごとに別々のファイルを生成するにはどうすればよいですか？* | `DataTable.Rows` をループし、各行ごとに元の `Document` をクローンして、単一行のマージを実行し、ユニークなファイル名で `Save` を呼び出します。 |
| *マージはスレッドセーフですか？* | `Document` クラスは **スレッドセーフではありません**。スレッドごとに別々の `Document` インスタンスを作成するか、ロックでマージを保護してください。 |

## 結論

これで、Word テンプレートをロードし、データで埋め、**mail merge を実行** し、単一ドキュメントとバッチシナリオの両方で **word merge を自動化** する方法が分かりました。ここからは、画像用のカスタムコールバックを試したり、出力をクラウドサービスへストリームしたり、ロジックをバックグラウンドワーカーに統合して大規模なドキュメント生成に活用したりできます。コーディングを楽しんでください！

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを扱っています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得し、プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [C# でメールマージと DOCX から PDF への変換 – 完全 Aspose ガイド](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Word 文書でマージフィールドへ移動](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [メールマージでドキュメントを挿入](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}