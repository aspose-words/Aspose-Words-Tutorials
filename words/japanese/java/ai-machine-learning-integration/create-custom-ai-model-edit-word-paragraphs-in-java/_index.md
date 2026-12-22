---
category: general
date: 2026-12-22
description: Aspose.Words を使用して Java でカスタム AI モデルを作成し、ローカル LLM を統合して、Word の段落を編集し、テキストをよりフォーマルにしたり段落テキストを置換したりする方法を学びます。
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: Aspose.Words を使用して Java でカスタム AI モデルを作成し、ローカル LLM を統合して、Word の段落を編集し、テキストをよりフォーマルにしたり段落テキストを置換したりする方法を学びます。
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: JavaでWord段落を編集するカスタムAIモデルを作成
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to create a custom AI model in Java with Aspose.Words, integrate
    a local LLM, and edit Word paragraphs to make text more formal or replace paragraph
    text.
  headline: Create custom AI model to edit Word paragraphs in Java
  type: TechArticle
- questions:
  - answer: Yes, just point `AiModelEndpoint` at `http://localhost:8000/v1`.
    question: Can I use a local LLM?
  - answer: No, a local server works offline after it’s started.
    question: Do I need an internet connection?
  - answer: Version 23.9 or newer.
    question: Which Aspose.Words version is required?
  - answer: The paragraph style stays intact because we replace only the text runs.
    question: Will formatting be preserved?
  - answer: Under a minute for a typical 200‑word paragraph on a modern laptop.
    question: How long does the demo take?
  type: FAQPage
tags:
- custom AI model
- Aspose.Words
- Java AI integration
- Word paragraph editing
title: JavaでWord段落を編集するカスタムAIモデルを作成
url: /ja/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# カスタム AI モデルを作成 – Java で Word の段落を編集

Word ファイル内の段落を磨く **カスタム AI モデルを作成** したことがありますか？たとえば、すべてが少しカジュアルすぎる契約書のバッチがあり、1 行のコードでテキストをよりフォーマルにしたいと考えているかもしれません。良いニュースは、外部サービスや重厚な SDK を使わずに、Aspose.Words for Java と OpenAI 互換エンドポイントだけでそれが可能だということです。

このチュートリアルでは、**カスタム AI モデルを作成** し、ローカル LLM サーバーに接続し、段落テキストをよりフォーマルなバージョンに *置き換える* 手順をすべて解説します。最後には、**AI で段落を編集** し、Word の段落を書き換えてディスクに保存する実行可能な Java プログラムが手に入ります。余計な説明は省き、すぐに自分のプロジェクトにコピーペーストできる実用的な解決策だけを提供します。

> **必要なもの**  
> • Java 17 以上（コードは以前のバージョンでもコンパイルできますが、17 が最適です）  
> • Aspose.Words for Java 23.9（または最新リリース）  
> • `http://localhost:8000/v1` でリッスンしている OpenAI 互換 LLM サーバー（例: Ollama、LocalAI）  
> • フォルダー内に配置した入力 Word ドキュメント（`input.docx`）  

*なぜ OpenAI を直接呼び出すのではなくカスタムモデルを構築するのか* と疑問に思うかもしれませんが、答えは柔軟性です。エンドポイントを自分で管理でき、コード変更なしでモデルを入れ替えられ、API キーをソースリポジトリに残す必要がありません。さっそく始めましょう。

## クイック回答
- **ローカル LLM を使用できますか？** はい、`AiModelEndpoint` を `http://localhost:8000/v1` に設定すれば OK です。  
- **インターネット接続は必要ですか？** いいえ、ローカルサーバーは起動後オフラインで動作します。  
- **必要な Aspose.Words のバージョンは？** バージョン 23.9 以上。  
- **書式は保持されますか？** 段落スタイルはそのままです。テキストランだけを置き換えるためです。  
- **デモの所要時間は？** 現代的なノートパソコンで 200 語程度の段落なら 1 分未満です。

