---
category: general
date: 2026-12-20
description: Cách tạo biểu đồ tròn trong Word bằng Java. Hãy làm theo hướng dẫn chi
  tiết từng bước để chèn và định dạng biểu đồ tròn với Aspose.Words, bao gồm cả việc
  nổ các lát bánh.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: vi
lastmod: 2026-12-20
og_description: Cách tạo biểu đồ tròn trong Word bằng Java. Hướng dẫn này sẽ chỉ cho
  bạn cách chèn và định dạng biểu đồ tròn với Aspose.Words, bao gồm việc tách một
  lát.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Create a pie chart in Word with Java – step‑by‑step guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: How to create pie chart in Word using Java
url: /vi/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách tạo biểu đồ tròn trong Word bằng Java

Cách tạo biểu đồ tròn trong Word bằng Java là một yêu cầu phổ biến khi bạn tạo báo cáo hoặc bảng điều khiển một cách tự động. Trong hướng dẫn này, bạn sẽ học cách chèn biểu đồ tròn vào tài liệu Word bằng **Aspose.Words for Java**, định dạng nó và nhấn mạnh một lát cắt bằng cách đặt khoảng cách nổ (explosion distance).

Bạn sẽ có được một tệp `.docx` chứa biểu đồ tròn đã được định dạng hoàn chỉnh, sẵn sàng mở trong Microsoft Word hoặc bất kỳ trình xem tương thích nào. Không cần chỉnh sửa thủ công sau khi mã chạy. Hướng dẫn giả định bạn có kiến thức cơ bản về Java và đã cài đặt phiên bản Aspose.Words mới (24.10 trở lên).

## Những gì bạn cần

* Java 17 (hoặc bất kỳ JDK nào được hỗ trợ)
* Aspose.Words for Java 24.10+ – phương thức `setExplosion` được thêm vào trong phiên bản này
* Một IDE hoặc công cụ xây dựng (Maven/Gradle) để quản lý JAR Aspose.Words
* Quyền ghi vào thư mục đầu ra nơi tệp Word sẽ được lưu

## Bước 1: Cài đặt Aspose.Words cho Java

Thêm phụ thuộc Aspose.Words vào dự án của bạn. Nếu bạn dùng Maven, chèn đoạn mã sau vào `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Đối với Gradle, thêm:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

Sau khi thư viện đã có trong classpath, bạn có thể import các lớp cần thiết:

```java
import com.aspose.words.*;
```

> **Mẹo chuyên nghiệp:** Giữ JAR Aspose.Words trong classpath khi chạy; nếu không các lớp `DocumentBuilder` và `Chart` sẽ không được tìm thấy.

## Bước 2: Tạo tài liệu Word trống

Đối tượng `Document` đại diện cho toàn bộ gói `.docx`. Bắt đầu với một tài liệu rỗng cho phép bạn kiểm soát hoàn toàn nội dung sẽ thêm vào.

```java
// Create a new blank document
Document document = new Document();
```

Hàm khởi tạo `Document` tạo ra một biểu diễn trong bộ nhớ của tệp Word. Không có I/O tệp nào xảy ra ở bước này, vì vậy thao tác nhanh và an toàn.

## Bước 3: Lấy DocumentBuilder để thêm nội dung

`DocumentBuilder` là API chính để chèn văn bản, bảng và biểu đồ. Nó hoạt động như một con trỏ di chuyển trong tài liệu.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

Builder tự động được đặt ở đầu phần đầu tiên, sẵn sàng cho lệnh chèn tiếp theo.

## Bước 4: Chèn biểu đồ tròn với kích thước cụ thể

Aspose.Words cung cấp phương thức `insertChart`, tạo một biểu đồ với `ChartType` yêu cầu. Phương thức trả về một đối tượng `Chart` mà bạn có thể tùy chỉnh thêm.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Tại sao lại chọn kích thước này?* Độ rộng 400 pt (~5.5 in) và chiều cao 300 pt (~4.2 in) tạo ra biểu đồ vừa vặn trên trang A4 hoặc Letter tiêu chuẩn mà không cần thu phóng thêm.

## Bước 5: Nhấn mạnh một lát cắt bằng cách đặt khoảng cách nổ

Thuộc tính `Explosion` kéo một lát cắt ra khỏi trung tâm của biểu đồ tròn, thu hút ánh nhìn của người đọc tới phần đó. Tính năng này được giới thiệu trong Aspose.Words 24.10, vì vậy hãy chắc chắn bạn đang dùng phiên bản này hoặc mới hơn.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Cách hoạt động:* `getSeries()` trả về một tập hợp các chuỗi dữ liệu; biểu đồ tròn thường chỉ có một chuỗi. `setExplosion(15)` di chuyển lát cắt 15 pt ra ngoài, tạo hiệu ứng nổi bật.

### Các tùy chọn định dạng bổ sung (tùy chọn)

Bạn có thể tùy chỉnh biểu đồ hơn nữa bằng cách truy cập các đối tượng `ChartData` và `ChartTitle`:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

Các lời gọi này không bắt buộc cho kịch bản cơ bản “cách tạo biểu đồ tròn trong word”, nhưng chúng minh họa tính linh hoạt của **API biểu đồ trong tài liệu Word**.

## Bước 6: Lưu tài liệu chứa biểu đồ tròn đã định dạng

Cuối cùng, ghi tài liệu ra đĩa. Chọn vị trí mà quá trình Java của bạn có quyền ghi.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

Khi bạn mở `PieChart.docx` trong Microsoft Word, sẽ thấy một biểu đồ tròn với lát cắt đầu tiên được nổ ra 15 pt, có tiêu đề và nhãn dữ liệu nếu bạn đã thêm chúng.

## Xác minh kết quả

1. Mở tệp đã tạo trong Word.  
2. Xác nhận biểu đồ hiển thị với kích thước mong muốn (≈5.5 × 4.2 inch).  
3. Kiểm tra lát cắt đầu tiên có tách ra rõ ràng (hiệu ứng nổ).  
4. Nếu bạn đã thêm tiêu đề hoặc nhãn dữ liệu, xác nhận chúng hiển thị đúng.

Nếu biểu đồ không xuất hiện hoặc lát cắt không bị nổ, hãy kiểm tra lại rằng bạn đang dùng Aspose.Words 24.10+ và lời gọi `setExplosion` được thực thi sau khi biểu đồ được tạo.

## Những lỗi thường gặp và cách tránh

| Vấn đề | Nguyên nhân | Cách khắc phục |
|-------|-------------|----------------|
| `NoSuchMethodError` cho `setExplosion` | Dùng phiên bản Aspose.Words cũ hơn | Nâng cấp lên 24.10 hoặc mới hơn |
| Biểu đồ hiển thị trống | Chưa thêm chuỗi dữ liệu hoặc chuỗi rỗng | Điền ít nhất một điểm dữ liệu vào chuỗi trước khi gọi `setExplosion` |
| Không tìm thấy tệp khi lưu | Thư mục đầu ra không tồn tại hoặc thiếu quyền ghi | Tạo thư mục (`new File("output").mkdirs()`) hoặc chọn đường dẫn có quyền ghi |
| Kích thước biểu đồ quá lớn so với trang | Độ rộng/chiều cao vượt quá lề trang | Giảm kích thước (ví dụ: 350 × 250 pt) hoặc điều chỉnh lề trang |

## Ví dụ đầy đủ, có thể chạy



## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích chi tiết từng bước, giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [How to explode pie slice in Java – Aspose.Words chart tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [How to create pie chart in Word and save docx as PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [How to insert a pie chart into a Word document using Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}