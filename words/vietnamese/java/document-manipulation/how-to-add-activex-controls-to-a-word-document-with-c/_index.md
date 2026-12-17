---
category: general
date: 2026-11-28
description: Tìm hiểu cách thêm điều khiển ActiveX trong C# — chèn điều khiển ActiveX,
  thêm nút lệnh và lưu tài liệu dưới dạng DOCX. Hướng dẫn từng bước cho các tệp Word
  tương tác.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: vi
lastmod: 2026-11-28
og_description: Cách thêm điều khiển ActiveX trong C# — chèn điều khiển ActiveX, thêm
  nút lệnh và lưu tài liệu dưới dạng DOCX. Hãy theo dõi hướng dẫn đầy đủ này để tạo
  các tệp Word tương tác.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Cách thêm điều khiển ActiveX vào tài liệu Word bằng C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: Cách thêm điều khiển ActiveX vào tài liệu Word bằng C#
url: /vi/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách thêm điều khiển ActiveX vào tài liệu Word bằng C#

Nếu bạn cần **how to add activex** vào một tệp Microsoft Word, hướng dẫn này sẽ cho bạn các bước chính xác. Bạn sẽ thấy cách chèn một điều khiển ActiveX, thêm một nút lệnh, và cuối cùng **save document as docx** mà không rời khỏi IDE.

Thêm một nút tương tác vào tài liệu Word là một yêu cầu phổ biến khi bạn muốn người dùng kích hoạt macro hoặc quy trình bên ngoài trực tiếp từ tệp. Trong các phần dưới đây, chúng tôi sẽ bao phủ mọi thứ bạn cần — bao gồm các điều kiện tiên quyết, danh sách mã đầy đủ, và các mẹo để xử lý các trường hợp đặc biệt.

## Các điều kiện tiên quyết

* .NET 6.0 hoặc mới hơn (ví dụ hoạt động với .NET Core và .NET Framework)
* Giấy phép cho **Aspose.Words for .NET** (bản dùng thử miễn phí hoạt động để đánh giá)
* Visual Studio 2022 hoặc bất kỳ trình soạn thảo nào tương thích với C#
* Kiến thức cơ bản về C# và mô hình đối tượng Word

> **Pro tip:** Cài đặt gói NuGet Aspose.Words bằng `dotnet add package Aspose.Words` để tránh việc xử lý DLL thủ công.

## Bước 1: Thiết lập dự án và nhập không gian tên

Tạo một ứng dụng console mới và thêm các chỉ thị `using` cần thiết. Bước này chuẩn bị môi trường để làm việc với tài liệu Word.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

Không gian tên `Aspose.Words` cung cấp các lớp `Document`, `DocumentBuilder` và `Forms2OleControl` mà chúng ta sẽ sử dụng để **insert activex control**.

## Bước 2: Tạo một tài liệu Word trống

Dòng thực thi đầu tiên trong hướng dẫn tạo một đối tượng tài liệu mới, trống. Đối tượng này đại diện cho toàn bộ tệp `.docx` trong bộ nhớ.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Việc tạo một `Document` mới giúp đảm bảo không có định dạng ẩn can thiệp vào điều khiển ActiveX mà chúng ta sẽ thêm sau.

## Bước 3: Khởi tạo DocumentBuilder

`DocumentBuilder` là API fluent của Aspose.Words để chèn nội dung. Khởi tạo nó sẽ liên kết builder với tài liệu mà chúng ta vừa tạo.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Có một builder cho phép chúng ta định vị con trỏ, thêm đoạn văn, và quan trọng nhất là **add interactive button** các phần tử.

## Bước 4: Chèn nút lệnh ActiveX

Bây giờ chúng ta thực sự **add command button** — điều khiển ActiveX xuất hiện như một nút có thể nhấp trong Word. Phương thức `InsertForms2OleControl` trả về một đối tượng `Forms2OleControl` mà chúng ta có thể cấu hình.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

Giá trị enum `Forms2OleControlType.CommandButton` cho Aspose.Words biết tạo một nút lệnh Windows tiêu chuẩn. Nếu bạn cần một điều khiển khác (ví dụ: một hộp kiểm), hãy thay thế enum cho phù hợp.

### Tại sao lại sử dụng Forms2OleControl?

* **Compatibility** – Các điều khiển ActiveX được Microsoft Word trên Windows hỗ trợ đầy đủ.
* **Interactivity** – Người dùng có thể nhấp nút để chạy macro, mở URL, hoặc thực thi một đối tượng COM.
* **Portability** – Điều khiển được lưu trong gói `.docx`, vì vậy tệp vẫn là một tài liệu duy nhất, tự chứa.

## Bước 5: Cấu hình chú thích của nút

Một nút không có văn bản sẽ gây nhầm lẫn. Phương thức `SetCaption` xác định nhãn mà người dùng cuối sẽ thấy.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Bạn cũng có thể điều chỉnh các thuộc tính khác như kích thước, phông chữ, hoặc tên macro. Đối với một bản demo nhanh, chú thích “Click Me” là đủ.