## カスタム AI モデルとは何ですか？
`create custom AI model` は、Aspose.Words が自分でホストする OpenAI 互換言語モデルを呼び出すように設定することを指します。これにより、データをサードパーティのクラウドに送信せずに AI 主導の編集が可能になり、プライバシー、レイテンシ、モデルバージョン管理を完全にコントロールしつつ、統合はシンプルに保てます。

## Word 段落の編集にローカル LLM を使う理由
ローカル LLM を使用すると、データプライバシー、レイテンシ、モデルバージョン管理をフルコントロールできます。Aspose.Words は OpenAI チャットスキーマに従う任意のエンドポイントと通信できるため、URL と API キーを変更するだけで Ollama から Azure OpenAI へ簡単に切り替えられます。

## カスタム AI モデル – 設定と構成

まず Aspose.Words に LLM の場所を教える必要があります。`AiModelEndpoint` クラスは URL とオプションの API キーを保持します。ローカルサーバーを使用しているので、キーは空文字列で構いませんが、パラメータは必須です。

**直接的な回答:** ローカルサーバーの URL と空の API キーで `AiModelEndpoint` を定義します。このオブジェクトが Aspose.Words に AI リクエストの送信先を指示します。

`AiModelEndpoint` は AI サービスのエンドポイントアドレスと認証トークンを格納するシンプルなコンテナです。  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **プロのコツ:** もしホスト型モデル（例: Azure OpenAI）に切り替える場合は、URL とキーだけ変更すれば他のコードはそのままです。

## Word ドキュメントの読み込み

次にソースファイルをメモリに取り込みます。`Document` は `.docx`、`.doc`、`.rtf` など多数の形式を読み取れますが、ここでは `.docx` のみを対象とします。

**直接的な回答:** `input.docx` のパスで `Document` オブジェクトをインスタンス化します。Aspose.Words がファイルを操作可能なオブジェクトモデルにロードします。

`Document` は Aspose.Words の最上位オブジェクトで、単一の Word ファイルをメモリ上で表現します。  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

`YOUR_DIRECTORY` が実在するフォルダーを指すようにしてください。そうでないと `FileNotFoundException` が発生します。実際のアプリではコマンドライン引数や設定ファイルからパスを取得することが一般的です。

## カスタム AI モデルの初期化

`CUSTOM` タイプの `AiModel` を作成し、先ほど定義したエンドポイントを渡します。これにより Aspose.Words はすべての AI 呼び出しを自前のサーバー経由で行います。

**直接的な回答:** `AiModelType.CUSTOM` と先に作成した `AiModelEndpoint` で `AiModel` を構築します。Aspose.Words はこのモデルをすべての `editText` 呼び出しで使用します。

`AiModel` はモデルタイプ、エンドポイント、オプションのモデル名をカプセル化し、Aspose.Words が LLM 用の正しい JSON ペイロードを生成できるようにします。  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` は Aspose.Words が言語サービスと通信する際に使用する AI モデル設定を表します。

## 最初の段落を取得して書き換える

ここで実際に **テキストをよりフォーマルに** します。最初の段落を取得し、生テキストとプロンプトをモデルに送信し、編集済みバージョンを受け取ります。

**直接的な回答:** 「Make it more formal」というプロンプトで最初の段落テキストに `editText` を呼び出します。メソッドは LLM から返された改訂文字列を返します。

`editText` は `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` のような JSON ペイロードを設定されたエンドポイントに送信し、モデルの応答を返します。  
```java
        // Step 4: Retrieve the first paragraph and ask the model to rewrite it
        Paragraph firstParagraph = document.getFirstSection()
                                            .getBody()
                                            .getParagraphs()
                                            .get(0);
        String rewrittenText = llmModel.editText(
                firstParagraph.getText(),
                "Make it more formal");
