---
category: general
date: 2026-12-22
description: Tìm hiểu cách tạo mô hình AI tùy chỉnh trong Java với Aspose.Words, tích
  hợp LLM cục bộ, và chỉnh sửa các đoạn văn Word để làm cho văn bản trang trọng hơn
  hoặc thay thế nội dung đoạn văn.
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: Tìm hiểu cách tạo mô hình AI tùy chỉnh trong Java với Aspose.Words,
  tích hợp LLM cục bộ, và chỉnh sửa các đoạn văn Word để làm cho văn bản trang trọng
  hơn hoặc thay thế nội dung đoạn văn.
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: Tạo mô hình AI tùy chỉnh để chỉnh sửa đoạn văn Word trong Java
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
title: Tạo mô hình AI tùy chỉnh để chỉnh sửa đoạn văn Word trong Java
url: /vi/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tạo mô hình AI tùy chỉnh – chỉnh sửa đoạn văn Word trong Java

Bạn đã bao giờ cần **create custom AI model** có thể chỉnh sửa một đoạn văn trong tệp Word? Có thể bạn có một loạt hợp đồng đều hơi quá thân mật, và bạn muốn làm cho văn bản trở nên trang trọng hơn chỉ với một dòng lệnh. Tin tốt là bạn có thể làm chính xác điều đó—không cần dịch vụ bên ngoài, không cần SDK nặng, chỉ cần Aspose.Words for Java và một endpoint tương thích OpenAI.

Trong hướng dẫn này, chúng ta sẽ đi qua từng bước cần thiết để **create custom AI model**, kết nối nó với một máy chủ LLM cục bộ, và sau đó sử dụng nó để *replace paragraph text* bằng một phiên bản trang trọng hơn. Khi kết thúc, bạn sẽ có một chương trình Java có thể chạy được mà **edit paragraph with AI**, viết lại một đoạn văn Word, và lưu kết quả trở lại đĩa. Không có phần thừa, chỉ là một giải pháp thực tế mà bạn có thể sao chép‑dán vào dự án của mình.

> **Bạn sẽ cần**  
> • Java 17 hoặc mới hơn (mã biên dịch được với các phiên bản cũ hơn, nhưng 17 là lựa chọn tốt nhất)  
> • Aspose.Words for Java 23.9 (hoặc bản phát hành mới nhất)  
> • Một máy chủ LLM tương thích OpenAI đang chạy (ví dụ: Ollama, LocalAI) lắng nghe tại `http://localhost:8000/v1`  
> • Một tài liệu Word đầu vào (`input.docx`) đặt trong thư mục bạn kiểm soát  

Nếu bạn tự hỏi *why bother building a custom model* thay vì gọi trực tiếp OpenAI, câu trả lời là tính linh hoạt: bạn kiểm soát endpoint, có thể thay đổi mô hình mà không cần thay đổi mã, và bạn giữ các khóa API ra khỏi kho nguồn của mình. Hãy bắt đầu.

## Câu trả lời nhanh
- **Tôi có thể sử dụng LLM cục bộ không?** Có, chỉ cần chỉ tới `AiModelEndpoint` tại `http://localhost:8000/v1`.  
- **Tôi có cần kết nối internet không?** Không, một máy chủ cục bộ hoạt động offline sau khi được khởi động.  
- **Phiên bản Aspose.Words nào được yêu cầu?** Phiên bản 23.9 hoặc mới hơn.  
- **Định dạng có được giữ nguyên không?** Kiểu đoạn văn vẫn giữ nguyên vì chúng tôi chỉ thay thế các đoạn văn bản (text runs).  
- **Thời gian thực hiện demo là bao lâu?** Dưới một phút cho một đoạn văn khoảng 200 từ trên một laptop hiện đại.

## create custom AI model là gì?
`create custom AI model` đề cập đến việc cấu hình Aspose.Words để gọi một mô hình ngôn ngữ bên ngoài, tương thích OpenAI mà bạn tự lưu trữ. Điều này cho phép bạn thực hiện các chỉnh sửa dựa trên AI mà không gửi dữ liệu tới dịch vụ đám mây bên thứ ba, mang lại kiểm soát đầy đủ về quyền riêng tư, độ trễ và phiên bản mô hình đồng thời giữ cho việc tích hợp đơn giản.

## Tại sao nên sử dụng LLM cục bộ để chỉnh sửa đoạn văn Word?
Sử dụng LLM cục bộ cung cấp cho bạn kiểm soát đầy đủ về quyền riêng tư dữ liệu, độ trễ và phiên bản mô hình. Aspose.Words có thể giao tiếp với bất kỳ endpoint nào tuân theo schema chat của OpenAI, vì vậy bạn có thể chuyển từ Ollama sang Azure OpenAI chỉ bằng cách thay đổi một URL và khóa API.

