---
category: general
date: 2026-12-22
description: Aspose.Words와 함께 Java에서 맞춤형 AI 모델을 만드는 방법을 배우고, 로컬 LLM을 통합하여 Word 단락을
  편집해 텍스트를 더 격식 있게 만들거나 단락 텍스트를 교체하는 방법을 알아보세요.
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: Aspose.Words와 함께 Java에서 맞춤형 AI 모델을 만드는 방법을 배우고, 로컬 LLM을 통합하여 Word
  단락을 편집해 텍스트를 더 격식 있게 만들거나 단락 텍스트를 교체하는 방법을 알아보세요.
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: Java에서 Word 단락을 편집하기 위한 맞춤형 AI 모델 만들기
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
title: Java에서 Word 단락을 편집하기 위한 맞춤형 AI 모델 만들기
url: /ko/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 사용자 정의 AI 모델 만들기 – Java에서 Word 단락 편집

Word 파일 안의 단락을 다듬을 수 있는 **create custom AI model**이 필요했던 적이 있나요? 계약서가 너무 격식 없게 느껴져서 한 줄의 코드만으로 텍스트를 더 격식 있게 만들고 싶을 수도 있습니다. 좋은 소식은 바로 그것을 할 수 있다는 것입니다—외부 서비스도 없고, 무거운 SDK도 없으며, Aspose.Words for Java와 OpenAI‑compatible 엔드포인트만 있으면 됩니다.

이 튜토리얼에서는 **create custom AI model**을 설정하고 로컬 LLM 서버에 연결한 다음, 이를 사용해 *단락 텍스트 교체*를 더 격식 있는 버전으로 수행하는 모든 단계를 살펴보겠습니다. 최종적으로 **edit paragraph with AI**가 가능한 실행 가능한 Java 프로그램을 얻게 되며, Word 단락을 다시 쓰고 결과를 디스크에 저장합니다. 불필요한 내용 없이 바로 프로젝트에 복사‑붙여넣기 할 수 있는 실용적인 솔루션입니다.

> **필요한 것**  
> • Java 17 이상 (코드는 이전 버전에서도 컴파일되지만, 17이 가장 적합합니다)  
> • Aspose.Words for Java 23.9 (또는 최신 릴리스)  
> • 실행 중인 OpenAI‑compatible LLM 서버(예: Ollama, LocalAI)로, `http://localhost:8000/v1`을 수신 대기합니다  
> • 제어 가능한 폴더에 배치된 입력 Word 문서(`input.docx`)

OpenAI를 직접 호출하는 대신 *왜 사용자 정의 모델을 구축해야 하는지* 궁금하다면, 답은 유연성입니다: 엔드포인트를 직접 제어하고, 코드 변경 없이 모델을 교체할 수 있으며, API 키를 소스 저장소에 남기지 않을 수 있습니다. 이제 시작해 봅시다.

## 빠른 답변
- **로컬 LLM을 사용할 수 있나요?** 예, `AiModelEndpoint`를 `http://localhost:8000/v1`에 지정하기만 하면 됩니다.  
- **인터넷 연결이 필요합니까?** 아니요, 로컬 서버는 시작 후 오프라인에서도 작동합니다.  
- **필요한 Aspose.Words 버전은?** Version 23.9 이상.  
- **서식이 유지됩니까?** 텍스트 런만 교체하기 때문에 단락 스타일이 그대로 유지됩니다.  
- **데모는 얼마나 걸리나요?** 최신 노트북에서 일반적인 200단어 단락은 1분 이내에 처리됩니다.

## create custom AI model이란?
`create custom AI model`은 Aspose.Words를 구성하여 사용자가 직접 호스팅하는 외부 OpenAI‑compatible 언어 모델을 호출하도록 하는 것을 의미합니다. 이를 통해 제3자 클라우드 서비스에 데이터를 전송하지 않고 AI 기반 편집을 수행할 수 있어, 프라이버시, 지연 시간, 모델 버전 관리에 대한 완전한 제어를 제공하면서 통합을 간단하게 유지합니다.

## Word 단락 편집에 로컬 LLM을 사용하는 이유
로컬 LLM을 사용하면 데이터 프라이버시, 지연 시간, 모델 버전 관리에 대한 완전한 제어를 얻을 수 있습니다. Aspose.Words는 OpenAI 채팅 스키마를 따르는 모든 엔드포인트와 통신할 수 있으므로, URL과 API 키 하나만 변경하면 Ollama에서 Azure OpenAI로 전환할 수 있습니다.