```

`editText` は段落テキストを AI モデルに送り、改訂された内容をプレーン文字列として返します。

> **なぜこれが機能するか:** LLM は元の段落と指示を受け取り、改訂テキストで応答します。

## 元の段落内容を置き換える

今度は Word オブジェクトモデル内で **段落テキストを置き換え** ます。既存の Run（テキストの低レベル要素）をすべてクリアし、AI 生成文字列を含む新しい `Run` を挿入します。

**直接的な回答:** 段落からすべての既存 `Run` オブジェクトを削除し、AI 生成テキストを含む新しい `Run` を追加して、段落のスタイルを保持します。

`Run` は同一書式の文字列の連続領域を表します。既存の `Paragraph` 内に新しい `Run` を作成することで、元の書式を保ちつつテキストだけを差し替えられます。  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` は段落内で均一な書式を持つテキストのセグメントです。

`firstParagraph.setText()` を呼び出さないよう注意してください。このメソッドは書式をすべて削除してしまいます。`Run` を使用すれば、見出しや箇条書きなどのスタイルを保持したまま文字だけを入れ替えられます。

## 編集済みドキュメントの保存

最後に、変更されたドキュメントをディスクに書き出します。元ファイルを上書きすることも、ここでは新しいコピーを作成することも可能です。

**直接的な回答:** `document.save("output.docx")` を呼び出して変更を保存します。Aspose.Words がフォーマット変換を自動で処理します。

`Document.save` はファイル拡張子から出力形式を判別するため、`"output.docx"` を指定すれば Word ファイルとして保存されます。  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save` はメモリ上のドキュメントを指定された形式のファイルに書き出します。

`output.docx` を開くと、最初の段落がかなりフォーマルになっているはずです。もし LLM が指示を完全に満たさなかった場合は、プロンプトを調整するか別のモデルバージョンを試してください。

## 完全な動作例

以下が全コードです。`LlmDemo.java` に貼り付け、パスを調整したうえで `javac` + `java` で実行してください。

**直接的な回答:** 完全な例はエンドポイント設定、ドキュメント読み込み、AI モデル初期化、テキスト編集、保存をすべて `main` メソッド内で結びつけています。  
```java
import com.aspose.words.*;
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required

        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");

        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);

        // Step 4: Retrieve the first paragraph and ask the model to rewrite it
        Paragraph firstParagraph = document.getFirstSection()
                                            .getBody()
                                            .getParagraphs()
                                            .get(0);
        String rewrittenText = llmModel.editText(
                firstParagraph.getText(),
                "Make it more formal");

        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));

        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

**期待される出力:** `output.docx` を開くと、元の段落が変換されているのが確認できます。たとえばカジュアルな文「We’ll get the thing done soon.」は「We shall complete the task promptly.」のように変わります。正確な表現は使用するモデル次第です。

## よくある質問とエッジケース

### ドキュメントに複数のセクションがある場合は？

上記コードは *最初のセクションの最初の段落* のみを対象にしています。ファイル全体で **AI で段落を編集** したい場合は、`document.getSections()` をループし、各 `section.getBody().getParagraphs()` を走査してください。空段落はスキップしないと LLM が空文字列を受け取って何も返さなくなります。

### トークン上限を超える長い段落はどう処理すべき？

多くの LLM は約 4 000 トークンが上限です。段落が異常に長い場合は、`editText` を呼び出す前に小さなチャンクに分割してください。同じ `AiModel` インスタンスを再利用できますが、ローカルサーバーのレートリミットに注意しましょう。分割することで各リクエストがモデルのトークンウィンドウ内に収まり、切り捨てエラーを防げます。

### 「要約」や「フランス語に翻訳」など別指示は可能？

もちろんです。`editText` の第2引数は自由形式です。要約したい場合は `"Summarize in one sentence"`、翻訳したい場合は `"Translate to French, keep the tone formal"` と渡せば OK です。この柔軟性により、コードを変更せずにさまざまなシナリオで **段落テキストを置き換え** られます。