## Tạo mô hình AI tùy chỉnh – cài đặt và cấu hình
Đầu tiên chúng ta cần cho Aspose.Words biết LLM của chúng ta nằm ở đâu. Lớp `AiModelEndpoint` chứa URL và khóa API tùy chọn. Vì chúng ta đang sử dụng máy chủ cục bộ, khóa có thể là một chuỗi rỗng, nhưng tham số này vẫn bắt buộc.

**Câu trả lời trực tiếp:** Định nghĩa một `AiModelEndpoint` với URL máy chủ cục bộ và một khóa API rỗng; đối tượng này cho Aspose.Words biết nơi gửi tất cả các yêu cầu AI.

`AiModelEndpoint` là một container đơn giản lưu trữ địa chỉ endpoint và token xác thực cho dịch vụ AI.  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

**Mẹo chuyên nghiệp:** Nếu bạn bao giờ chuyển sang mô hình được lưu trữ (ví dụ: Azure OpenAI), chỉ cần thay đổi URL và khóa—không cần thay đổi mã nào khác.

## Tải tài liệu Word
Bây giờ chúng ta đưa tệp nguồn vào bộ nhớ. `Document` có thể đọc `.docx`, `.doc`, `.rtf`, và nhiều định dạng khác, nhưng trong ví dụ này chúng ta chỉ dùng `.docx`.

**Câu trả lời trực tiếp:** Tạo một đối tượng `Document` với đường dẫn tới `input.docx`; Aspose.Words tải tệp vào mô hình đối tượng có thể thao tác.

`Document` là đối tượng cấp cao nhất của Aspose.Words đại diện cho một tệp Word duy nhất trong bộ nhớ.  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

Đảm bảo `YOUR_DIRECTORY` trỏ tới một thư mục thực; nếu không bạn sẽ gặp `FileNotFoundException`. Trong một ứng dụng thực tế, bạn có thể truyền đường dẫn như một đối số dòng lệnh hoặc đọc từ tệp cấu hình.

## Khởi tạo mô hình AI tùy chỉnh
Chúng ta tạo một `AiModel` loại `CUSTOM` và cung cấp cho nó endpoint mà chúng ta đã định nghĩa trước đó. Điều này cho Aspose.Words biết sẽ định tuyến tất cả các cuộc gọi AI qua máy chủ của chúng ta.

**Câu trả lời trực tiếp:** Xây dựng một `AiModel` với `AiModelType.CUSTOM` và `AiModelEndpoint` đã tạo trước đó; Aspose.Words sẽ sử dụng mô hình này cho mọi cuộc gọi `editText`.

`AiModel` bao gồm loại mô hình, endpoint và tên mô hình tùy chọn, cho phép Aspose.Words tạo payload JSON đúng cho LLM.  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` đại diện cho cấu hình mô hình AI mà Aspose.Words sử dụng khi giao tiếp với dịch vụ ngôn ngữ.

## Lấy và viết lại đoạn văn đầu tiên
Đây là nơi chúng ta thực sự **make text more formal**. Chúng ta lấy đoạn văn đầu tiên, gửi văn bản thô của nó tới mô hình cùng với một lời nhắc, và nhận phiên bản đã chỉnh sửa.

**Câu trả lời trực tiếp:** Gọi `editText` trên văn bản của đoạn văn đầu tiên với lời nhắc “Make it more formal”; phương thức trả về chuỗi đã chỉnh sửa từ LLM.

`editText` gửi một payload JSON như `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` tới endpoint đã cấu hình và trả về phản hồi của mô hình.  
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

`editText` gửi văn bản đoạn văn tới mô hình AI và trả về nội dung đã chỉnh sửa dưới dạng chuỗi thuần.

**Tại sao cách này hoạt động:** LLM nhìn thấy đoạn văn gốc và hướng dẫn, sau đó trả lời bằng văn bản đã chỉnh sửa.

## Thay thế nội dung đoạn văn gốc
Bây giờ chúng ta **replace paragraph text** trong mô hình đối tượng Word. Chúng ta xóa mọi `Run` hiện có (các phần văn bản cấp thấp) và chèn một `Run` mới chứa chuỗi do AI tạo.

**Câu trả lời trực tiếp:** Xóa tất cả các đối tượng `Run` hiện có khỏi đoạn văn, sau đó thêm một `Run` mới chứa văn bản do AI tạo, giữ nguyên kiểu của đoạn văn.

`Run` đại diện cho một chuỗi ký tự liên tiếp có cùng định dạng. Bằng cách tạo một `Run` mới trong `Paragraph` hiện có, bạn giữ nguyên kiểu gốc trong khi thay đổi văn bản.  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` là một đoạn văn bản có định dạng đồng nhất trong một đoạn văn.

