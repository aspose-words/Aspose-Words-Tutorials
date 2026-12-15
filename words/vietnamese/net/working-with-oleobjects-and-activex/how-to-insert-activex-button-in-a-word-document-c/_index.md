---
category: general
date: 2026-11-28
description: Học cách chèn nút lệnh ActiveX vào tài liệu Word bằng C#. Thêm nút lệnh,
  đặt chú thích cho nút và tạo nút tương tác với Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: vi
lastmod: 2026-11-28
og_description: Cách chèn nút lệnh ActiveX vào tài liệu Word bằng C#. Tham khảo hướng
  dẫn từng bước để thêm nút, đặt chú thích và tạo nút tương tác.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Cách chèn nút ActiveX vào tài liệu Word (C#) – hướng dẫn đầy đủ
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: Cách chèn nút ActiveX vào tài liệu Word (C#)
url: /vi/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách chèn nút ActiveX vào tài liệu Word (C#)

Nếu bạn cần biết **cách chèn ActiveX** vào tệp Word, hướng dẫn này sẽ chỉ cho bạn các bước chính xác với Aspose.Words cho .NET. Bạn sẽ **thêm nút lệnh**, **đặt chú thích cho nút**, và **tạo nút tương tác** hoạt động khi tài liệu được mở.

Việc tạo một nút tương tác trong tài liệu Word hữu ích cho các biểu mẫu, mẫu tài liệu, hoặc bất kỳ kịch bản nào mà người dùng cuối phải kích hoạt macro hoặc hành động bên ngoài. Các phần sau sẽ hướng dẫn chi tiết, từ thiết lập dự án đến kiểm tra tệp *.docx* cuối cùng.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

- .NET 6.0 SDK hoặc phiên bản mới hơn đã được cài đặt  
- Visual Studio 2022 (hoặc bất kỳ IDE nào hỗ trợ C#)  
- Giấy phép Aspose.Words cho .NET hợp lệ (bản dùng thử miễn phí đủ cho việc đánh giá)  
- Kiến thức cơ bản về C# và các khái niệm tài liệu Word  

Không cần thêm bất kỳ gói NuGet nào ngoài **Aspose.Words**.

## Bước 1: Thiết lập Aspose.Words trong dự án của bạn

1. Tạo một dự án console mới:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Thêm gói Aspose.Words:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Mở tệp `Program.cs` được tạo; bạn sẽ viết toàn bộ mã ở đây để đơn giản.

> **Mẹo chuyên nghiệp:** Nếu bạn có giấy phép trả phí, gọi `License license = new License(); license.SetLicense("Aspose.Words.lic");` ở đầu phương thức `Main` để tránh dấu nước bản dùng thử.

## Bước 2: Tạo tài liệu trống mới

Phần đầu tiên của **cách chèn ActiveX** là có một đối tượng `Document` để làm việc.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` định vị con trỏ, chèn văn bản, hình ảnh và, quan trọng nhất đối với chúng ta, các điều khiển ActiveX.

## Bước 3: Thêm nút lệnh (bước “add command button”)

Các điều khiển ActiveX được chèn thông qua phương thức `InsertForms2OleControl`. Ở đây chúng ta đặt một **nút lệnh** tại vị trí cụ thể trên trang.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

Giá trị enum `OleControlType.CommandButton` cho Aspose.Words biết tạo một nút có thể phát sinh sự kiện click khi tài liệu được mở trong Word.

## Bước 4: Đặt chú thích cho nút (bước “set button caption”)

Một nút không có nhãn sẽ gây nhầm lẫn. Sử dụng thuộc tính `Caption` để xác định văn bản người dùng sẽ thấy.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

Bạn cũng có thể điều chỉnh các thuộc tính hiển thị khác như `ForeColor`, `BackColor`, hoặc `Font`. Những thuộc tính này là một phần của lớp `Forms2OleControl` và hoạt động giống các điều khiển WinForms tiêu chuẩn.

## Bước 5: Lưu tài liệu chứa nút

Bây giờ nút đã được cấu hình, hãy lưu tài liệu ra đĩa.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

Khi bạn mở `CommandButton.docx` trong Microsoft Word, sẽ thấy một nút có thể nhấp với nhãn **Click Me!**. Nếu cài đặt bảo mật macro cho phép, việc nhấp nút sẽ kích hoạt hành động mặc định (bạn có thể gán nó cho một macro VBA sau này).

## Bước 6: Tạo nút tương tác – kiểm tra kết quả

Để xác nhận nút thực sự tương tác:

1. Mở tệp đã lưu trong Microsoft Word.  
2. Nếu **Design Mode** (Chế độ thiết kế) bị tắt, bạn sẽ thấy một nút bình thường có thể nhấp.  
3. Chuyển sang **Design Mode** (Developer → Design Mode) để chỉnh sửa thuộc tính hoặc gán macro.

> **Tại sao lại hoạt động:** Điều khiển ActiveX được lưu dưới dạng đối tượng OLE trong gói *.docx*. Word giải mã dữ liệu OLE và hiển thị điều khiển tại thời gian chạy, cung cấp cho bạn một thành phần UI sống động, tương tác.

## Những lỗi thường gặp khi học cách chèn ActiveX

| Triệu chứng | Nguyên nhân | Giải pháp |
|-------------|-------------|-----------|
| Nút không hiển thị trong Word | Tọa độ hình chữ nhật nằm ngoài lề trang | Sử dụng `builder.PageSetup` để lấy kích thước trang và giữ hình chữ nhật bên trong chúng |
| Chú thích rỗng | Thuộc tính `Caption` được đặt sau khi lưu tài liệu | Luôn đặt `Caption` **trước** khi gọi `doc.Save` |
| Cảnh báo bảo mật khi mở | Cài đặt bảo mật macro/ActiveX của Word | Hướng dẫn người dùng bật điều khiển ActiveX cho vị trí tài liệu, hoặc ký số tài liệu |
| Điều khiển bị biến dạng | Tỷ lệ chiều rộng/chiều cao không đúng | Điều chỉnh giá trị `RectangleF` để duy trì tỷ lệ phù hợp (ví dụ, 120 × 30 điểm) |

## Mã nguồn hoàn chỉnh – tạo nút trong tài liệu Word trong một file

Dưới đây là chương trình đầy đủ, có thể chạy được, minh họa **cách chèn ActiveX**, **thêm nút lệnh**, **đặt chú thích cho nút**, và **tạo nút tương tác**. Lưu lại dưới tên `Program.cs` và chạy `dotnet run`.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**Kết quả mong đợi:** Sau khi chạy chương trình, console sẽ in ra đường dẫn tệp, và khi mở `CommandButton.docx` sẽ thấy một nút có nhãn **Click Me!** được đặt cách mép trái và trên 100 pt.

## Mở rộng giải pháp – các bước tiếp theo

Bây giờ bạn đã biết **cách chèn ActiveX** và có ví dụ **tạo nút trong tài liệu Word** hoạt động, bạn có thể khám phá:

- **Gán macro VBA** cho nút (`commandButton.OnClick = "MyMacro"` qua trình chỉnh sửa macro của Word)  
- **Thêm các điều khiển ActiveX khác** như `CheckBox`, `ComboBox`, hoặc `TextBox` (thay đổi enum `OleControlType`)  
- **Tùy chỉnh giao diện nút**  

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong bài viết này. Mỗi tài nguyên bao gồm mã mẫu đầy đủ và giải thích chi tiết từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [How to add ActiveX button in a Word document with Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Create Word Document with ActiveX Button – C# Guide](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}