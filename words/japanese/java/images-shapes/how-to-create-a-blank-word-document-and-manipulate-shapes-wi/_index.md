---
category: general
date: 2026-12-31
description: Java を使用して空白の Word ドキュメントを作成し、図形をグループ化して非表示にする方法を学びます。このガイドでは、Aspose.Words
  における図形のグループ化と非表示について説明します。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: ja
lastmod: 2026-12-31
og_description: 空白のWord文書を作成し、シェイプをグループ化してJavaで非表示にします。Aspose.Wordsでのシェイプ操作をマスターするための完全なチュートリアルをご覧ください。
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: 空白のWord文書を作成し、Javaで図形を管理する – ステップバイステップガイド
schemas:
- author: Aspose
  dateModified: '2026-12-31'
  description: Learn how to create a blank Word document, group shapes, and hide them
    using Java. This guide covers shape grouping and hiding in Aspose.Words.
  headline: How to create a blank Word document and manipulate shapes with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Javaで空白のWord文書を作成し、図形を操作する方法
url: /ja/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Javaで空白のWord文書を作成し、シェイプを操作する方法

カスタムグラフィックを後で含める **空白のWord文書を作成** する必要がある場合、このチュートリアルで具体的な手順を示します。複数の描画オブジェクトをグループ化し、グループ全体を非表示にし、最終的に結果を `.docx` ファイルとして保存する方法を、Java と Aspose.Words を使って学びます。

主目的に加えて、**シェイプのグループ化方法** と **シェイプの非表示方法** についても解説します。ガイドの最後まで読むと、任意の Java プロジェクトに組み込める再利用可能なコードスニペットが手に入ります。

## 前提条件

開始する前に、以下を確認してください。

| 要件 | 理由 |
|------|------|
| Java 17 以降 | 最新の言語機能とパフォーマンス向上 |
| Aspose.Words for Java 24.10（またはそれ以降） | サンプルで使用する `Document`、`DocumentBuilder`、`GroupShape`、`Shape` API を提供 |
| Maven または Gradle ビルドツール | Aspose.Words の依存関係追加を簡素化 |
| IntelliJ IDEA や Eclipse などの IDE | コンパイルとデバッグを容易に |

Maven を使用する場合は、`pom.xml` に Aspose.Words の依存関係を追加します。

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Gradle 用の場合は `build.gradle` に追加します。

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## 手順 1: 空白の Word 文書を作成する

最初のステップは、空の `Document` オブジェクトをインスタンス化することです。このオブジェクトは Word ファイル全体を表し、内容は何もありません。

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*重要ポイント*: 空白の文書はクリーンなキャンバスを提供します。`DocumentBuilder` を使うことで、シェイプや段落、その他のノードを手動でツリーを辿ることなく簡単に挿入できます。

## 手順 2: 他の描画オブジェクトを保持するグループシェイプを挿入する

**グループシェイプ** はコンテナのように機能し、そこに追加したシェイプは一緒に移動・書式設定されます。これが Aspose.Words における **シェイプのグループ化** の核心です。

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*重要ポイント*: シェイプをグループ化すると、ロゴとキャプションを同時に移動させるなど、複数のグラフィックを一つの単位として扱う際に便利です。

## 手順 3: グループ内に矩形シェイプを追加する

次に矩形を作成し、サイズを設定して先ほど作成したグループに追加します。

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*重要ポイント*: 矩形を `GroupShape` に `appendChild` すると、グループの可視性と位置情報を継承します。`appendChild` を使って、線や画像、テキストボックスなど必要なだけシェイプを追加できます。

## 手順 4: 文書を開いたときに表示されないようにグループ全体を非表示にする

メタデータやプレースホルダーグラフィックを後のステップまで見せたくない場合があります。これが **シェイプの非表示** の本質です。

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*重要ポイント*: `Hidden` を `true` に設定すると、Word の UI 上でグループが非表示になります。シェイプデータはファイル内に残り、必要に応じてプログラムから再表示できます。

## 手順 5: 文書をディスクに保存する

最後に、任意の場所に文書を永続化します。ファイルには非表示のグループシェイプが含まれます。

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*重要ポイント*: 保存によりすべての変更が確定します。`output` フォルダーが存在しない場合は、`new File("output").mkdirs();` でプログラムから作成できます。

