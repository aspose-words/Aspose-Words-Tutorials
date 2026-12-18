---
category: general
date: 2026-11-28
description: Chèn hình dạng bằng DocumentBuilder trong C# để tạo các hình dạng nhóm
  trong tệp DOCX. Thực hiện theo hướng dẫn chi tiết từng bước của Aspose.Words kèm
  mã nguồn đầy đủ.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: vi
lastmod: 2026-11-28
og_description: Chèn hình dạng bằng DocumentBuilder trong C# để tạo các hình chữ nhật
  nhóm trong tệp DOCX. Tìm hiểu toàn bộ mã, lý do mỗi bước quan trọng và cách mở rộng
  nó.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Chèn hình bằng DocumentBuilder trong C# – hướng dẫn chi tiết
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: Cách chèn hình dạng bằng DocumentBuilder trong C#
url: /vi/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách chèn hình dạng bằng DocumentBuilder trong C#

Nếu bạn cần **insert shape using DocumentBuilder** trong một tệp .docx, hướng dẫn này sẽ chỉ cho bạn cách thực hiện chính xác với Aspose.Words for .NET. Dù bạn đang tạo hợp đồng, báo cáo, hay sơ đồ tùy chỉnh, bạn sẽ học cách tạo một group shape, thêm một rectangle, và lưu kết quả—tất cả trong vài dòng C# ngắn gọn.

Làm việc với các hình dạng trở nên đơn giản ngay khi bạn hiểu mối quan hệ giữa **DocumentBuilder**, **GroupShape**, và các đối tượng **Rectangle shape** riêng lẻ. Khi kết thúc hướng dẫn này, bạn sẽ có một đoạn mã có thể tái sử dụng, hiểu lý do mỗi lời gọi cần thiết, và sẵn sàng điều chỉnh mẫu cho các loại hình dạng khác.

## Các yêu cầu trước

Trước khi bắt đầu, hãy đảm bảo bạn có:

* .NET 6.0 (hoặc mới hơn) đã được cài đặt.
* Giấy phép Aspose.Words for .NET hợp lệ hoặc giấy phép đánh giá tạm thời.
* Kiến thức cơ bản về C# và Visual Studio (hoặc bất kỳ IDE nào bạn ưa thích).

Không cần thêm bất kỳ gói NuGet nào ngoài `Aspose.Words`.

## Nội dung hướng dẫn

* Tạo một `Document` trống và một `DocumentBuilder`.
* Chèn một **group shape** hoạt động như một container.
* Thêm một **rectangle shape** vào container.
* Lưu tài liệu ra đĩa.
* Mở rộng mẫu để áp dụng cho các loại hình dạng khác.

Bạn sẽ thấy chương trình hoàn chỉnh, có thể chạy được và một phần thảo luận ngắn về mục đích của mỗi bước.

## Bước 1: Thiết lập dự án và nhập không gian tên

Tạo một dự án console mới và thêm tham chiếu Aspose.Words:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

Trong `Program.cs` nhập các không gian tên cần thiết:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Các không gian tên này cung cấp cho bạn quyền truy cập vào `Document`, `DocumentBuilder`, và các lớp liên quan đến shape cần thiết cho **C# shape insertion**.

## Bước 2: Khởi tạo tài liệu và DocumentBuilder

Điều đầu tiên bạn làm khi muốn **insert shape using DocumentBuilder** là tạo một `Document` trống và gắn một `DocumentBuilder` vào nó. Builder cung cấp các phương thức fluent để thêm nội dung, bao gồm cả các shape.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Lý do quan trọng*: `Document` đại diện cho toàn bộ tệp Word trong bộ nhớ. `DocumentBuilder` là API chính để điền nội dung vào tài liệu đó. Không có builder, bạn không thể gọi `InsertShape` hay `InsertGroupShape`.

## Bước 3: Chèn một group shape làm container

