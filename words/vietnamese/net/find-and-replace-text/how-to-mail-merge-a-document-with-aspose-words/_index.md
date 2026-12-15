---
category: general
date: 2026-11-28
description: Cách mail merge tài liệu bằng Aspose.Words, tạo nhanh các tệp tài liệu
  đã hợp nhất, thay thế các placeholder và tách các phần của file docx.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to mail merge
- create merged document
- how to use aspose
- how to split docx
- aspose words mail merge
language: vi
lastmod: 2026-11-28
og_description: Cách thực hiện mail merge tài liệu với Aspose.Words, tạo tài liệu
  đã hợp nhất, thay thế các placeholder và tách các tệp docx một cách hiệu quả.
og_image_alt: Screenshot of Aspose.Words mail merge workflow in Visual Studio
og_title: Cách thực hiện mail merge tài liệu với Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  headline: How to mail merge a document with Aspose.Words
  type: TechArticle
- description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  name: How to mail merge a document with Aspose.Words
  steps:
  - name: – Prepare the data source
    text: '```csharp // An anonymous type array represents the data rows. // Each
      property name must match a merge field in the template. var people = new[] {
      new { Name = "John", Age = 30 }, new { Name = "Anna", Age = 28 } }; ```'
  - name: – Execute the mail merge
    text: '```csharp using Aspose.Words.LowCode;'
  - name: – Define placeholder mappings
    text: '```csharp var placeholderMap = new Dictionary<string, string> { { "{{Company}}",
      "Acme Corp" }, { "{{LogoUrl}}", "https://example.com/logo.png" } }; ```'
  - name: – Run the replacer
    text: '```csharp var replacer = new Replacer();'
  - name: – Call the splitter
    text: '```csharp var splitter = new Splitter();'
  type: HowTo
tags:
- Aspose.Words
- mail merge
- document automation
title: Cách thực hiện mail merge tài liệu với Aspose.Words
url: /vi/net/find-and-replace-text/how-to-mail-merge-a-document-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách thực hiện mail merge tài liệu với Aspose.Words

Nếu bạn cần **cách thực hiện mail merge** dữ liệu vào mẫu Word, hướng dẫn này sẽ cho bạn một giải pháp hoàn chỉnh từ đầu đến cuối. Bạn sẽ học cách tạo các tệp tài liệu đã hợp nhất, thay thế hàng loạt các placeholder, và tách một tệp DOCX lớn theo tiêu đề — tất cả đều bằng Aspose.Words LowCode API.

Hướng dẫn bao gồm ba nhiệm vụ thực tế:

1. Thực hiện mail merge một mảng đối tượng đơn giản vào mẫu.  
2. Thực hiện thay thế hàng loạt placeholder trên tệp đã hợp nhất.  
3. Tách một tệp DOCX lớn thành các tệp riêng biệt dựa trên mức độ tiêu đề.  

Không cần công cụ bên ngoài; yêu cầu duy nhất là môi trường phát triển .NET (Visual Studio 2022 hoặc mới hơn) và giấy phép Aspose.Words cho .NET.

![Aspose.Words mail merge workflow in Visual Studio](image.png)

---

## Cách thực hiện mail merge tài liệu với Aspose.Words

Mail merge chèn các hàng dữ liệu vào các trường merge được định nghĩa trước trong mẫu Word. Lớp LowCode `MailMerger` trừu tượng hoá việc xử lý OpenXML ở mức thấp, cho phép bạn tập trung vào dữ liệu.

### Bước 1 – Chuẩn bị nguồn dữ liệu

```csharp
// An anonymous type array represents the data rows.
// Each property name must match a merge field in the template.
var people = new[]
{
    new { Name = "John", Age = 30 },
    new { Name = "Anna", Age = 28 }
};
```

> **Tại sao điều này quan trọng:** Các tên thuộc tính (`Name`, `Age`) ánh xạ trực tiếp tới các trường merge như `{{Name}}` và `{{Age}}` trong `Template.docx`. Nếu thiếu trường, Aspose.Words sẽ để nguyên placeholder, giúp bạn phát hiện sự không khớp sớm.

### Bước 2 – Thực hiện mail merge

```csharp
using Aspose.Words.LowCode;

// Create the merger instance.
var mailMerger = new MailMerger();

// Perform the merge.
//   1️⃣ Input template path
//   2️⃣ Data source (people array)
//   3️⃣ Output path for the merged document
mailMerger.Execute(
    "YOUR_DIRECTORY/Template.docx",
    people,
    "YOUR_DIRECTORY/Result.docx");
```

> **Kết quả:** `Result.docx` hiện chứa một trang riêng cho mỗi người, với các trường merge được thay thế bằng các giá trị tương ứng.

#### Mẹo chuyên nghiệp
Nếu mẫu của bạn chứa các phần lặp lại (ví dụ, một hàng bảng), đặt các trường merge bên trong **control nội dung có thể lặp lại**. Aspose.Words sẽ tự động mở rộng control cho mỗi hàng dữ liệu.

---

## Cách tạo tài liệu đã hợp nhất với việc thay thế placeholder hàng loạt

Sau khi mail merge, bạn có thể cần chèn các giá trị toàn công ty (URL logo, tên công ty, v.v.) mà không có trong nguồn dữ liệu. Lớp `Replacer` xử lý việc thay thế placeholder hàng loạt một cách hiệu quả.

### Bước 3 – Định nghĩa ánh xạ placeholder

```csharp
var placeholderMap = new Dictionary<string, string>
{
    { "{{Company}}", "Acme Corp" },
    { "{{LogoUrl}}", "https://example.com/logo.png" }
};
```

> **Tại sao sử dụng dictionary:** Nó cung cấp thời gian tra cứu O(1) cho mỗi placeholder, làm cho quá trình thay thế có độ phức tạp tuyến tính theo kích thước tài liệu.

