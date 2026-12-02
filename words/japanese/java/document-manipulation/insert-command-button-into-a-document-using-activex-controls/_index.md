---
category: general
date: 2026-12-01
description: ActiveX を使用して文書にコマンドボタンを挿入します。インタラクティブなボタンの追加方法、ボタンテキストの設定、ActiveX コントロールの追加を数ステップで学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: ja
lastmod: 2026-12-01
og_description: ActiveX コントロールを使用してコマンドボタンを挿入します。このガイドでは、インタラクティブなボタンの追加、ボタンテキストの設定、そして
  ActiveX コントロールの迅速な追加方法を示します。
og_image_alt: Diagram of a document with an inserted command button
og_title: ActiveXでコマンドボタンを挿入する – ステップバイステップガイド
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Insert command button into a document with ActiveX. Learn how to add
    interactive button, set button text, and add activex control in a few steps.
  headline: Insert command button into a document using ActiveX controls
  type: TechArticle
tags:
- ActiveX
- OLE
- UI controls
- document automation
title: ActiveX コントロールを使用してドキュメントにコマンドボタンを挿入する
url: /ja/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# ActiveX コントロールを使用してドキュメントにコマンドボタンを挿入する

If you need to **insert command button** into a document, this tutorial shows the complete process. You’ll see how to add an interactive button, set its caption, and embed the ActiveX control with just a few lines of code.

Many developers wonder **how to add button** objects to a Word‑style layout without opening the full UI. By the end of this guide you’ll have a reusable snippet that works with any OLE‑aware builder library, and you’ll understand the pitfalls of sizing, positioning, and caption handling.

## 前提条件

Before you start, make sure you have:

* .NET 6 以降をターゲットとした .NET プロジェクト（コードは .NET Framework 4.8 でも動作します）。  
* `builder.insertForms2OleControl` を公開しているドキュメント構築ライブラリへの参照。  
* C# と OLE/ActiveX の概念に関する基本的な知識。

No additional NuGet packages are required beyond the builder library itself.

## ドキュメントビルダーでコマンドボタンを挿入する

The first step is to call the builder’s `insertForms2OleControl` method. This method creates an OLE control of type **CommandButton** and returns a `Forms2OleControl` instance that you can further configure.

```csharp
using System;
using MyDocBuilder;   // Replace with the actual namespace of your builder library

class Program
{
    static void Main()
    {
        // Create a new document builder (adjust the constructor to your library)
        var builder = new DocumentBuilder();

        // Insert a CommandButton OLE control into the document.
        // Parameters: progId, width (pt), height (pt), left (pt), top (pt)
        Forms2OleControl commandButton = builder.InsertForms2OleControl(
            progId: "CommandButton",   // ProgID of the ActiveX control
            width: 150,                // Width in points
            height: 50,                // Height in points
            left: 200,                 // Left position in points
            top: 100);                 // Top position in points

        // The control is now part of the document; you can manipulate it further.
        Console.WriteLine("Command button inserted successfully.");
    }
}
```

**この動作の理由:**  
`InsertForms2OleControl` はコントロールを OLE オブジェクトとして登録し、ホストドキュメントはそれを他の埋め込み要素と同様に扱います。このメソッドは `Caption`、`Enabled`、イベントフックなどのプロパティを公開する強く型付けされたラッパー（`Forms2OleControl`）を返します。

## レイアウトにインタラクティブボタンを追加する

After the control exists in the document, you may want to make it visually distinct or attach additional UI behavior. The builder typically provides methods to set properties directly on the returned object.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**プロのコツ:** 異なる画面 DPI 設定を持つユーザーにドキュメントを配布する場合は、ピクセル値ではなくポイント単位（上記参照）を使用してください。これにより、ボタンがデバイス間で正しくスケーリングされます。

## ボタンテキスト（キャプション）を設定する

One of the most common requirements is to **set button text** so users know what the control does. The `Caption` property controls the visible label on the CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

If you later need to change the caption based on runtime conditions, simply assign a new string to `Caption`. The change is persisted in the OLE stream, so the document reflects the new text the next time it opens.

## ActiveX コントロールの追加 – 最終的な考慮事項

When you **add activex control** objects, keep the following in mind:

| 考慮事項                | 推奨事項                                            |
|--------------------------|---------------------------------------------------|
| セキュリティ設定          | ホストアプリケーションが ActiveX コントロールを信頼するようにしてください。 |
| 互換性                    | サポート対象とする最も古い Office バージョンでテストしてください。 |
| イベント処理              | 多くのビルダーは挿入後に VBA または .NET のイベントをバインドできます。 |
| シリアライズ              | データ損失を防ぐため、各変更後にドキュメントを保存してください。 |

Below is a compact version that combines all steps into a single method you can reuse throughout your project:

```csharp
public static Forms2OleControl InsertCommandButton(
    DocumentBuilder builder,
    double left = 200,
    double top = 100,
    double width = 150,
    double height = 50,
    string caption = "Click Me")
{
    // Insert the ActiveX CommandButton
    var btn = builder.InsertForms2OleControl(
        progId: "CommandButton",
        width: width,
        height: height,
        left: left,
        top: top);

    // Configure basic properties
    btn.Enabled = true;
    btn.Caption = caption;
    btn.ToolTip = $"Button at ({left},{top})";

    return btn;
}
```

**How to add button** をヘルパーで使用する方法:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

Running the program creates a document that contains a fully functional CommandButton ready for user interaction.

## 期待される出力

When you open the generated document in a compatible host (e.g., Microsoft Word), you should see:

* 左端から 200 pt、上端から 100 pt の位置に配置された長方形のボタン。  
* ボタンのサイズは 150 pt × 50 pt です。  
* ラベルは **Click Me**（または指定したキャプション）と表示されます。  

Clicking the button will trigger its default action (usually a macro placeholder) unless you attach custom event code.

## よくある落とし穴と回避方法

| 症状                              | 原因                              | 対策 |
|-----------------------------------|-----------------------------------|------|
| ボタンが空白の箱として表示される   | ホストアプリケーションが ActiveX をブロックしている | セキュリティ設定を調整するか、コントロールに署名してください。 |
| キャプションが表示されない         | プロパティが間違っている（`Text` と `Caption` の違い） | CommandButton コントロールでは `Caption` を使用してください。 |
| ボタンがずれている                 | ピクセル単位とポイント単位を混在させている | ポイント単位に統一してください。ビルダーはポイントを期待しています。 |

## 次のステップ

* **Add interactive button** のアクションとして、コントロールを VBA マクロまたは .NET イベントハンドラにリンクします。  
* 同じ `InsertForms2OleControl` パターンを使用して、他の ActiveX コントロール（例: `CheckBox`、`ComboBox`）を探索します。  
* 複数ページにわたって **add interactive button** が必要な場合は、上記のようにユーティリティクラスに挿入ロジックをカプセル化してください。

---

### 結論

これで、ドキュメントに **insert command button** を挿入し、**add interactive button** 機能を追加し、**set button text** を設定し、シンプルな C# スニペットを使用して **add activex control** を正しく行う方法が分かりました。さまざまなサイズ、キャプション、イベントバインディングを試して、ボタンをアプリケーションのワークフローに合わせて調整してください。

コーディングを楽しんでください。また、コメントであなたのバリエーションをぜひ共有してください！

## 次に学ぶべきことは？

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to Insert ActiveX Button in Word – Set Button Caption](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [How to set button position in a Word document with Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Create a blank Word document and add an ActiveX button (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}