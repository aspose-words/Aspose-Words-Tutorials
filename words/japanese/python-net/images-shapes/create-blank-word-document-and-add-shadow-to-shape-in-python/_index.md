---
category: general
date: 2026-12-01
description: Pythonで空白のWord文書を作成し、次に図形に影を追加する方法、影効果を適用する方法、そして影の不透明度を変更して洗練された文書を作成する方法を学びます。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: ja
lastmod: 2026-12-01
og_description: Pythonで空白のWord文書を作成し、図形に影を追加して影効果を適用し、影の不透明度を変更して洗練された文書に仕上げます。
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Pythonで空白のWord文書を作成し、図形に影を追加する
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Create blank word document in Python, then learn how to add shadow
    to a shape, apply shadow effect, and change shadow opacity for polished documents.
  headline: Create blank word document and add shadow to shape in Python
  type: TechArticle
tags:
- Aspose.Words
- Python
- Word automation
- Shadow effect
title: Pythonで空白のWord文書を作成し、図形に影を追加する
url: /ja/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Pythonで空白のWord文書を作成し、図形に影を追加する

Aspose.Words for Python を使用して **空白のWord文書を作成** する方法をこのガイドで正確に解説します。また、**図形に影を追加** する方法、**影効果を適用** する方法、そして **影の不透明度を変更** してプロフェッショナルな外観にする方法も紹介します。

空白の文書はすべての Word 自動化タスクのキャンバスです。このチュートリアルの最後までに、空の `.docx` を生成し、図形を挿入し、影の外観をカスタマイズできるようになります。すべて数行の Python コードで実現できます。

## 必要なもの

開始する前に、以下を用意してください。

* Python 3.8 以上
* `aspose-words` パッケージ（`pip install aspose-words`）
* Python プログラミングの基本的な知識
* お好みの IDE またはテキストエディタ

これらの前提条件があれば、追加設定なしでコードを実行できます。

## 空白のWord文書を作成 – 初期設定

最初のステップは空の `Document` オブジェクトをインスタンス化することです。このオブジェクトは、後でコンテンツを追加できる完全に空白の Word ファイルを表します。

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` は段落、テーブル、図形が一切含まれない `.docx` ファイルのメモリ上表現を作成します。クリーンな状態から開始することで、後から加える書式設定をすべて自分の手でコントロールできます。

## 文書に図形を追加する

影は描画オブジェクトにのみ適用できます。ここでは最初のページにシンプルな長方形の図形を挿入します。

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` はオブジェクト挿入用の便利な API を提供します。図形は文書ノードツリーの最初の子要素となり、次のステップで図形を取得する際に必要になります。

## 図形に影を追加する方法

先ほど追加した図形を取得し、影を有効にします。`ShadowFormat` オブジェクトが影のすべての視覚的側面を制御します。

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

`visible` を `True` に設定すると影がオンになります。文書に図形が存在しない場合、`get_child` はエラーを投げるため、前のステップで図形を必ず作成しておいてください。

## 影効果の設定を適用する

影の外観はオフセット、ぼかし半径、色で定義されます。これらの値を調整することで、実際の照明を模倣できます。

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` と `offset_y` は図形に対する影の位置を移動させます。  
* `blur` は影のエッジがどれだけぼやけるかを決定します。  
* `color` は任意の RGB 値を指定できます。黒は一般的なデフォルトです。

これらのパラメータは、ほとんどの文書で必要となる **影効果の適用** ロジックを構成します。

## 影の不透明度を微調整する

不透明度は影の透明度を制御します。`0` が完全に透明、`1` が完全に不透明です。

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

`opacity` を調整することで、さりげない深みを演出したり、ドラマチックな強い影を作り出したりできます。これで **影の不透明度を変更** するパートは完了です。

## 文書を保存する

影の設定が完了したら、文書をディスクに書き出します。生成されたファイルを Microsoft Word で開き、効果を確認できます。

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

*ShadowShape.docx* を開くと、5 pt のオフセットで半透明の柔らかい影が付いた長方形が表示された空白ページが見えるはずです。

![Result of create blank word document with a shape featuring a shadow effect](https://example.com/placeholder-image.png){: .center-image alt="影効果を持つ図形付きの空白Word文書の結果"}

*上の画像は最終出力を示しています：影が適用された長方形図形です。*

## 完全に実行可能なサンプル

すべての手順をまとめると、すぐに実行できる自己完結型スクリプトが完成します。

```python
import aspose.words as aw

def create_document_with_shadow(output_path: str):
    # Create a blank document
    doc = aw.Document()

    # Insert a rectangle shape
    builder = aw.DocumentBuilder(doc)
    builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)

    # Retrieve the shape and enable shadow
    shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
    shadow = shape.shadow_format
    shadow.visible = True

    # Configure shadow appearance
    shadow.offset_x = 5
    shadow.offset_y = 5
    shadow.blur = 3
    shadow.color = aw.drawing.Color.black

    # Change shadow opacity
    shadow.opacity = 0.5

    # Save the document
    doc.save(output_path)
    print(f"Document saved to {output_path}")

if __name__ == "__main__":
    create_document_with_shadow("ShadowShape.docx")
```

**期待される出力:** *ShadowShape.docx* という名前のファイルが生成され、1 ページに 50 % の不透明度でぼかされた影が 5 pt オフセットされた長方形が描かれます。

## よくある落とし穴とベストプラクティス

* **図形の存在確認:** `shadow_format` にアクセスする前に必ず図形を追加してください。存在しない図形を取得しようとすると `ValueError` が発生します。  
* **単位:** オフセットとぼかしはポイントで測定します (1 pt = 1/72 in)。最終文書のレイアウトに合わせて数値を調整してください。  
* **パフォーマンス:** 多数の図形に影を付けるとファイルサイズが増加します。見出しやコールアウト画像など、必要な箇所に絞って使用しましょう。  
* **色の一貫性:** 企業のカラーパレットを使用している場合は、`shadow.color` を同じパレットに合わせて統一感を出してください。

## 結論

Python で **空白のWord文書を作成** し、**図形に影を追加**、**影効果を適用**、そして **影の不透明度を変更** して洗練されたビジュアルスタイルを実現する方法が分かりました。完全なサンプルは、最小限ながら機能的なワークフローを示しており、複数図形やグラデーション影、ユーザー入力に応じた動的不透明度など、より高度なシナリオへ拡張可能です。

### 次にやること

* 異なる `ShapeType` 値（例: `ELLIPSE`, `CLOUD`）で **図形に影を追加** する方法を探求する。  
* 影をベベルや反射など他の書式オプションと組み合わせる。  
* 既存文書を一括処理し、レポートスイート全体に一貫した影スタイルを自動適用する。

パラメータを自由に試し、この手法を自分の文書生成パイプラインに組み込んでみてください。コーディングを楽しんでください！

## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示したテクニックを基にした関連トピックを扱っています。各リソースには、ステップバイステップの解説と完全なコード例が含まれており、API の追加機能を習得したり、独自プロジェクトで代替実装アプローチを探求したりするのに役立ちます。

- [空白のWord文書を作成し、図形に影を追加する – 完全なPythonガイド](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [PythonでWord図形に影を追加する方法](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [PythonでWordの図形に影を追加 – 完全ガイド](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}