## 사용자 정의 AI 모델 만들기 – 설정 및 구성
먼저 Aspose.Words에 LLM이 어디에 있는지 알려야 합니다. `AiModelEndpoint` 클래스는 URL과 선택적 API 키를 보관합니다. 로컬 서버를 사용하므로 키는 빈 문자열로 할 수 있지만, 매개변수는 필요합니다.

**직접 답변:** 로컬 서버 URL과 빈 API 키를 사용하여 `AiModelEndpoint`를 정의합니다; 이 객체는 Aspose.Words에 모든 AI 요청을 어디로 보낼지 알려줍니다.

`AiModelEndpoint`는 AI 서비스의 엔드포인트 주소와 인증 토큰을 저장하는 간단한 컨테이너입니다.  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **Pro tip:** 호스팅 모델(예: Azure OpenAI)로 전환할 경우 URL과 키만 변경하면 됩니다—다른 코드 변경은 필요 없습니다.

## Word 문서 로드
이제 소스 파일을 메모리로 가져옵니다. `Document`는 `.docx`, `.doc`, `.rtf` 등 다양한 형식을 읽을 수 있지만, 이 예제에서는 `.docx`만 사용합니다.

**직접 답변:** `input.docx` 경로를 사용하여 `Document` 객체를 인스턴스화합니다; Aspose.Words가 파일을 조작 가능한 객체 모델로 로드합니다.

`Document`는 메모리 내에서 단일 Word 파일을 나타내는 Aspose.Words의 최상위 객체입니다.  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

`YOUR_DIRECTORY`가 실제 폴더를 가리키는지 확인하세요; 그렇지 않으면 `FileNotFoundException`이 발생합니다. 실제 애플리케이션에서는 경로를 명령줄 인수로 전달하거나 설정 파일에서 읽을 수 있습니다.

## 사용자 정의 AI 모델 초기화
`CUSTOM` 유형의 `AiModel`을 생성하고 앞서 정의한 엔드포인트를 지정합니다. 이를 통해 Aspose.Words가 모든 AI 호출을 자체 서버를 통해 라우팅하도록 합니다.

**직접 답변:** `AiModelType.CUSTOM`와 이전에 만든 `AiModelEndpoint`를 사용하여 `AiModel`을 구축합니다; Aspose.Words는 모든 `editText` 호출에 이 모델을 사용합니다.

`AiModel`은 모델 유형, 엔드포인트 및 선택적 모델 이름을 캡슐화하여 Aspose.Words가 LLM에 적합한 JSON 페이로드를 생성하도록 합니다.  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel`은 Aspose.Words가 언어 서비스와 통신할 때 사용하는 AI 모델 구성입니다.

## 첫 번째 단락 가져와서 다시 쓰기
여기서 실제로 **텍스트를 더 격식 있게 만들**습니다. 첫 번째 단락을 가져와 원시 텍스트를 프롬프트와 함께 모델에 보내고, 편집된 버전을 받습니다.

**직접 답변:** 첫 번째 단락 텍스트에 대해 프롬프트 “Make it more formal”와 함께 `editText`를 호출합니다; 메서드는 LLM으로부터 수정된 문자열을 반환합니다.

`editText`는 `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }`와 같은 JSON 페이로드를 구성된 엔드포인트로 전송하고 모델의 응답을 반환합니다.  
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

`editText`는 단락 텍스트를 AI 모델에 보내고 수정된 내용을 일반 문자열로 반환합니다.

> **왜 작동하나요:** LLM은 원본 단락과 지시를 보고, 수정된 텍스트를 반환합니다.

## 원본 단락 내용 교체
이제 Word 객체 모델 내에서 **단락 텍스트를 교체**합니다. 기존 런(텍스트의 저수준 조각)을 모두 제거하고 AI가 생성한 문자열을 포함하는 새로운 `Run`을 삽입합니다.

**직접 답변:** 단락에서 기존 `Run` 객체를 모두 제거한 뒤, AI가 생성한 텍스트를 포함하는 새로운 `Run`을 추가하여 단락 스타일을 유지합니다.

`Run`은 동일한 서식을 가진 연속된 문자 런을 나타냅니다. 기존 `Paragraph` 안에 새로운 `Run`을 생성하면 텍스트만 교체하면서 원래 스타일을 유지합니다.  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run`은 단락 내에서 균일한 서식을 가진 텍스트 구간입니다.

