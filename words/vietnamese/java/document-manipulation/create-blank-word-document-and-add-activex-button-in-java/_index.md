---
category: general
date: 2026-12-20
description: Tạo tài liệu Word trống trong Java bằng Aspose.Words và tìm hiểu cách
  chèn nút lệnh ActiveX, đặt kích thước nút và lưu tệp.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: vi
lastmod: 2026-12-20
og_description: Tạo tài liệu Word trống trong Java bằng Aspose.Words, sau đó chèn
  một nút lệnh ActiveX, đặt kích thước cho nó và lưu kết quả.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Create blank Word document and add ActiveX button in Java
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
url: /vi/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tạo tài liệu Word trống và thêm nút ActiveX trong Java

Nếu bạn cần **tạo một tài liệu Word trống** trong Java, hướng dẫn này sẽ chỉ cho bạn cách thực hiện bằng Aspose.Words. Bạn cũng sẽ học **cách chèn một nút ActiveX**, cấu hình kích thước của nó và lưu tệp cuối cùng. Các bước này hoạt động với bất kỳ JDK mới nào và bản dùng thử miễn phí Aspose.Words for Java.

Tạo tệp Word bằng chương trình giúp bạn tránh việc định dạng thủ công và cho phép tạo báo cáo tự động. Khi kết thúc hướng dẫn này, bạn sẽ có một tệp `.docx` chứa một nút lệnh ActiveX có nhãn “Click Me”.

## Yêu cầu trước

- Java 17 hoặc mới hơn đã được cài đặt
- Maven hoặc Gradle để quản lý phụ thuộc
- Giấy phép Aspose.Words for Java (hoặc phiên bản dùng thử)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Kiến thức cơ bản về lập trình Java

> **Mẹo chuyên nghiệp:** Khi bạn chạy ví dụ lần đầu tiên, Aspose.Words sẽ ghi một tệp giấy phép tạm thời. Giữ tệp này bên cạnh JAR đã biên dịch của bạn để tránh cảnh báo dùng thử.

## Tạo tài liệu Word trống với Aspose.Words