### LLM サーバーが自己署名証明書の HTTPS を要求する場合は？

`AiModelEndpoint` は `https://` の URL を受け付けます。証明書が信頼されていない場合は、Java の SSL コンテキストを設定して信頼させるか、サーバー側で有効な証明書を使用してください。この設定は本チュートリアルの範囲外ですが、Java SSL ガイドに詳しく記載されています。

## 本番向け統合のヒント

| ヒント | なぜ重要か |
|-----|----------------|
| **エンドポイントをキャッシュ** | 毎回 `AiModelEndpoint` を生成するとオーバーヘッドが増えます。 |
| **バッチ編集** | 多数の段落がある場合は、単一リクエスト（例: JSON 配列）でまとめて送信し、レイテンシを削減します。 |
| **LLM 出力の検証** | 挿入前に返された文字列が null または空でないか必ずチェックしてください。 |
| **プロンプトと応答のログ** | デバッグや法的テキストのコンプライアンスに役立ちます。 |
| **フェイルオーバー** | LLM がダウンした場合は元の段落や簡易的なヒューリスティック置換にフォールバックします。 |

## FAQ

**Q: Azure OpenAI のようなクラウド LLM でも使えますか？**  
はい。エンドポイント URL と Azure API キーを `AiModelEndpoint` に設定すれば、コード本体（モデル初期化、`editText` 呼び出し、ドキュメント処理）はそのまま動作します。ローカルとクラウドを最小限の変更で切り替えられます。

**Q: Aspose.Words の商用ライセンスは必要ですか？**  
本番環境では有効な Aspose.Words ライセンスが必要です。未取得の場合は評価透かしと機能制限が表示されます。開発・テスト段階では無料評価ライセンスでフル機能を一定期間利用できます。

**Q: 大容量ドキュメントでのパフォーマンスは？**  
段落単位で編集し、ドキュメントは一度だけロードするため、500 ページ程度のファイルでもメモリ使用量は低く抑えられます。ボトルネックは各 LLM リクエストのレイテンシなので、バッチ処理や高速ローカルモデルの導入でスループットを大幅に向上させられます。

**Q: LLM が HTML やマークアップを返したら？**  
`editText` はプレーンテキストを返す設計です。もしモデルが HTML を出力するよう設定されている場合は、`Jsoup` などでタグを除去してから `Run` に挿入してください。これにより Word ドキュメントが不要なマークアップで汚染されるのを防げます。

**Q: PDF など他形式にも対応できますか？**  
可能です。Aspose.Words は PDF をドキュメントとしてロードできますが、直接 PDF テキストを編集する機能は限定的です。まず DOCX に変換して編集し、編集後に `document.save("output.pdf")` で PDF に再保存するのが最適です。

## 結論

Aspose.Words と OpenAI 互換エンドポイントを組み合わせて **カスタム AI モデルを作成** し、**AI で段落を編集** してテキストをよりフォーマルにする方法を示しました。エンドポイント定義、ドキュメント読み込み、モデル初期化、段落取得・書き換え、元コンテンツ置換、ファイル保存の 6 ステップを踏めば、Java コードだけで強力なドキュメント自動化が実現できます。このパターンをバッチ処理や多言語翻訳、契約書自動レビューなどに拡張すれば、Java 環境を離れることなく高度な AI ドキュメント処理が可能になります。

---

**最終更新日:** 2026-12-22  
**テスト環境:** Aspose.Words for Java 23.9  
**作者:** Aspose

## 関連チュートリアル

- [Create Word Document Java With Custom Llm Grammar Check](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [Integrate AI with Aspose.Words for Java API to Automate DOCX and PDF Document Processing – AI & ML](/words/java/ai-machine-learning-integration/)
- [Java Aspose Words Text Processing](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}