### Bước 4 – Chạy trình thay thế

```csharp
var replacer = new Replacer();

replacer.Replace(
    "YOUR_DIRECTORY/Result.docx",   // source document (the merged file)
    placeholderMap,                // map of placeholders → values
    "YOUR_DIRECTORY/Replaced.docx" // output document with replacements
);
```

> **Kết quả:** `Replaced.docx` chứa tên công ty và URL logo trong mọi lần xuất hiện của `{{Company}}` và `{{LogoUrl}}`.

#### Sai lầm thường gặp
Placeholder phải **đúng như** trong tài liệu, bao gồm cả dấu ngoặc nhọn và phân biệt chữ hoa chữ thường. Một khóa không khớp sẽ để nguyên placeholder mà không báo lỗi.

---

## Cách tách các tệp docx theo tiêu đề bằng Aspose.Words

Các hợp đồng hoặc báo cáo lớn thường được tổ chức bằng các kiểu tiêu đề (Heading 1, Heading 2, …). Việc tách tài liệu như vậy thành các phần riêng biệt giúp đơn giản hoá quá trình xử lý tiếp theo.

### Bước 5 – Gọi splitter

```csharp
var splitter = new Splitter();

splitter.SplitByHeading(
    "YOUR_DIRECTORY/LargeDocument.docx", // document to split
    "YOUR_DIRECTORY/OutputFolder");      // folder where each split file is saved
```

> **Điều gì xảy ra:** API quét tệp nguồn để tìm các đoạn tiêu đề. Đối với mỗi tiêu đề, nó tạo một DOCX mới bắt đầu bằng tiêu đề đó và bao gồm toàn bộ nội dung tiếp theo cho đến tiêu đề tiếp theo cùng cấp.

#### Xử lý các trường hợp đặc biệt
* **Tiêu đề lồng nhau:** Nếu bạn có Heading 2 dưới một Heading 1, splitter sẽ tạo các tệp riêng cho mỗi Heading 2 trong khi vẫn giữ cấu trúc phân cấp bên trong mỗi tệp.  
* **Các phần trống:** Splitter bỏ qua các tiêu đề không có nội dung sau chúng, ngăn ngừa các tệp có kích thước 0 byte.

---

## Cách sử dụng Aspose.Words LowCode API trong dự án thực tế

Dưới đây là một ứng dụng console tối thiểu, **có thể chạy** kết hợp ba bước lại với nhau. Sao chép mã vào một dự án console .NET 6 mới, thay thế `YOUR_DIRECTORY` bằng đường dẫn tuyệt đối hoặc tương đối, và chạy.

```csharp
using System;
using System.Collections.Generic;
using Aspose.Words.LowCode;

namespace AsposeMailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Mail merge
            var people = new[]
            {
                new { Name = "John", Age = 30 },
                new { Name = "Anna", Age = 28 }
            };

            var mailMerger = new MailMerger();
            mailMerger.Execute(
                "Docs/Template.docx",
                people,
                "Docs/Result.docx");

            // 2️⃣ Bulk placeholder replacement
            var placeholderMap = new Dictionary<string, string>
            {
                { "{{Company}}", "Acme Corp" },
                { "{{LogoUrl}}", "https://example.com/logo.png" }
            };

            var replacer = new Replacer();
            replacer.Replace(
                "Docs/Result.docx",
                placeholderMap,
                "Docs/Replaced.docx");

            // 3️⃣ Split large document by heading
            var splitter = new Splitter();
            splitter.SplitByHeading(
                "Docs/LargeDocument.docx",
                "Docs/SplitOutput");

            Console.WriteLine("All operations completed successfully.");
        }
    }
}
```

**Kết quả mong đợi**

```
All operations completed successfully.
```

Console xác nhận rằng ba thao tác đã hoàn thành mà không có ngoại lệ. Mở thư mục `Docs` để kiểm tra:

* `Result.docx` – chỉ dữ liệu đã hợp nhất.  
* `Replaced.docx` – dữ liệu đã hợp nhất + placeholder công ty.  
* `SplitOutput\*.docx` – một tệp cho mỗi tiêu đề từ `LargeDocument.docx`.

---

## Kết luận

Bạn đã biết **cách thực hiện mail merge** dữ liệu với Aspose.Words, **tạo các tệp tài liệu đã hợp nhất**, thay thế hàng loạt placeholder, và **cách tách các tệp docx** theo tiêu đề. LowCode API loại bỏ phần boilerplate của OpenXML đồng thời giữ cho mã dễ đọc và bảo trì.

**Các bước tiếp theo**

* Khám phá **cách sử dụng aspose** cho các tính năng nâng cao như trường điều kiện, chèn hình ảnh, hoặc chuyển đổi PDF.  
* Kết hợp splitter với một dịch vụ nền để tự động xử lý các hợp đồng đến.  
* Thử nghiệm với các nguồn dữ liệu tùy chỉnh (ví dụ, `DataTable` hoặc JSON) để mở rộng các kịch bản **tạo tài liệu đã hợp nhất**.

Bạn có thể tự do điều chỉnh mẫu cho các mẫu, mô hình dữ liệu và cấu trúc thư mục của riêng mình. Chúc bạn tự động hoá thành công!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng dựa trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách thay thế placeholder trong tệp docx bằng Aspose.Words](/words/english/net/find-and-replace-text/how-to-replace-placeholders-in-docx-files-with-aspose-words/)
- [Cách Mail Merge và Chuyển đổi DOCX sang PDF trong C# – Hướng dẫn Aspose đầy đủ](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Cách hợp nhất nhiều tệp DOCX bằng Aspose.Words cho Java](/words/english/java/document-merging/using-document-merging/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}