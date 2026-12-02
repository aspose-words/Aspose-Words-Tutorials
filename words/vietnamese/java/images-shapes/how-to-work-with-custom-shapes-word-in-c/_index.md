---
category: general
date: 2026-12-01
description: Học cách sử dụng custom shapes trong Word bằng C# để chèn hình chữ nhật,
  nhóm nhiều hình lại và ẩn hình trong tài liệu Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: vi
lastmod: 2026-12-01
og_description: Custom shapes word trong C# cho phép bạn chèn hình chữ nhật, nhóm
  nhiều hình dạng và ẩn hình dạng Word chỉ với vài dòng mã.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Các hình dạng tùy chỉnh trong Word bằng C# – chèn, nhóm và ẩn hình dạng
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Cách làm việc với các hình dạng tùy chỉnh trong Word bằng C#
url: /vi/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách làm việc với custom shapes word trong C#

Nếu bạn cần làm việc với custom shapes word trong tệp .docx, hướng dẫn này sẽ chỉ cho bạn quy trình đầy đủ. Bạn sẽ học cách chèn hình chữ nhật, nhóm nhiều hình, và ẩn hình word bằng cách sử dụng Aspose.Words for .NET.

Việc tạo và quản lý các hình trong tài liệu Word thường cảm giác như một nhiệm vụ giao diện riêng biệt, nhưng việc điều khiển bằng mã cho phép bạn có kết quả lặp lại và tự động hoá. Hướng dẫn này bao phủ mọi thứ bạn cần, từ thiết lập dự án đến một ví dụ có thể chạy đầy đủ.

## Yêu cầu trước

* .NET 6.0 SDK hoặc phiên bản mới hơn đã được cài đặt  
* Visual Studio 2022 (hoặc bất kỳ IDE nào hỗ trợ .NET)  
* Giấy phép Aspose.Words for .NET (bản dùng thử miễn phí đủ cho việc thử nghiệm)  

Bạn cũng cần một tham chiếu tới gói NuGet `Aspose.Words`:

```bash
dotnet add package Aspose.Words
```

## Tạo custom shapes trong Word bằng C#

Bước đầu tiên là tạo một đối tượng `Document` mới và một `DocumentBuilder`. Builder cung cấp cho bạn các phương thức để đặt các hình bất kỳ vị trí nào trong tài liệu.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

Lớp `Document` đại diện cho toàn bộ tệp .docx, trong khi `DocumentBuilder` hoạt động như một con trỏ cho phép bạn thêm đoạn văn, bảng và các hình.

## Chèn hình chữ nhật

Để minh họa **insert rectangle shape**, gọi `InsertShape` với `ShapeType.Rectangle`. Phương thức này nhận loại hình và chiều rộng/chiều cao của nó tính bằng điểm (1 pt = 1/72 inch).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

Hình chữ nhật hiện đang nằm trên trang hiện tại. Bạn có thể di chuyển nó sau này bằng cách điều chỉnh các thuộc tính `Left` và `Top` nếu cần.

## Chèn hình ellipse (tùy chọn)

Một hình đi kèm phổ biến với hình chữ nhật là ellipse. Thêm ellipse tuân theo cùng một mẫu.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Cả hai hình đều là các đối tượng độc lập mà bạn có thể thao tác riêng lẻ.

## Nhóm nhiều hình

Khi bạn muốn xử lý một vài hình như một đơn vị duy nhất, bạn **how to group shapes** bằng cách tạo một `GroupShape`. Nhóm hoạt động như một container; bất kỳ biến đổi nào áp dụng cho nhóm đều ảnh hưởng tới tất cả các hình con.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

Ở thời điểm này, hình chữ nhật và ellipse đã **group multiple shapes** lại với nhau. Bạn có thể xoay, thay đổi kích thước, hoặc di chuyển toàn bộ nhóm như một khối.

## Ẩn một hình Word

Đôi khi bạn cần một hình tồn tại trong cấu trúc tài liệu nhưng không hiển thị cho người đọc. Thuộc tính `Hidden` thực hiện **hide word shape**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

Khi `Hidden` được đặt là `true`, hình sẽ không xuất hiện trong tài liệu đã render, nhưng vẫn tồn tại trong XML. Điều này hữu ích cho việc lưu trữ siêu dữ liệu hoặc các placeholder mà bạn sẽ hiển thị sau này bằng mã.

## Lưu tài liệu chứa các hình đã nhóm