Bước đầu tiên là tạo một đối tượng `Document`. Một `Document` trống đại diện cho một tệp Word mới hoàn toàn, không chứa đoạn văn, bảng hay bất kỳ yếu tố nào khác.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` cung cấp một API linh hoạt để thêm nội dung, chèn điều khiển và duyệt cây tài liệu. Tại thời điểm này, tệp vẫn chỉ tồn tại trong bộ nhớ; chưa có gì được ghi ra đĩa.

## Cách chèn nút ActiveX vào tài liệu Word

Aspose.Words cung cấp lớp `Forms2OleControl` để làm việc với các điều khiển ActiveX cổ. Lệnh sau tạo một điều khiển **CommandButton** và đặt con trỏ tại vị trí chèn.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

Phương thức `insertForms2OleControl` trả về một đối tượng điều khiển mà bạn có thể cấu hình trước khi lưu tài liệu. Đây là phần cốt lõi của **cách chèn nút activex** vào tệp Word bằng Java.

## Cách đặt kích thước nút

Một nút quá nhỏ hoặc không căn chỉnh sẽ trông không chuyên nghiệp. Bạn có thể điều chỉnh chiều rộng, chiều cao và tọa độ của nó thông qua các thuộc tính của điều khiển.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Bốn dòng này trả lời **cách đặt kích thước nút** một cách đáng tin cậy. Các giá trị được biểu thị bằng điểm (1 pt = 1/72 inch), phù hợp với hệ thống đo lường nội bộ của Word.

## Đặt chú thích cho nút

Văn bản hiển thị trên nút được điều khiển bởi thuộc tính `Caption`. Đặt nhãn rõ ràng giúp cải thiện khả năng sử dụng.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

Bạn có thể thay thế `"Click Me"` bằng bất kỳ chuỗi nào phù hợp với ứng dụng của mình, chẳng hạn như `"Submit"` hoặc `"Generate Report"`.

## Lưu và xác minh tệp Word

Cuối cùng, lưu tài liệu ra đĩa. Tệp sẽ chứa trang trống và nút ActiveX vừa được chèn.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

Sau khi chạy chương trình, mở `output/CommandButton.docx` trong Microsoft Word. Bạn sẽ thấy một trang duy nhất với nút được đặt tại tọa độ bạn chỉ định. Nhấp vào nút trong Word sẽ kích hoạt hành vi mặc định của ActiveX (thường là không làm gì trừ khi bạn gắn một macro).

### Kết quả mong đợi

- Một tệp có tên `CommandButton.docx` nằm trong thư mục `output`.
- Tài liệu chứa một trang trống.
- Một **CommandButton** ActiveX được hiển thị tại (100 pt, 150 pt) với kích thước 120 pt × 30 pt và chú thích “Click Me”.

## Ví dụ đầy đủ, có thể chạy

Dưới đây là tệp nguồn hoàn chỉnh mà bạn có thể sao chép vào IDE của mình. Tất cả các import cần thiết đã được bao gồm, và mã tuân theo cấu trúc từng bước được mô tả ở trên.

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

## Các câu hỏi thường gặp và trường hợp đặc biệt

| Question | Answer |
|----------|--------|
| **Nút này có hoạt động trên mọi phiên bản của Word không?** | CommandButton là một điều khiển ActiveX cổ được hỗ trợ trên các phiên bản Word desktop trên Windows. Nó không xuất hiện trong Word cho macOS hoặc Word Online. |
| **Tôi có thể thêm macro xử lý click một cách lập trình không?** | Aspose.Words không nhúng mã VBA. Bạn phải thêm macro thủ công hoặc thông qua mô hình đối tượng Word sau khi tài liệu được tạo. |
| **Nếu tôi cần một loại điều khiển khác thì sao?** | Thay thế `Forms2OleControlType.COMMAND_BUTTON` bằng bất kỳ giá trị enum nào khác, chẳng hạn `CHECK_BOX` hoặc `OPTION_BUTTON`. |
| **Làm thế nào để thay đổi phông chữ hoặc màu sắc của nút?** | Sử dụng các phương thức `setFontName`, `setFontSize` và `setForeColor` trên đối tượng `Forms2OleControl`. |
| **Có cách nào để chèn nút vào tài liệu hiện có không?** | Tải tệp hiện có bằng `new Document("Existing.docx")` và sau đó thực hiện các bước chèn tương tự. |

## Các bước tiếp theo

- Khám phá các kỹ thuật **create word document java** để thêm bảng, hình ảnh và văn bản có định dạng.
- Kết hợp nút với macro VBA để thực hiện các hành động tùy chỉnh khi người dùng nhấp vào.
- Sử dụng tính năng mail‑merge của Aspose.Words để tạo thư cá nhân hoá có bao gồm các điều khiển ActiveX.
- Đối với giải pháp đa nền tảng, hãy cân nhắc sử dụng Content Controls (`StructuredDocumentTag`) thay vì ActiveX, chúng được hỗ trợ trong Word trên web.

---

Bằng cách làm theo hướng dẫn này, bạn đã biết cách **tạo một tài liệu Word trống**, **chèn một nút lệnh ActiveX**, và **đặt kích thước nút** bằng Java. Cách tiếp cận này hoạt động với bất kỳ JDK mới nào và cung cấp cho bạn quyền kiểm soát hoàn toàn qua chương trình đối với các tệp Word, cho phép tạo tài liệu tự động cho báo cáo, biểu mẫu và mẫu tương tác.

## Bạn Nên Học Gì Tiếp Theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên đều có các ví dụ mã hoàn chỉnh cùng giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Tạo tài liệu Word trống và thêm nút ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [Cách chèn nút lệnh vào tài liệu Word bằng Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [Cách tạo tài liệu Word trống với Aspose.Words cho Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}