---
category: general
date: 2026-12-20
description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: ja
lastmod: 2026-12-20
og_description: Java を使用して Word 文書に長方形の図形を作成し、Word で図形をグループ化し、線の図形を追加し、塗りつぶしの色と線の色を設定する。
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Create rectangle shape and group shapes in Word with Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create rectangle shape in a Word document using Java, then group shapes
    in Word, add line shape, set fill color, and set line color.
  headline: Create rectangle shape and group shapes in Word with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: JavaでWordに矩形シェイプを作成し、シェイプをグループ化する
url: /ja/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# JavaでWordに長方形シェイプを作成し、シェイプをグループ化する

Javaを使用してWord文書に**長方形シェイプを作成**する必要がある場合、このガイドが正確な手順を示します。また、**Wordでシェイプをグループ化**、**線シェイプの追加**、**塗りつぶし色の設定**、**線の色の設定**を、すべて単一の実行可能な例で学べます。

プログラムでWordを操作することは、多くの小さなオブジェクトを扱うように感じられることがあります。このチュートリアルでは、ドキュメントの初期化から最終ファイルの保存まで、すべての手順を順を追って説明することで、推測の必要を取り除きます。最後には、長方形と線が`GroupShape`内にラップされた`.docx`ファイルが手に入ります。

## 前提条件

* Java 17（または最近のJDK）がインストールされていること。
* プロジェクトにAspose.Words for Javaライブラリが追加されていること（Maven Central の座標: `com.aspose:aspose-words:23.12`）。
* Javaの構文とオブジェクト指向プログラミングの基本的な知識があること。

追加のツールは必要ありません。コードはJavaをサポートする任意のプラットフォームで実行できます。

## 手順 1: DocumentBuilderで長方形シェイプを作成する

最初のタスクは空のドキュメントを作成し、長方形を挿入することです。この長方形は後でグループ化されたシェイプの一部になります。

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Initialize a new empty document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Insert a rectangle shape (300 × 200 points) as a container
        // This container will later hold the rectangle and the line.
        GroupShape group = builder.insertGroupShape(300, 200);
```

*このステップが重要な理由:* `DocumentBuilder`は、オブジェクトを文書フローに直接挿入するための高レベルAPIを提供します。最初に`GroupShape`を作成することで、長方形と線の両方が同じ座標空間を共有し、後の位置決めが予測可能になります。

## 手順 2: GroupShapeを使用してWordでシェイプをグループ化する

`GroupShape`は複数の子シェイプを保持できるキャンバスのように機能します。長方形をグループに追加することで整理され、集合的な変換（例: 両方のシェイプを一緒に移動）を可能にします。

```java
        // Create a rectangle shape
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);          // Width in points
        rectangle.setHeight(80);          // Height in points
        rectangle.setLeft(10);            // X‑offset inside the group
        rectangle.setTop(10);             // Y‑offset inside the group

        // Add the rectangle to the group
        group.appendChild(rectangle);
```

*ヒント:* `setLeft` と `setTop` を調整して、グループ内で長方形を必要な位置に正確に配置します。

## 手順 3: グループに線シェイプを追加する

ここで、長方形と同じ座標系を共有する線を挿入します。これにより、**線シェイプの追加**をグループ化されたコレクションに対して行う方法が示されます。

```java
        // Create a line shape
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);               // Length of the line
        line.setHeight(0);                // Height is zero for a straight line
        line.setLeft(120);                // Position it to the right of the rectangle
        line.setTop(40);                  // Align vertically with the rectangle

        // Add the line to the same group
        group.appendChild(line);