Cuối cùng, ghi tài liệu ra đĩa. Tệp sẽ chứa nhóm ẩn, bạn có thể xác nhận bằng cách mở tài liệu trong Microsoft Word và bật “Show hidden text” (File → Options → Display).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

Chạy chương trình sẽ tạo ra `GroupedShapes.docx` trong thư mục output. Mở tệp sẽ không thấy bất kỳ hình nào vì nhóm đã bị ẩn, nhưng XML vẫn tham chiếu tới hình chữ nhật và ellipse.

![Ví dụ custom shapes word](https://example.com/images/custom-shapes-word.png "Ví dụ custom shapes word")

*Ảnh chụp màn hình minh họa nhóm ẩn (chỉ hiển thị khi bật văn bản ẩn).*

## Các biến thể phổ biến và trường hợp đặc biệt

### Thêm nhiều hơn hai hình

Bạn có thể thêm bất kỳ số lượng hình nào vào một `GroupShape`. Chỉ cần gọi `groupShape.AppendChild` cho mỗi hình mới. Lưu ý rằng mỗi hình con phải được tạo bằng cùng một instance của `DocumentBuilder`; nếu không, bạn sẽ nhận được `ArgumentException`.

### Thay đổi hiển thị sau khi lưu

Nếu bạn cần hiển thị lại một hình đã ẩn sau này, tải tài liệu, tìm nhóm và đặt `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Định vị các hình so với văn bản

Mặc định, các hình được chèn sẽ được neo vào đoạn văn nơi builder đang đứng. Để neo chúng vào một trang hoặc lề cụ thể, điều chỉnh các thuộc tính `RelativeHorizontalPosition` và `RelativeVerticalPosition`.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Tương thích với các phiên bản Word cũ hơn

Aspose.Words ghi định dạng Open XML hiện đại, mà Word 2007 và các phiên bản sau có thể đọc được. Nếu bạn cần hỗ trợ Word 2003, lưu tài liệu dưới dạng `.doc` thay vì `.docx`. Các API hình vẫn giữ nguyên.

## Mẹo thực tế

* **Pro tip:** Đặt `Shape.WrapType = WrapType.None` khi bạn muốn hình nổi trên văn bản mà không ảnh hưởng tới bố cục.  
* **Watch out for:** Thêm một hình vào một nhóm mà đã chứa cùng một instance hình sẽ gây ra `InvalidOperationException`. Luôn tạo một hình mới trước khi thêm vào.  
* **Performance note:** Nhóm nhiều hình có thể làm tăng kích thước tệp vì mỗi hình lưu geometry riêng. Nếu bạn chỉ cần một hợp chất hình ảnh, hãy cân nhắc vẽ một hình duy nhất với đường dẫn phức tạp thay vì dùng nhóm.

## Danh sách mã nguồn đầy đủ

Dưới đây là chương trình hoàn chỉnh, sẵn sàng chạy. Sao chép nó vào một dự án console mới, khôi phục gói NuGet, và thực thi.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

Chạy chương trình sẽ tạo ra `GroupedShapes.docx`. Mở tệp trong Word sẽ không thấy hình nào trừ khi bật hiển thị văn bản ẩn, xác nhận rằng **hide word shape** đã hoạt động như mong đợi.

## Kết luận

Bạn giờ đã biết cách sử dụng **custom shapes word** trong C# để chèn một hình chữ nhật, **group multiple shapes**, và **hide word shape** khi cần. Ví dụ đầy đủ minh họa một quy trình thực tế mà bạn có thể điều chỉnh cho các kịch bản tạo tài liệu phức tạp hơn, chẳng hạn như sơ đồ động, placeholder cho dữ liệu sau này, hoặc mẫu tương tác.

**Các bước tiếp theo**

* Khám phá các loại hình khác như `ShapeType.Polygon` hoặc `ShapeType.Line`.  
* Kết hợp các nhóm hình với content controls để tạo các mẫu có thể tái sử dụng.  
* Tìm hiểu cách xuất tài liệu ra PDF trong khi vẫn giữ nguyên các thuộc tính của hình.

Hãy tự do thử nghiệm với mã, điều chỉnh kích thước, hoặc thêm văn bản bên trong các hình. Thành thạo custom shapes word mở ra cánh cửa cho việc tự động hoá Word tinh vi vượt ra ngoài văn bản thuần. Chúc bạn lập trình vui!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng dựa trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create rectangle shape and group multiple shapes in C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [How to group shapes in Word using C# and Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}