## Bước 6: Lưu tài liệu dưới dạng tệp DOCX

Cuối cùng, chúng ta **save document as docx**. Phương thức `Save` ghi biểu diễn trong bộ nhớ ra đĩa, nhúng điều khiển ActiveX vào trong tệp.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

Tệp `ActiveXExample.docx` hiện chứa một nút tương tác hoạt động trong Microsoft Word (chỉ Windows). Mở tệp trong Word sẽ hiển thị một **add interactive button** có thể nhấp.

> **Note:** Nếu bạn mở tệp đã tạo trên macOS hoặc trong Office Online, điều khiển ActiveX sẽ hiển thị bị vô hiệu hóa vì các nền tảng đó không hỗ trợ ActiveX.

## Ví dụ đầy đủ, có thể chạy

Kết hợp tất cả các phần lại, dưới đây là một chương trình hoàn chỉnh mà bạn có thể sao chép, dán và chạy:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### Kết quả mong đợi

Chạy chương trình sẽ in ra:

```
Document created successfully: ActiveXExample.docx
```

Khi bạn mở `ActiveXExample.docx` trong Microsoft Word (Windows), bạn sẽ thấy một nút có nhãn **Click Me**. Nhấp vào nó sẽ không làm gì cả theo mặc định vì không có macro nào được gắn, nhưng điều khiển này hoàn toàn hoạt động và có thể được kết nối với macro VBA sau này.

## Các biến thể phổ biến và trường hợp đặc biệt

| Scenario | How to handle it |
|----------|------------------|
| **Thêm macro vào nút** | Sau khi chèn điều khiển, sử dụng mô hình đối tượng Word (`Microsoft.Office.Interop.Word`) để gán tên macro qua `commandButton.MacroName = "MyMacro"` (yêu cầu COM interop). |
| **Thay đổi kích thước nút** | Gọi `commandButton.SetSize(width, height)` trong đó chiều rộng và chiều cao được đo bằng điểm. |
| **Chèn các loại ActiveX khác** | Thay thế `Forms2OleControlType.CommandButton` bằng `Forms2OleControlType.CheckBox`, `ComboBox`, v.v. |
| **Nhắm tới nền tảng không phải Windows** | ActiveX chỉ hỗ trợ Windows; hãy cân nhắc sử dụng các điều khiển nội dung (`InsertContentControl`) để tương tác đa nền tảng. |
| **Nhiều nút trong một tài liệu** | Lặp lại các bước 3‑5 cho mỗi nút, di chuyển con trỏ của builder khi cần (`builder.Writeln();`). |

## Mẹo chuyên nghiệp cho triển khai vững chắc

* **Dispose objects** – Bao bọc `Document` và `DocumentBuilder` trong các câu lệnh `using` nếu bạn làm việc trong một ứng dụng lớn hơn để giải phóng tài nguyên không quản lý kịp thời.
* **Version compatibility** – Aspose.Words 24.10+ hoàn toàn hỗ trợ chèn ActiveX. Các phiên bản cũ hơn có thể yêu cầu một lời gọi API khác.
* **Testing** – Luôn kiểm tra DOCX được tạo trên phiên bản Word mục tiêu vì cài đặt bảo mật có thể chặn các điều khiển ActiveX theo mặc định.
* **Security** – Nếu bạn phân phối tài liệu ra bên ngoài, ký macro (nếu có) và thông báo cho người dùng rằng tệp chứa các thành phần ActiveX.

## Kết luận

Bây giờ bạn đã biết **how to add activex** các điều khiển vào tài liệu Word bằng C#. Hướng dẫn đã bao phủ việc tạo tài liệu, **insert activex control**, **add command button**, tùy chỉnh chú thích nút, và **save document as docx**. Với mã hoàn chỉnh, có thể chạy, bạn có thể bắt đầu xây dựng các tệp Word tương tác cho công cụ nội bộ, báo cáo, hoặc biểu mẫu nhập dữ liệu.

### Các bước tiếp theo

* Khám phá các sự kiện **add interactive button** bằng cách liên kết một macro VBA.
* Thay thế nút lệnh bằng các loại ActiveX khác như **insert activex control** → `Forms2OleControlType.CheckBox`.
* Kết hợp các điều khiển ActiveX với các điều khiển nội dung **Aspose.Words** để có trải nghiệm người dùng phong phú hơn.
* Xem lại tài liệu Aspose.Words tại [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) để tùy chỉnh sâu hơn.

Hãy tự do thử nghiệm với mã, điều chỉnh nó cho quy trình làm việc của bạn, và chia sẻ kết quả trong phần bình luận!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng dựa trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh, hoạt động với các giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách thêm một điều khiển ActiveX vào Word bằng C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [Cách thêm nút lệnh một cách lập trình trong tài liệu Word](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Tạo tài liệu Word một cách lập trình và thêm nút ActiveX](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}