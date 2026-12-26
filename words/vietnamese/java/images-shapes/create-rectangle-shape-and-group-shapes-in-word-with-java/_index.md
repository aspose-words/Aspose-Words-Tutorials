---
category: general
date: 2026-12-20
description: Tạo hình chữ nhật trong tài liệu Word bằng Java, sau đó nhóm các hình
  trong Word, thêm hình đường, đặt màu nền và đặt màu đường viền.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: vi
lastmod: 2026-12-20
og_description: Tạo hình chữ nhật trong tài liệu Word bằng Java, sau đó nhóm các hình
  trong Word, thêm hình đường, đặt màu nền và đặt màu đường viền.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Tạo hình chữ nhật và nhóm các hình trong Word bằng Java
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
title: Create rectangle shape and group shapes in Word with Java
url: /vi/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tạo hình chữ nhật và nhóm các hình trong Word bằng Java

Nếu bạn cần **tạo hình chữ nhật** trong tài liệu Word bằng Java, hướng dẫn này sẽ chỉ cho bạn cách thực hiện. Bạn cũng sẽ học cách **nhóm các hình trong Word**, **thêm hình đường**, **đặt màu nền**, và **đặt màu đường viền**—tất cả trong một ví dụ có thể chạy ngay.

Làm việc với Word một cách lập trình thường giống như việc cân bằng nhiều đối tượng nhỏ. Bài học này loại bỏ sự đoán mò bằng cách hướng dẫn bạn từng bước, từ khởi tạo tài liệu đến lưu file cuối cùng. Khi hoàn thành, bạn sẽ có một file `.docx` chứa một hình chữ nhật và một đường, cả hai đều được bao trong một `GroupShape`.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn đã có:

* Java 17 (hoặc bất kỳ JDK mới nào) đã được cài đặt.
* Thư viện Aspose.Words for Java đã được thêm vào dự án của bạn (coordinates Maven Central: `com.aspose:aspose-words:23.12`).
* Kiến thức cơ bản về cú pháp Java và lập trình hướng đối tượng.

Không cần công cụ bổ sung nào; mã sẽ chạy trên bất kỳ nền tảng nào hỗ trợ Java.

## Bước 1: Tạo hình chữ nhật bằng DocumentBuilder

Nhiệm vụ đầu tiên là tạo một tài liệu trống và chèn một hình chữ nhật. Hình chữ nhật sẽ sau này trở thành một phần của nhóm hình.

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

*Lý do bước này quan trọng:* `DocumentBuilder` cung cấp API cấp cao để chèn các đối tượng trực tiếp vào luồng tài liệu. Bằng cách tạo một `GroupShape` trước, bạn đảm bảo cả hình chữ nhật và đường đều chia sẻ cùng một không gian tọa độ, giúp việc định vị sau này dự đoán được.

## Bước 2: Nhóm các hình trong Word bằng GroupShape

`GroupShape` hoạt động như một canvas có thể chứa nhiều hình con. Thêm hình chữ nhật vào nhóm giúp nó được tổ chức và cho phép thực hiện các biến đổi chung (ví dụ: di chuyển cả hai hình cùng lúc).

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

*Mẹo:* Điều chỉnh `setLeft` và `setTop` để đặt hình chữ nhật chính xác ở vị trí bạn muốn trong nhóm.

## Bước 3: Thêm hình đường vào nhóm

Bây giờ chúng ta chèn một đường sẽ chia sẻ cùng hệ thống tọa độ với hình chữ nhật. Điều này minh họa cách **thêm hình đường** vào một bộ sưu tập đã nhóm.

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

*Tại sao cách này hoạt động:* Hình dạng của một đường được xác định bởi chiều rộng và các thuộc tính `LineFormat`, không phải chiều cao. Bằng cách đặt chiều cao thành `0`, đường sẽ luôn nằm ngang hoàn hảo.

## Bước 4: Đặt màu nền cho hình chữ nhật

