---
category: general
date: 2026-12-31
description: Học cách tạo tài liệu Word trống, nhóm các hình dạng và ẩn chúng bằng
  Java. Hướng dẫn này đề cập đến việc nhóm và ẩn hình dạng trong Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: vi
lastmod: 2026-12-31
og_description: Tạo một tài liệu Word trống, nhóm các hình dạng và ẩn chúng bằng Java.
  Theo dõi hướng dẫn đầy đủ này để làm chủ việc xử lý hình dạng trong Aspose.Words.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Tạo tài liệu Word trống và quản lý các hình dạng trong Java – hướng dẫn
  từng bước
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
title: Cách tạo tài liệu Word trống và thao tác các hình dạng bằng Java
url: /vi/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Cách tạo tài liệu Word trống và thao tác với các hình dạng bằng Java

Nếu bạn cần **tạo tài liệu Word trống** mà sau này sẽ chứa các đồ họa tùy chỉnh, hướng dẫn này sẽ chỉ cho bạn cách thực hiện. Bạn sẽ thấy cách nhóm một vài đối tượng vẽ, ẩn toàn bộ nhóm, và cuối cùng lưu kết quả dưới dạng tệp `.docx`—tất cả đều bằng Java và Aspose.Words.

Ngoài mục tiêu chính, chúng ta sẽ đề cập đến **cách nhóm các hình dạng** và **cách ẩn các hình dạng** để chúng không hiển thị khi mở tài liệu. Khi kết thúc hướng dẫn, bạn sẽ có một đoạn mã có thể tái sử dụng và chèn vào bất kỳ dự án Java nào.

## Các điều kiện tiên quyết

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

| Yêu cầu | Lý do |
|-------------|--------|
| Java 17 trở lên | Các tính năng ngôn ngữ mới nhất và hiệu năng tốt hơn |
| Aspose.Words for Java 24.10 (hoặc mới hơn) | Cung cấp các API `Document`, `DocumentBuilder`, `GroupShape` và `Shape` được sử dụng trong ví dụ |
| Công cụ xây dựng Maven hoặc Gradle | Đơn giản hoá việc thêm phụ thuộc Aspose.Words |
| Một IDE như IntelliJ IDEA hoặc Eclipse | Để biên dịch và gỡ lỗi dễ dàng |

Thêm phụ thuộc Aspose.Words vào `pom.xml` nếu bạn dùng Maven:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Hoặc vào `build.gradle` cho Gradle:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## Bước 1: Tạo tài liệu Word trống

Bước đầu tiên là khởi tạo một đối tượng `Document` rỗng. Đối tượng này đại diện cho toàn bộ tệp Word và ban đầu không có nội dung nào.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Lý do quan trọng*: Một tài liệu trống cung cấp cho bạn một “canvas” sạch sẽ. `DocumentBuilder` giúp chèn các hình dạng, đoạn văn và các nút khác mà không cần phải di chuyển thủ công trong cây tài liệu.

## Bước 2: Chèn một group shape để chứa các đối tượng vẽ khác

Một **group shape** hoạt động như một container; bất kỳ hình dạng nào bạn thêm vào sẽ di chuyển và định dạng cùng nhau. Đây là phần cốt lõi của **cách nhóm các hình dạng** trong Aspose.Words.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Lý do quan trọng*: Nhóm các hình dạng hữu ích khi bạn muốn xử lý nhiều đồ họa như một đơn vị duy nhất—ví dụ, di chuyển logo và chú thích của nó cùng nhau.

## Bước 3: Thêm một hình chữ nhật vào trong nhóm

Bây giờ chúng ta tạo một hình chữ nhật, đặt kích thước và gắn nó vào nhóm đã tạo trước đó.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Lý do quan trọng*: Khi thêm hình chữ nhật vào `GroupShape`, nó sẽ kế thừa tính hiển thị và vị trí của nhóm. Bạn có thể thêm bao nhiêu hình dạng tùy ý—đường thẳng, hình ảnh, hộp văn bản—bằng cách sử dụng cùng một phương thức `appendChild`.

## Bước 4: Ẩn toàn bộ nhóm để không hiển thị khi mở tài liệu

Đôi khi bạn cần lưu trữ siêu dữ liệu hoặc các đồ họa placeholder mà nên ẩn cho đến bước tiếp theo. Đây là bản chất của **cách ẩn các hình dạng**.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Lý do quan trọng*: Đặt `Hidden` thành `true` đánh dấu nhóm là ẩn trong giao diện Word. Dữ liệu hình dạng vẫn tồn tại trong tệp, cho phép bạn bật lại nó bằng mã nếu cần.