`firstParagraph.setText()`를 호출하지 않도록 주의하세요—이 메서드는 모든 서식을 제거합니다. `Run`을 사용하면 실제 문자만 교체하면서 단락의 스타일(헤딩, 글머리표 등)을 유지할 수 있습니다.

## 편집된 문서 저장
마지막으로 수정된 문서를 디스크에 다시 씁니다. 원본 파일을 덮어쓸 수도 있고, 여기서는 새 사본을 생성합니다.

**직접 답변:** `document.save("output.docx")`를 호출하여 변경 사항을 기록합니다; Aspose.Words가 모든 형식 변환을 자동으로 처리합니다.

`Document.save`는 파일 확장자를 기준으로 출력 형식을 결정하므로, “output.docx”를 전달하면 Word 파일이 저장됩니다.  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save`는 메모리 내 문서를 지정된 형식의 파일로 씁니다.

`output.docx`를 열면 첫 번째 단락이 훨씬 더 격식 있게 들릴 것입니다. LLM이 지시를 완벽히 따르지 않았다면 프롬프트를 조정하거나 다른 모델 버전을 시도할 수 있습니다.

## 전체 작업 예제
아래는 전체 프로그램입니다—`LlmDemo.java`에 복사하고 경로를 조정한 뒤 `javac`와 `java`로 실행하세요.

**직접 답변:** 전체 예제는 엔드포인트 구성, 문서 로드, AI 모델 초기화, 텍스트 편집 및 저장을 하나의 `main` 메서드에 결합합니다.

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

**예상 출력:** `output.docx`를 열면 원본 단락이 변환된 것을 볼 수 있습니다. 예를 들어 “We’ll get the thing done soon.” 같은 격식 없는 문장은 “We shall complete the task promptly.”와 같이 바뀔 수 있습니다. 정확한 문구는 사용 중인 모델에 따라 달라집니다.

## 일반 질문 및 엣지 케이스

### 문서에 섹션이 여러 개 있는 경우는?
위 코드는 *첫 번째* 섹션의 *첫 번째* 단락만 처리합니다. 전체 파일에서 **edit paragraph with AI**를 수행하려면 `document.getSections()`를 순회하고 각 `section.getBody().getParagraphs()`를 반복하세요. 빈 단락은 건너뛰어야 LLM이 빈 문자열을 받지 않으며, 반환값이 없게 됩니다.

### 토큰 제한을 초과하는 큰 단락을 어떻게 처리하나요?
대부분의 LLM은 입력을 약 4 000 토큰으로 제한합니다. 단락이 비정상적으로 길 경우 `editText`를 호출하기 전에 더 작은 청크로 나누세요. 동일한 `AiModel` 인스턴스를 재사용할 수 있지만, 로컬 서버의 속도 제한을 고려해야 합니다. 분할하면 각 요청이 모델의 토큰 윈도우 내에 머무르고 잘림 오류를 방지합니다.

### “summarize” 또는 “translate to French”와 같은 다른 지시를 사용할 수 있나요?
물론 가능합니다. `editText`의 두 번째 인자는 자유 형식입니다. 요약을 원한다면 `"Summarize in one sentence"`를 전달하고, 번역을 원한다면 `"Translate to French, keep the tone formal"`을 사용할 수 있습니다. 이 유연성을 통해 코드를 변경하지 않고도 다양한 상황에서 **replace paragraph text**를 수행할 수 있습니다.

### LLM 서버가 자체 서명 인증서가 있는 HTTPS를 요구한다면?
`AiModelEndpoint`는 `https://` URL을 허용합니다. 인증서가 신뢰되지 않으면 Java의 SSL 컨텍스트를 구성하여 신뢰하도록 하거나, 유효한 인증서로 서버를 실행해야 합니다. 이 설정은 튜토리얼 범위를 벗어나지만 Java SSL 가이드에 잘 문서화되어 있습니다.

## 프로덕션 준비 통합을 위한 팁