Một **group shape** nhóm nhiều đối tượng vẽ lại để chúng di chuyển và thay đổi kích thước cùng nhau. Điều này hữu ích cho các sơ đồ tổng hợp hoặc khi bạn muốn xử lý nhiều shape như một đơn vị duy nhất.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` trả về một đối tượng `GroupShape` được đặt tại vị trí con trỏ hiện tại. Bạn có thể sau này điều chỉnh kích thước, vị trí hoặc góc quay của nó.

## Bước 4: Chèn một rectangle shape và thêm vào group

Bây giờ chúng ta thêm một **rectangle shape**—một trong những loại shape phổ biến nhất. Bạn có thể thay `ShapeType.RECTANGLE` bằng bất kỳ `ShapeType` nào khác (ví dụ, `ELLIPSE`, `POLYLINE`) để tạo các đồ họa khác nhau.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Lý do chúng ta dùng `AppendChild`*: Rectangle được tạo trong story chính của tài liệu, nhưng chúng ta muốn nó thuộc về group. `AppendChild` di chuyển rectangle vào bộ sưu tập nội bộ của group, đảm bảo nó kế thừa các biến đổi của group.

Bạn cũng có thể đặt màu nền, kiểu đường viền, hoặc văn bản bên trong rectangle:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Các thiết lập tùy chọn này minh họa cách tùy chỉnh giao diện của shape.

## Bước 5: Lưu tài liệu

Cuối cùng, ghi tài liệu ra đĩa. Phương thức `Save` tự động ghi tệp DOCX, bao gồm tất cả các shape đã được nhóm.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Khi bạn mở tệp đã tạo trong Microsoft Word, bạn sẽ thấy một đối tượng nhóm duy nhất chứa một rectangle màu xanh nhạt có nhãn “Demo”.

## Ví dụ đầy đủ, có thể chạy

Dưới đây là chương trình hoàn chỉnh mà bạn có thể sao chép, dán và chạy. Nó bao gồm tất cả các bước ở trên cùng với một vài chú thích hữu ích.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### Kết quả mong đợi

Chạy chương trình sẽ tạo ra `GroupShape.docx`. Mở tệp sẽ hiển thị:

* Một **group shape** duy nhất chứa một **rectangle shape**.
* Rectangle có kích thước 100 pt × 50 pt, nền màu xanh nhạt, viền màu xanh đậm và văn bản “Demo”.
* Group có thể được chọn toàn bộ và thay đổi kích thước hoặc xoay, ảnh hưởng đồng đều tới rectangle.

## Mở rộng mẫu

### Thêm nhiều shape

Bạn có thể thêm các shape bổ sung (ví dụ, `ShapeType.Ellipse`) vào cùng một `GroupShape`:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Thay đổi vị trí của group

Sau khi thêm tất cả các shape con, bạn có thể muốn di chuyển toàn bộ group:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Sử dụng các loại shape khác

Aspose.Words hỗ trợ nhiều giá trị `ShapeType`, chẳng hạn `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Thay `ShapeType.Rectangle` bằng bất kỳ thành viên enum nào khác để có các hình ảnh khác nhau.

## Những lỗi thường gặp và mẹo chuyên nghiệp

| Vấn đề | Nguyên nhân | Cách khắc phục |
|-------|-------------|----------------|
| Shapes xuất hiện ở trang sai | Con trỏ của builder đã di chuyển trước khi chèn group | Gọi `builder.MoveToDocumentEnd()` hoặc đặt `builder.CurrentParagraph` trước `InsertGroupShape`. |
| Group không chứa shape | Bạn đã gọi `InsertShape` sau group nhưng quên `AppendChild` | Luôn luôn dùng `groupShape.AppendChild(shape)` để gắn shape vào group. |
| Tệp lưu bị hỏng | Thiếu giấy phép dẫn đến watermark đánh giá cắt ngắn tệp | Áp dụng giấy phép hợp lệ (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Kết luận

Bây giờ bạn đã biết cách **insert shape using DocumentBuilder** để xây dựng đồ họa nhóm trong tài liệu Word bằng C#. Giải pháp hoàn chỉnh tạo ra một `GroupShape`, thêm một `Rectangle shape`, tùy chỉnh giao diện và lưu tệp. Từ đây, bạn có thể thử nghiệm các loại shape khác, nhiều group, hoặc vị trí động để đáp ứng nhu cầu tạo tài liệu của mình.

---

*Bước tiếp theo*: Khám phá các biến đổi của **group shape** (xoay, thu phóng), nhúng **pictures** vào trong group, hoặc tạo các sơ đồ dạng luồng bằng cách kết hợp nhiều shape. Tất cả đều dựa trên các nguyên tắc cơ bản của **Aspose.Words DocumentBuilder** được trình bày ở đây.

## Bạn Nên Học Gì Tiếp Theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với các giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Insert Content Using DocumentBuilder in Aspose.Words for .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}