## Bước 5: Lưu tài liệu vào đĩa

Cuối cùng, ghi tài liệu ra vị trí bạn muốn. Tệp sẽ chứa group shape đã ẩn.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Lý do quan trọng*: Việc lưu hoàn thiện mọi thay đổi. Thư mục `output` cần tồn tại hoặc bạn có thể tạo nó bằng mã `new File("output").mkdirs();`.

## Ví dụ đầy đủ, có thể chạy được

Kết hợp tất cả lại, dưới đây là một chương trình Java tự chứa mà bạn có thể biên dịch và chạy ngay.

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

**Kết quả mong đợi**

Khi mở `GroupShapeExample.docx` trong Microsoft Word, tài liệu sẽ trông hoàn toàn trống vì group shape đã bị ẩn. Nếu bạn kiểm tra tệp bằng “Selection Pane” của Word (`Home → Editing → Select → Selection Pane…`), bạn sẽ thấy một nhóm ẩn có tên “GroupShape”. Bỏ chọn biểu tượng mắt sẽ hiển thị hình chữ nhật.

## Các câu hỏi thường gặp và xử lý các trường hợp đặc biệt

| Câu hỏi | Trả lời |
|----------|--------|
| *Tôi có thể bật lại nhóm sau này không?* | Có. Lấy nhóm bằng `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` và gọi `setHidden(false)`. |
| *Nếu tôi cần nhiều hình dạng trong cùng một nhóm thì sao?* | Gọi `group.appendChild(otherShape)` cho mỗi hình dạng bổ sung. Tất cả các con sẽ chia sẻ tính hiển thị và biến đổi của nhóm. |
| *Cờ ẩn có ảnh hưởng đến việc in không?* | Các hình dạng ẩn **không** được in theo mặc định, giống như hành vi của Word. |
| *Có ảnh hưởng tới hiệu năng khi có nhiều nhóm ẩn không?* | Rất ít. Các nút ẩn vẫn là một phần của cây tài liệu, nhưng chúng không làm tăng thời gian render đáng kể. |
| *Tôi có thể đặt các thuộc tính khác (ví dụ, xoay) cho nhóm không?* | Chắc chắn. Sử dụng `group.setRotation(double angle)` hoặc `group.setLeft(double x)`, `group.setTop(double y)` để di chuyển hoặc xoay toàn bộ nhóm. |

## Mẹo chuyên nghiệp

- **Sử dụng tên mô tả**: Gán một tên có ý nghĩa cho nhóm (`group.setName("LogoGroup")`) để việc truy xuất sau này dễ dàng hơn.  
- **Ẩn/bật hàng loạt**: Nếu cần chuyển đổi hiển thị cho nhiều nhóm, hãy lặp qua chúng và đặt `Hidden` trong một vòng lặp để giảm số lần gọi API.  
- **Kết hợp với bookmark**: Ghép các nhóm ẩn với bookmark để tạo các mẫu tài liệu tương tác, có thể được bật lên dựa trên đầu vào của người dùng.

## Các bước tiếp theo

Bây giờ bạn đã thành thạo **tạo tài liệu Word trống**, **cách nhóm các hình dạng**, và **cách ẩn các hình dạng**, bạn có thể khám phá:

- Thêm hình ảnh vào group shape (`ShapeType.IMAGE`).  
- Áp dụng viền và màu nền cho các hình dạng để tạo giao diện sinh động hơn.  
- Sử dụng **Selection Pane** bằng mã để liệt kê tất cả các đối tượng ẩn.  
- Chuyển đổi `.docx` kết quả sang PDF trong khi giữ nguyên các yếu tố ẩn (dùng `doc.save("output.pdf")`).

Những mở rộng này cho phép bạn xây dựng các mẫu tài liệu phức tạp, trình tạo báo cáo tự động, và các thành phần UI dựa trên Word động.

---

*Bạn đã học cách tạo tài liệu Word trống, nhóm các đối tượng vẽ, ẩn chúng và lưu tệp bằng Java. Hãy tự do điều chỉnh mã cho các kịch bản tự động của riêng bạn, và chia sẻ kết quả trong phần bình luận!*

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, dựa trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên đều bao gồm mã mẫu đầy đủ với các giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách tạo tài liệu Word trống và nhóm các hình dạng trong Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [Cách tạo và chèn hình ellipse và rectangle vào trong group shape trong tài liệu Word bằng Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Tạo tài liệu Word bằng chương trình, thêm và ẩn một hình dạng trong Java bằng Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)