| Tip | Why it matters |
|-----|----------------|
| **엔드포인트 캐시** | `AiModelEndpoint`를 매 요청마다 재생성하면 오버헤드가 발생합니다. |
| **배치 편집** | 많은 단락이 있을 경우, 단일 요청(예: JSON 배열)으로 전송하여 지연 시간을 줄입니다. |
| **LLM 출력 검증** | 삽입하기 전에 반환된 문자열이 null이거나 비어 있지 않은지 항상 확인합니다. |
| **프롬프트 및 응답 로그** | 디버깅 및 법적 텍스트를 재작성할 때 컴플라이언스에 유용합니다. |
| **우아한 폴백** | LLM이 다운되면 원본 단락이나 간단한 휴리스틱 재작성으로 폴백합니다. |

## 자주 묻는 질문

**Q: Azure OpenAI와 같은 클라우드 호스팅 LLM을 이 접근 방식에 사용할 수 있나요?**  
예. 엔드포인트 URL을 Azure OpenAI 엔드포인트로 교체하고 `AiModelEndpoint`에 Azure API 키를 제공하면 됩니다. 모델 초기화, `editText` 호출 및 문서 처리 등 나머지 코드는 그대로 유지되므로 로컬과 클라우드 서비스를 최소한의 노력으로 전환할 수 있습니다.

**Q: Aspose.Words에 상용 라이선스가 필요합니까?**  
프로덕션 배포에는 유효한 Aspose.Words 라이선스가 필요합니다; 없으면 평가 워터마크와 제한된 기능이 표시됩니다. 개발 및 테스트용으로는 제한된 기간 동안 전체 기능을 제공하는 무료 평가 라이선스를 사용할 수 있습니다.

**Q: 대용량 문서에서 성능은 어떻게 확장됩니까?**  
우리는 한 번에 하나의 단락만 편집하고 문서를 한 번만 로드하기 때문에 500페이지 파일이라도 메모리 사용량이 낮게 유지됩니다. 주요 요인은 각 LLM 요청의 지연 시간이며, 배치 처리나 더 빠른 로컬 모델 사용으로 전체 처리량을 크게 향상시킬 수 있습니다.

**Q: LLM이 마크업이나 HTML을 반환하면 어떻게 해야 하나요?**  
`editText` 메서드는 일반 텍스트를 반환합니다. 모델이 HTML을 출력하도록 설정된 경우, 문자열을 `Run`에 삽입하기 전에 태그를 제거(Jsoup 등 사용)해야 합니다. 이렇게 하면 Word 문서가 깨끗하고 원치 않는 마크업이 없게 됩니다.

**Q: PDF와 같은 다른 파일 형식을 대상으로 할 수 있나요?**  
예. Aspose.Words는 PDF를 문서로 로드할 수 있지만, PDF 텍스트를 직접 편집하는 것은 제한적이며, 먼저 DOCX로 변환하는 것이 최상의 결과를 제공합니다. 편집 후에는 `document.save("output.pdf")`를 사용해 PDF로 다시 저장할 수 있습니다.

## 결론

우리는 Aspose.Words를 사용해 **create custom AI model**을 만들고, OpenAI‑compatible 엔드포인트에 연결한 뒤 **edit paragraph with AI**를 통해 **텍스트를 더 격식 있게 만들**는 방법을 보여주었습니다. 엔드포인트 정의, 문서 로드, 모델 초기화, 단락 가져와 재작성, 원본 내용 교체, 파일 저장의 여섯 단계를 따라 하면 Java에서 AI 기반 Word 처리를 위한 재사용 가능한 패턴을 얻게 됩니다. 이 패턴을 배치 처리, 다국어 번역, 자동 계약 검토 등에 확장하면 Java 코드베이스를 떠나지 않고도 강력한 문서 자동화를 구현할 수 있습니다.

---

**Last Updated:** 2026-12-22  
**Tested With:** Aspose.Words for Java 23.9  
**Author:** Aspose

## 관련 튜토리얼

- [Custom LLM 문법 검사를 사용한 Java Word 문서 만들기](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [Aspose.Words for Java API와 AI 통합하여 DOCX 및 PDF 문서 처리 자동화 – AI & ML](/words/java/ai-machine-learning-integration/)
- [Java Aspose Words 텍스트 처리](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}