Một hình chữ nhật không có nền sẽ vô hình trên trang trắng. Sử dụng **set fill color** để làm nó nổi bật.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Ghi chú thực tế:* `java.awt.Color` cung cấp một loạt các màu được định nghĩa sẵn. Bạn cũng có thể tạo màu tùy chỉnh bằng `new Color(r, g, b)`.

## Bước 5: Đặt màu đường cho đường

Tương tự, một đường cần màu viền để có thể nhìn thấy. Bước này minh họa **set line color**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Mẹo:* `LineFormat` không chỉ điều khiển màu mà còn kiểu gạch, độ dày và đầu mũi. Hãy thử khám phá `setWeight`, `setDashStyle`, v.v., để tạo ra các hình ảnh phong phú hơn.

## Bước 6: Lưu tài liệu với các hình đã nhóm

Cuối cùng, ghi tài liệu ra đĩa. File kết quả sẽ chứa hình chữ nhật và đường, cả hai đều nằm trong một nhóm duy nhất.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Kết quả mong đợi:** Mở `GroupShapeDemo.docx` trong Microsoft Word sẽ hiển thị một hình chữ nhật màu xám nhạt và một đường ngang màu xanh, cả hai có thể chọn như một đối tượng đã nhóm. Bạn có thể di chuyển, thay đổi kích thước hoặc xoay chúng cùng nhau, rất hữu ích cho việc tạo các sơ đồ phức tạp bằng lập trình.

## Ví dụ đầy đủ, có thể chạy

Dưới đây là chương trình hoàn chỉnh không thiếu bất kỳ phần nào. Sao chép nó vào file `InsertGroupShapeDemo.java`, thêm phụ thuộc Aspose.Words, và chạy.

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

Chạy chương trình bằng:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

File `GroupShapeDemo.docx` được tạo sẽ nằm trong thư mục hiện tại.

## Các câu hỏi thường gặp và trường hợp đặc biệt

| Câu hỏi | Trả lời |
|----------|--------|
| **Tôi có thể thêm nhiều hơn hai hình không?** | Có. Gọi `group.appendChild(yourShape)` cho mỗi hình bổ sung. |
| **Nếu tôi cần một nhóm đã xoay thì sao?** | Sau khi tạo nhóm, sử dụng `group.setRotationAngle(angleInDegrees)` để xoay toàn bộ bộ sưu tập. |
| **Có giới hạn kích thước nhóm không?** | Kích thước nhóm được xác định bởi các tham số bạn truyền vào `insertGroupShape(width, height)`. Tăng các giá trị này nếu các hình của bạn vượt ra ngoài giới hạn hiện tại. |
| **Làm sao thay đổi viền của hình chữ nhật?** | Dùng `rectangle.getLineFormat().setColor(Color.BLACK)` và `rectangle.getLineFormat().setWeight(1.0)` để đặt màu và độ dày viền. |
| **Yêu cầu phiên bản Aspose.Words nào?** | Mã hoạt động với Aspose.Words for Java 23.12 trở lên; các phiên bản cũ hơn có thể có chữ ký phương thức khác. |

## Kết luận

Bạn đã học cách **tạo hình chữ nhật** trong tài liệu Word bằng Java, **nhóm các hình trong Word**, **thêm hình đường**, **đặt màu nền**, và **đặt màu đường viền**. Ví dụ toàn diện này cung cấp nền tảng vững chắc để xây dựng các tài liệu Word phong phú hơn bằng lập trình.

Tiếp theo, hãy khám phá:

* **Áp dụng văn bản vào các hình** (`Shape.setText`).
* **Sử dụng `ShapeType.OVAL` hoặc `ShapeType.PICTURE`** để đa dạng hoá hình ảnh.
* **Xuất tài liệu ra PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

Hãy thử nghiệm với các màu, kích thước và biến đổi nhóm khác nhau để phù hợp với nhu cầu báo cáo hoặc tạo sơ đồ của bạn. Chúc lập trình vui vẻ!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã trình bày trong bài này. Mỗi tài nguyên đều bao gồm mã mẫu đầy đủ và giải thích chi tiết từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Add rectangle shape and group shapes in Java](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create word document java – hide shape and set fill color](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}