## 完全な実行可能サンプル

すべてをまとめた、単体でコンパイル・実行できる Java プログラムは以下の通りです。

```java
import com.aspose.words.*;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class GroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Ensure output directory exists
        Path outDir = Path.of("output");
        if (!Files.exists(outDir)) {
            Files.createDirectory(outDir);
        }

        // 1️⃣ Create a blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Insert a group shape (400x300 points)
        GroupShape group = builder.insertGroupShape(400, 300);

        // 3️⃣ Create a rectangle (200x100 points) and add it to the group
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(200);
        rectangle.setHeight(100);
        group.appendChild(rectangle);

        // 4️⃣ Hide the whole group
        group.setHidden(true);

        // 5️⃣ Save the file
        String outputFile = outDir.resolve("GroupShapeExample.docx").toString();
        doc.save(outputFile);
        System.out.println("Document successfully created at: " + outputFile);
    }
}
```

**期待される出力**

`GroupShapeExample.docx` を Microsoft Word で開くと、グループシェイプが非表示になっているため文書は完全に空白に見えます。Word の「選択と表示」ペイン（`ホーム → 編集 → 選択 → 選択と表示…`）で確認すると、`GroupShape` という名前の非表示グループが表示されます。目のアイコンのチェックを外すと矩形が現れます。

## よくある質問とエッジケースの対処

| 質問 | 回答 |
|------|------|
| *後からグループを表示できますか？* | はい。`doc.getChildNodes(NodeType.GROUP_SHAPE, true)` でグループを取得し、`setHidden(false)` を呼び出します。 |
| *同じグループに複数のシェイプを入れたい場合は？* | 追加したいシェイプごとに `group.appendChild(otherShape)` を実行します。子要素はすべてグループの可視性と変換を共有します。 |
| *非表示フラグは印刷に影響しますか？* | 非表示シェイプはデフォルトで **印刷されません**。Word の動作と同じです。 |
| *多数の非表示グループがあるとパフォーマンスに影響しますか？* | 影響は最小限です。非表示ノードもドキュメントツリーの一部ですが、描画時間への顕著な増加はありません。 |
| *グループに回転など他のプロパティを設定できますか？* | もちろん可能です。`group.setRotation(double angle)` や `group.setLeft(double x)`, `group.setTop(double y)` で位置や回転を変更できます。 |

## プロのコツ

- **分かりやすい名前を付ける**: `group.setName("LogoGroup")` のように意味のある名前を付けておくと、後から取得しやすくなります。  
- **一括で非表示/表示を切り替える**: 複数のグループの可視性を切り替える必要がある場合は、ループで回して一度に `Hidden` を設定し、API 呼び出し回数を削減します。  
- **ブックマークと組み合わせる**: 非表示グループとブックマークを組み合わせると、ユーザー入力に応じてプログラムから表示を切り替えるインタラクティブなテンプレートが作れます。  

## 次のステップ

**空白の Word 文書作成**、**シェイプのグループ化**、**シェイプの非表示** を習得したら、以下のトピックに挑戦してみてください。

- グループシェイプに画像を追加する (`ShapeType.IMAGE`)  
- シェイプに枠線や塗りつぶし色を設定してビジュアルを強化する  
- **選択と表示** ペインをプログラムから操作し、すべての非表示オブジェクトを列挙する  
- 隠し要素を保持したまま `.docx` を PDF に変換する（`doc.save("output.pdf")` を使用）  

これらの拡張により、洗練された文書テンプレートや自動レポート生成、動的な Word ベース UI コンポーネントを構築できます。

---

*空白の Word 文書を作成し、描画オブジェクトをグループ化・非表示にして保存する方法を学びました。コードは自由にカスタマイズして自動化シナリオに活用し、結果をコメントで共有してください！*

## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示した手法を応用した関連トピックを扱っています。各リソースには完全なコード例とステップバイステップの解説が含まれているので、API の追加機能をマスターしたり、別の実装アプローチを探求したりするのに役立ちます。

- [Javaで空白のWord文書を作成し、シェイプをグループ化する方法](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [Aspose.Words を使用して Word 文書のグループシェイプ内に楕円形と矩形シェイプを作成・挿入する方法](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Javaで Aspose.Words を使い、プログラムで Word 文書を作成しシェイプを追加・非表示にする方法](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)