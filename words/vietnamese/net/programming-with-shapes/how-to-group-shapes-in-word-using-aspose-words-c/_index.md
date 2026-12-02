---
category: general
date: 2026-12-01
description: Tìm hiểu cách nhóm các hình dạng trong Word bằng Aspose.Words C#. Hướng
  dẫn chi tiết này bao gồm việc tạo hình dạng, nhóm chúng và lưu tài liệu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: vi
lastmod: 2026-12-01
og_description: Cách nhóm các hình dạng trong Word bằng Aspose.Words C#. Theo dõi
  hướng dẫn này để tạo hình chữ nhật, hình tròn và nhóm chúng một cách lập trình.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Cách nhóm các hình dạng trong Word bằng Aspose.Words – hướng dẫn C# đầy
  đủ
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Cách nhóm các hình dạng trong Word bằng Aspose.Words C#
url: /vi/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách nhóm các hình dạng trong Word bằng Aspose.Words C#

Nếu bạn cần **cách nhóm các hình dạng trong Word** cho báo cáo, tờ rơi hoặc tài liệu tự động, hướng dẫn này cung cấp cho bạn một giải pháp sẵn sàng chạy. Sử dụng Aspose.Words C# API, bạn có thể tạo bất kỳ kết hợp nào của hình chữ nhật, hình elip hoặc các bản vẽ tùy chỉnh và sau đó gộp chúng thành một shape nhóm duy nhất hoạt động như một đơn vị.

Nhóm các hình dạng giúp đơn giản hoá việc định vị, thay đổi kích thước và áp dụng định dạng chung — chính xác như khi bạn tự chọn nhiều đối tượng trong giao diện Word. Trong các phần tiếp theo, chúng tôi sẽ hướng dẫn từng bước, giải thích lý do mỗi lệnh quan trọng và trình bày mã hoàn chỉnh, có thể chạy được.

Bạn cũng sẽ thấy tính năng **Aspose.Words shape grouping** tích hợp như thế nào với **C# Word shape API**, cách sử dụng **phương thức InsertGroupShape**, và những lưu ý cho các trường hợp đặc biệt như nhóm lồng nhau hoặc các định dạng tài liệu khác nhau.

## Yêu cầu trước

