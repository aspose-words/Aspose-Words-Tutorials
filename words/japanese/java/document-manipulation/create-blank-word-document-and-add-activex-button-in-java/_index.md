---
category: general
date: 2026-12-20
description: Create blank Word document in Java with Aspose.Words and learn how to
  insert an ActiveX command button, set button dimensions, and save the file.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: ja
lastmod: 2026-12-20
og_description: Aspose.Words を使用して Java で空白の Word 文書を作成し、ActiveX コマンドボタンを挿入してサイズを設定し、結果を保存します。
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Javaで空白のWord文書を作成し、ActiveXボタンを追加する
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create blank Word document in Java with Aspose.Words and learn how
    to insert an ActiveX command button, set button dimensions, and save the file.
  headline: Create blank Word document and add ActiveX button in Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- ActiveX
- Word automation
title: Create blank Word document and add ActiveX button in Java
url: /ja/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Javaで空白のWord文書を作成し、ActiveXボタンを追加する

Javaで **空白のWord文書** を作成したい場合は、このガイドで Aspose.Words を使用した手順をご紹介します。また、 **ActiveXボタンの挿入方法**、サイズの設定方法、最終ファイルの保存方法も学べます。手順は最新の JDK と無料の Aspose.Words for Java 試用版で動作します。

プログラムで Word ファイルを作成すれば、手動での書式設定が不要になり、レポートの自動生成が可能になります。このチュートリアルの最後まで実施すれば、 “Click Me” とラベル付けされた ActiveX コマンドボタンを含む `.docx` ファイルが作成できます。

## 前提条件

- Java 17 以降がインストールされていること
- Maven または Gradle による依存関係管理
- Aspose.Words for Java のライセンス（または評価版）  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Java プログラミングの基本知識

> **プロのコツ:** 初回実行時に Aspose.Words が一時的なライセンスファイルを書き込みます。そのファイルをコンパイル済み JAR の隣に置いておくと、評価版の警告を回避できます。

## Aspose.Words で空白の Word 文書を作成する

最初のステップは `Document` オブジェクトをインスタンス化することです。空の `Document` は段落や表、その他の要素が何も含まれていない新規 Word ファイルを表します。

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` はコンテンツの追加、コントロールの挿入、文書ツリーのナビゲーション用に流暢な API を提供します。この時点ではファイルはメモリ上にあり、ディスクには書き込まれていません。

## Word 文書に ActiveX ボタンを挿入する方法

Aspose.Words はレガシーな ActiveX コントロールを操作するために `Forms2OleControl` クラスを公開しています。次の呼び出しで **CommandButton** コントロールが作成され、カーソルは挿入位置に移動します。

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

`insertForms2OleControl` メソッドは、文書を保存する前に設定できるハンドルを返します。これが **Java で Word ファイルに ActiveX ボタンを挿入する方法** の核心です。

## ボタンのサイズを設定する方法

サイズが小さすぎたり位置がずれていると、見た目がプロフェッショナルでなくなります。コントロールのプロパティを使って幅・高さ・座標を調整できます。

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

この 4 行で **ボタンのサイズを確実に設定する方法** が示されています。値はポイント単位（1 pt = 1/72 インチ）で、Word の内部測定システムと一致します。

## ボタンのキャプションを設定する

ボタンに表示されるテキストは `Caption` プロパティで制御します。分かりやすいラベルを設定するとユーザビリティが向上します。

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

`"Click Me"` の部分は、アプリケーションに合わせて `"Submit"` や `"Generate Report"` など任意の文字列に置き換えられます。

## Word ファイルを保存して確認する

最後に、文書をディスクに永続化します。ファイルには空白ページと新たに挿入された ActiveX ボタンが含まれます。

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

プログラム実行後、`output/CommandButton.docx` を Microsoft Word で開きます。指定した座標に配置されたボタンが表示された単一ページが見えるはずです。Word 内でボタンをクリックすると、デフォルトの ActiveX 動作（通常はマクロが未設定の場合は何もしません）がトリガーされます。

### 期待される出力

- `output` フォルダーに `CommandButton.docx` という名前のファイルが作成されること
- 文書は 1 ページの空白ページを含むこと
- ActiveX **CommandButton** が (100 pt, 150 pt) の位置に、サイズ 120 pt × 30 pt で表示され、キャプションは “Click Me” であること

## 完全な実行可能サンプル

以下は IDE に貼り付けて使用できる完全なソースファイルです。必要なインポートはすべて含まれており、上記の手順通りにコードが構成されています。

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // 1. Create a new blank document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2. Insert an ActiveX CommandButton control
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);

        // 3. Set button dimensions and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin

        // 4. Define the button caption
        commandBtn.setCaption("Click Me");

        // 5. Save the document
        doc.save("output/CommandButton.docx");
    }
}
```

## よくある質問とエッジケース

| 質問 | 回答 |
|----------|--------|
| **ボタンはすべての Word バージョンで動作しますか？** | CommandButton は Windows 上のデスクトップ版 Word がサポートするレガシー ActiveX コントロールです。macOS 用 Word や Word Online では表示されません。 |
| **クリックハンドラのマクロをプログラムで追加できますか？** | Aspose.Words は VBA コードを埋め込めません。マクロは手動で、または文書生成後に Word オブジェクトモデルを使って追加する必要があります。 |
| **別のコントロールタイプが必要な場合は？** | `Forms2OleControlType.COMMAND_BUTTON` を `CHECK_BOX` や `OPTION_BUTTON` など他の列挙値に置き換えてください。 |
| **ボタンのフォントや色を変更する方法は？** | `Forms2OleControl` オブジェクトの `setFontName`、`setFontSize`、`setForeColor` メソッドを使用します。 |
| **既存の文書にボタンを挿入する方法は？** | `new Document("Existing.docx")` で既存ファイルをロードし、同じ挿入手順を実行します。 |

## 次のステップ

- **create word document java** のテクニックを活用して、表・画像・装飾テキストの追加方法を学ぶ  
- ボタンに VBA マクロを組み合わせ、ユーザークリック時にカスタムアクションを実行させる  
- Aspose.Words の差し込み印刷機能を利用し、ActiveX コントロールを含む個別化レターを生成する  
- クロスプラットフォーム対応が必要な場合は、Web 用 Word でもサポートされるコンテンツコントロール（`StructuredDocumentTag`）の使用を検討する  

---

このチュートリアルを完了すれば、 **空白の Word 文書を作成し**、 **ActiveX コマンドボタンを挿入**、 **ボタンのサイズを設定** する方法を Java で習得できます。最新の JDK で動作し、レポートやフォーム、インタラクティブテンプレートの自動生成に活用できるプログラム制御が可能になります。

## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示した手法を応用した関連トピックを扱っています。各リソースには完全なコード例とステップバイステップの解説が含まれており、API の追加機能習得や代替実装アプローチの探求に役立ちます。

- [Create a blank Word document and add an ActiveX button (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [How to insert command button in a Word document using Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [How to create blank word document with Aspose.Words for Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}