```

*この方法が機能する理由:* 線の見た目は幅と`LineFormat`プロパティで定義され、高さではありません。高さを`0`に設定することで、線は完全に水平に保たれます。

## 手順 4: 長方形の塗りつぶし色を設定する

塗りつぶしのない長方形は白いページ上では見えません。**塗りつぶし色の設定**を使用して目立たせましょう。

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*実用的な注意点:* `java.awt.Color`は多数のプリセットカラーを提供します。また、`new Color(r, g, b)`でカスタムカラーを作成することもできます。

## 手順 5: 線の色を設定する

同様に、線は可視化するためにストロークカラーが必要です。このステップでは**線の色の設定**を示します。

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*ヒント:* `LineFormat`は色だけでなく、破線スタイル、太さ、端点の形状も制御します。よりリッチなビジュアルのために`setWeight`、`setDashStyle`などを自由に試してみてください。

## 手順 6: グループ化されたシェイプ付きドキュメントを保存する

最後に、ドキュメントをディスクに書き込みます。生成されたファイルには長方形と線が含まれ、どちらも単一のグループ内にあります。

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**期待結果:** Microsoft Wordで `GroupShapeDemo.docx` を開くと、薄いグレーの長方形と青い水平線が表示され、どちらも単一のグループ化オブジェクトとして選択可能です。これらを一緒に移動、サイズ変更、回転でき、プログラムで複雑な図を作成するのに最適です。

## 完全な実行可能サンプル

以下は省略部分のない完全なプログラムです。`InsertGroupShapeDemo.java` ファイルにコピーし、Aspose.Words の依存関係を追加して実行してください。

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Step 2: Insert a GroupShape that will act as a container
        GroupShape group = builder.insertGroupShape(300, 200);

        // Step 3: Create a rectangle, configure its size, position and fill
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);
        rectangle.setHeight(80);
        rectangle.setLeft(10);
        rectangle.setTop(10);
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
        group.appendChild(rectangle);

        // Step 4: Create a line, set its dimensions, position and color
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);
        line.setHeight(0);
        line.setLeft(120);
        line.setTop(40);
        line.getLineFormat().setColor(java.awt.Color.BLUE);
        group.appendChild(line);

        // Step 5: Save the document
        doc.save("GroupShapeDemo.docx");
    }
}
```

Run the program with:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

生成された `GroupShapeDemo.docx` は現在のディレクトリに配置されます。

## よくある質問とエッジケース

| Question | Answer |
|----------|--------|
| **2つ以上のシェイプを追加できますか？** | はい。追加のシェイプごとに `group.appendChild(yourShape)` を呼び出します。 |
| **回転したグループが必要な場合は？** | グループ作成後、`group.setRotationAngle(angleInDegrees)` を使用してコレクション全体を回転させます。 |
| **グループサイズに制限はありますか？** | グループサイズは `insertGroupShape(width, height)` に渡す寸法で決まります。シェイプが現在の境界を超える場合は、これらの値を増やしてください。 |
| **長方形の枠線を変更するには？** | `rectangle.getLineFormat().setColor(Color.BLACK)` と `rectangle.getLineFormat().setWeight(1.0)` を使用して枠線の色と太さを設定します。 |
| **必要な Aspose.Words のバージョンは？** | このコードは Aspose.Words for Java 23.12 以降で動作します。以前のバージョンではメソッドシグネチャが異なる場合があります。 |

## 結論

JavaでWord文書に**長方形シェイプを作成**し、**Wordでシェイプをグループ化**、**線シェイプを追加**、**塗りつぶし色を設定**、**線の色を設定**する方法を学びました。このエンドツーエンドの例は、プログラムでよりリッチなWord文書を構築するための確固たる基礎を提供します。

次に、以下を検討してください：

* **シェイプへのテキスト適用** (`Shape.setText`)。
* **`ShapeType.OVAL` または `ShapeType.PICTURE` の使用**で視覚的バリエーションを増やす。
* **ドキュメントを PDF にエクスポート** (`doc.save("output.pdf", SaveFormat.PDF)`)。

さまざまな色、サイズ、グループ変換を試して、独自のレポートや図生成のニーズに合わせてください。コーディングを楽しんでください！

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを取り上げています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加のAPI機能を習得し、プロジェクトで代替実装アプローチを探求するのに役立ちます。

- [Javaで長方形シェイプを追加し、シェイプをグループ化する](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [Aspose.Words を使用して Word 文書のグループシェイプ内に楕円形と長方形シェイプを作成・挿入する方法](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [JavaでWord文書を作成 – シェイプを非表示にし塗りつぶし色を設定する](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}