* .NET 6.0 (hoặc phiên bản mới hơn) đã được cài đặt – Aspose.Words hỗ trợ .NET Standard 2.0+.
* Giấy phép Aspose.Words hợp lệ (hoặc khóa đánh giá miễn phí) để tránh watermark.
* Visual Studio 2022 (hoặc bất kỳ IDE C# nào) để biên dịch và chạy mẫu.
* Kiến thức cơ bản về cú pháp C# và mô hình đối tượng Word.

Không cần thêm bất kỳ gói NuGet nào ngoài `Aspose.Words`.

## Bước 1: Thiết lập dự án và nhập namespace

Tạo một dự án console mới và thêm gói Aspose.Words:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Tiếp theo mở `Program.cs` và thêm các chỉ thị `using` cần thiết:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Những namespace này cung cấp **C# Word shape API** cho phép bạn tạo, định vị và nhóm các shape.

## Bước 2: Tạo tài liệu trống và DocumentBuilder

`Document` đại diện cho tệp Word, trong khi `DocumentBuilder` cung cấp giao diện fluent để chèn nội dung.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Tại sao điều này quan trọng*: Builder theo dõi vị trí chèn, vì vậy bất kỳ shape nào bạn thêm sẽ xuất hiện tại vị trí con trỏ hiện tại.

## Bước 3: Định nghĩa các shape riêng lẻ

### 3.1 Shape hình chữ nhật

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 Shape hình tròn (elip)

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*Tại sao điều này quan trọng*: Thiết lập `Left` định vị hình tròn tương đối với gốc của hình chữ nhật, điều này quyết định cách hai shape chồng lên nhau khi chúng được nhóm.

## Bước 4: Nhóm các shape lại với nhau

Aspose.Words cung cấp phương thức `InsertGroupShape`, nhận một mảng các đối tượng `Shape` và trả về một `Shape` cha mới chứa chúng.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Những gì nhóm thực hiện

* Tất cả các shape con di chuyển cùng nhau khi bạn kéo nhóm trong Word.
* Thay đổi kích thước nhóm sẽ tỉ lệ thu phóng mỗi shape con.
* Bạn vẫn có thể truy cập các thành viên riêng lẻ qua `group.GetChildNodes(NodeType.Shape, true)` nếu cần kiểm soát chi tiết sau này.

## Bước 5: Lưu tài liệu

Cuối cùng, ghi tài liệu ra đĩa. Bạn có thể chọn bất kỳ định dạng nào được hỗ trợ (`.docx`, `.pdf`, `.html`, v.v.). Ở đây chúng tôi lưu dưới dạng tài liệu Word:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

Khi bạn mở `GroupShapeExample.docx` trong Microsoft Word, bạn sẽ thấy một hình chữ nhật với một hình tròn chồng lên một phần, cả hai được khóa trong một nhóm duy nhất.

## Ví dụ đầy đủ, có thể chạy

Dưới đây là chương trình hoàn chỉnh mà bạn có thể sao chép, dán và chạy mà không cần chỉnh sửa (ngoại trừ giấy phép nếu bạn có).

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### Kết quả mong đợi

Chạy chương trình sẽ in ra một dòng xác nhận như sau:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

Mở file `.docx` đã tạo sẽ hiển thị các shape đã được nhóm chính xác như mô tả.

## Các câu hỏi thường gặp và xử lý các trường hợp đặc biệt

| Question | Answer |
|----------|--------|
| **Tôi có thể nhóm nhiều hơn hai shape không?** | Có. Chuyển bất kỳ số lượng đối tượng `Shape` nào vào `InsertGroupShape`. |
| **Nếu tôi cần nhóm lồng nhau thì sao?** | Tạo một nhóm, sau đó coi nhóm đó như một shape và truyền nó vào một lời gọi `InsertGroupShape` khác. |
| **Nhóm có hoạt động trong các phiên bản Word cũ hơn (ví dụ, Word 2003) không?** | Aspose.Words lưu nhóm bằng schema Office Open XML, được hỗ trợ bởi Word 2007+. Đối với các tệp `.doc` cũ, bạn phải chuyển đổi tài liệu sang định dạng mới hơn trước. |
| **Làm thế nào để bỏ nhóm (ungroup) bằng lập trình?** | Duyệt qua `group.GetChildNodes(NodeType.Shape, true)` và chèn mỗi child trở lại tài liệu, sau đó xóa shape nhóm. |
| **Có ảnh hưởng tới hiệu năng khi có nhiều nhóm không?** | Việc nhóm bản thân nó không tốn tài nguyên; các vấn đề hiệu năng chỉ xuất hiện khi xử lý hàng ngàn shape, lúc đó bạn nên cân nhắc đơn giản hoá bố cục. |

## Mẹo chuyên nghiệp để nhóm shape một cách vững chắc

* **Đặt `WrapType`** cho mỗi shape con nếu bạn cần hành vi bao text cụ thể sau khi nhóm.
* **Sử dụng `RelativeHorizontalPosition`** và `RelativeVerticalPosition` để làm cho nhóm phản hồi với lề trang hoặc cột.
* **Áp dụng màu nền trong suốt** (`FillColor = System.Drawing.Color.Transparent`) cho nhóm nếu bạn không muốn màu nền ảnh hưởng đến nội dung phía dưới.
* **Cấp phép sớm**: Gọi `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` trước khi tạo bất kỳ tài liệu nào để tránh watermark đánh giá.

## Kết luận

Trong tutorial này, bạn đã học **cách nhóm các shape trong Word** bằng thư viện Aspose.Words C#. Chúng tôi đã trình bày cách tạo các shape riêng lẻ, định vị chúng, sử dụng **phương thức InsertGroupShape**, và lưu kết quả. Với mã đã cung cấp, bạn có thể tự động hoá việc tạo sơ đồ phức tạp, tạo mẫu thương hiệu, hoặc xây dựng báo cáo động giữ các đồ họa liên quan trong cùng một nhóm.

Tiếp theo, khám phá các chủ đề liên quan như **thêm văn bản vào shape đã nhóm**, **áp dụng hiệu ứng hoạt hình**, hoặc **xuất tài liệu đã nhóm ra PDF** — tất cả đều có thể thực hiện bằng **API Aspose.Words shape grouping**.

Chúc lập trình vui vẻ, và hãy thoải mái thử nghiệm các shape, màu sắc và cấu trúc nhóm khác nhau để phù hợp với nhu cầu tự động hoá tài liệu của bạn!

## Bạn Nên Học Gì Tiếp Theo?

Dưới đây là các tutorial liên quan chặt chẽ, xây dựng trên các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoạt động đầy đủ với hướng dẫn từng bước, giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}