Cẩn thận không gọi `firstParagraph.setText()`—phương thức này sẽ loại bỏ mọi định dạng. Sử dụng `Run` giữ nguyên kiểu của đoạn văn (tiêu đề, dấu đầu dòng, v.v.) trong khi thay thế các ký tự thực tế.

## Lưu tài liệu đã chỉnh sửa
Cuối cùng, chúng ta ghi tài liệu đã chỉnh sửa trở lại đĩa. Bạn có thể ghi đè lên tệp gốc hoặc, như ở đây, tạo một bản sao mới.

**Câu trả lời trực tiếp:** Gọi `document.save("output.docx")` để ghi các thay đổi; Aspose.Words tự động xử lý mọi chuyển đổi định dạng.

`Document.save` xác định định dạng đầu ra dựa trên phần mở rộng tệp, vì vậy truyền “output.docx” sẽ ghi một tệp Word.  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save` ghi tài liệu trong bộ nhớ ra tệp với định dạng đã chỉ định.

Khi bạn mở `output.docx`, bạn sẽ thấy đoạn văn đầu tiên bây giờ nghe rõ ràng hơn rất nhiều. Nếu LLM không thực hiện đúng hướng dẫn, bạn có thể điều chỉnh lời nhắc hoặc thử một phiên bản mô hình khác.

## Ví dụ hoạt động đầy đủ
Dưới đây là chương trình hoàn chỉnh—sao chép nó vào `LlmDemo.java`, điều chỉnh các đường dẫn, và chạy bằng `javac` + `java`.

**Câu trả lời trực tiếp:** Ví dụ đầy đủ kết hợp cấu hình endpoint, tải tài liệu, khởi tạo mô hình AI, chỉnh sửa văn bản và lưu—tất cả trong một phương thức `main` duy nhất.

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

**Kết quả mong đợi:** Mở `output.docx` và bạn sẽ thấy đoạn văn gốc đã được chuyển đổi. Ví dụ, một câu thân mật như “We’ll get the thing done soon.” có thể trở thành “We shall complete the task promptly.” Cụ thể phụ thuộc vào mô hình bạn đang sử dụng.

## Câu hỏi thường gặp & trường hợp đặc biệt

### Nếu tài liệu của tôi có nhiều phần?
Mã trên chỉ chạm tới *đoạn văn đầu tiên* của *phần đầu tiên*. Để **edit paragraph with AI** trên toàn bộ tệp, lặp qua `document.getSections()` và sau đó mỗi `section.getBody().getParagraphs()`. Hãy nhớ bỏ qua các đoạn văn rỗng, nếu không LLM sẽ nhận một chuỗi rỗng và không trả về gì.

### Làm sao để xử lý các đoạn văn dài vượt quá giới hạn token?
Hầu hết các LLM giới hạn đầu vào khoảng 4 000 token. Nếu một đoạn văn quá dài, chia nó thành các phần nhỏ hơn trước khi gọi `editText`. Bạn có thể tái sử dụng cùng một thể hiện `AiModel`; chỉ cần chú ý tới giới hạn tần suất trên máy chủ cục bộ. Việc chia nhỏ đảm bảo mỗi yêu cầu nằm trong cửa sổ token của mô hình và tránh lỗi cắt ngắn.

### Tôi có thể dùng một hướng dẫn khác, như “summarize” hoặc “translate to French” không?
Chắc chắn. Đối số thứ hai của `editText` là dạng tự do. Đối với tóm tắt, bạn có thể truyền `"Summarize in one sentence"`. Đối với dịch, `"Translate to French, keep the tone formal"` cũng hoạt động tốt. Tính linh hoạt này cho phép bạn **replace paragraph text** cho nhiều tình huống mà không cần thay đổi mã.

### Nếu máy chủ LLM của tôi yêu cầu HTTPS với chứng chỉ tự ký thì sao?
`AiModelEndpoint` chấp nhận URL với `https://`. Nếu chứng chỉ không được tin cậy, bạn cần cấu hình SSL context của Java để tin cậy nó, hoặc chạy máy chủ với chứng chỉ hợp lệ. Cấu hình này nằm ngoài phạm vi của hướng dẫn này nhưng được tài liệu hoá đầy đủ trong các hướng dẫn SSL của Java.

## Mẹo cho tích hợp sẵn sàng sản xuất

| Tip | Why it matters |
|-----|----------------|
| **Lưu cache endpoint** | Tạo lại `AiModelEndpoint` cho mỗi yêu cầu sẽ gây tốn kém. |
| **Chỉnh sửa hàng loạt** | Nếu bạn có nhiều đoạn văn, gửi chúng trong một yêu cầu duy nhất (ví dụ: mảng JSON) để giảm độ trễ. |
| **Xác thực đầu ra LLM** | Luôn kiểm tra chuỗi trả về xem có null hoặc rỗng trước khi chèn. |
| **Ghi lại lời nhắc và phản hồi** | Hữu ích cho việc gỡ lỗi và tuân thủ khi bạn viết lại văn bản pháp lý. |
| **Phương án dự phòng linh hoạt** | Nếu LLM gặp sự cố, chuyển về đoạn văn gốc hoặc một cách viết lại đơn giản dựa trên heuristics. |

## Câu hỏi thường gặp

**Q: Tôi có thể sử dụng cách tiếp cận này với LLM được lưu trữ trên đám mây như Azure OpenAI không?**  
Có. Thay thế URL endpoint bằng endpoint Azure OpenAI và cung cấp khóa API Azure trong `AiModelEndpoint`. Phần còn lại của mã—bao gồm khởi tạo mô hình, các cuộc gọi `editText`, và xử lý tài liệu—vẫn không thay đổi, vì vậy bạn có thể chuyển đổi giữa dịch vụ cục bộ và đám mây một cách dễ dàng.

**Q: Có cần giấy phép thương mại cho Aspose.Words không?**  
Một giấy phép Aspose.Words hợp lệ là cần thiết cho triển khai sản xuất; nếu không bạn sẽ thấy dấu nước đánh giá và chức năng bị giới hạn. Đối với phát triển và thử nghiệm, bạn có thể sử dụng giấy phép đánh giá miễn phí, cung cấp đầy đủ tính năng trong một thời gian giới hạn.

**Q: Hiệu năng hoạt động như thế nào với tài liệu lớn?**  
Vì chúng tôi chỉnh sửa từng đoạn văn một và chỉ tải tài liệu một lần, việc sử dụng bộ nhớ vẫn thấp ngay cả với các tệp 500 trang. Yếu tố chi phối chính là độ trễ của mỗi yêu cầu LLM, vì vậy xử lý hàng loạt hoặc sử dụng mô hình cục bộ nhanh hơn có thể cải thiện đáng kể thông lượng tổng thể.

**Q: Nếu LLM trả về markup hoặc HTML thì sao?**  
Phương thức `editText` trả về văn bản thuần. Nếu mô hình của bạn được cấu hình để xuất HTML, bạn sẽ cần loại bỏ các thẻ (ví dụ: bằng Jsoup) trước khi chèn chuỗi vào `Run`. Điều này đảm bảo tài liệu Word vẫn sạch sẽ và không có markup không mong muốn.

**Q: Tôi có thể nhắm tới các định dạng tệp khác như PDF không?**  
Có. Aspose.Words có thể tải PDF như một tài liệu, nhưng việc chỉnh sửa văn bản PDF trực tiếp bị hạn chế; chuyển sang DOCX trước sẽ cho kết quả tốt nhất. Sau khi chỉnh sửa, bạn có thể lưu tài liệu lại dưới dạng PDF bằng `document.save("output.pdf")`.

## Kết luận

Chúng tôi đã chỉ cho bạn cách **create custom AI model** với Aspose.Words, kết nối nó tới một endpoint tương thích OpenAI, và sau đó **edit paragraph with AI** để **make text more formal**. Bằng cách thực hiện sáu bước—định nghĩa endpoint, tải tài liệu, khởi tạo mô hình, lấy và viết lại đoạn văn, thay thế nội dung gốc, và lưu tệp—bây giờ bạn có một mẫu có thể tái sử dụng cho việc xử lý Word dựa trên AI trong Java. Mở rộng mẫu này thành xử lý hàng loạt, dịch đa ngôn ngữ, hoặc kiểm tra hợp đồng tự động, và bạn sẽ mở khóa khả năng tự động hoá tài liệu mạnh mẽ mà không cần rời khỏi môi trường Java của mình.

---

**Cập nhật lần cuối:** 2026-12-22  
**Kiểm tra với:** Aspose.Words for Java 23.9  
**Tác giả:** Aspose

## Hướng dẫn liên quan

- [Tạo tài liệu Word Java với kiểm tra ngữ pháp LLM tùy chỉnh](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [Tích hợp AI với Aspose.Words cho Java API để tự động xử lý tài liệu DOCX và PDF – AI & ML](/words/java/ai-machine-learning-integration/)
- [Xử lý văn bản Java Aspose Words](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}