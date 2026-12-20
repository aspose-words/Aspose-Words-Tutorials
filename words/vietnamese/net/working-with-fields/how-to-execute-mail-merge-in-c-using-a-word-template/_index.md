---
category: general
date: 2026-12-20
description: Execute mail merge in C# quickly – learn to load a Word template, fill
  it with data, and automate the merge in minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: vi
lastmod: 2026-12-20
og_description: Execute mail merge in C# to load a Word template, fill it with data,
  and automate the merge. Follow the step‑by‑step guide for a complete, runnable solution.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Thực hiện mail merge trong C# – tải, điền và tự động hoá mẫu Word
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  headline: How to execute mail merge in C# using a Word template
  type: TechArticle
- description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  name: How to execute mail merge in C# using a Word template
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 or later |
      Provides modern language features and long‑term support. | | Aspose.Words for
      .NET (NuGet `Aspose.Words`) | Supplies the `Document` class and mail‑merge functionality.
      | | A Word template (`template.docx`) containing merge field'
  - name: – Load the Word template
    text: '```csharp using Aspose.Words; using System.IO;'
  - name: – Create and populate a `DataTable`
    text: '```csharp using System.Data;'
  - name: – Execute the mail‑merge
    text: '```csharp // Step 3: Perform the mail merge using the prepared DataTable
      doc.MailMerge.Execute(dataTable); ```'
  - name: – Save the merged result
    text: '```csharp // Step 4: Save the merged document to a new file string outputPath
      = Path.Combine(AppContext.BaseDirectory, "merged.docx"); doc.Save(outputPath);
      ```'
  - name: – Verify the operation
    text: '```csharp Console.WriteLine($"Merged document saved to: {outputPath}");
      ```'
  type: HowTo
tags:
- C#
- Aspose.Words
- Document Automation
title: Cách thực hiện mail merge trong C# bằng mẫu Word
url: /vi/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách thực hiện mail merge trong C# bằng mẫu Word

Nếu bạn cần **thực hiện mail merge** trong một ứng dụng .NET, hướng dẫn này sẽ chỉ cho bạn cách **tải mẫu Word**, điền dữ liệu bằng một `DataTable`, và **tự động hoá việc merge Word** chỉ với vài dòng code. Dù bạn đang tạo thư cá nhân hoá, hoá đơn hay chứng chỉ, mẫu được trình bày ở đây sẽ hoạt động với bất kỳ **tài liệu mail merge Word** nào.

Bạn sẽ hoàn thành tutorial với một chương trình đầy đủ, sẵn sàng chạy, tạo ra file `.docx` đã merge từ mẫu. Yêu cầu duy nhất là một SDK .NET mới và thư viện Aspose.Words for .NET.

## Những gì bạn sẽ học

* Cách **tải file mẫu Word** một cách an toàn.  
* Cách **điền dữ liệu vào mẫu Word** bằng một `DataTable`.  
* Cách **thực hiện mail merge** bằng API `Document.MailMerge` có sẵn.  
* Cách **tự động hoá việc merge Word** cho xử lý hàng loạt hoặc công việc lên lịch.  
* Các mẹo xử lý các trường hợp đặc biệt như trường thiếu hoặc bộ dữ liệu lớn.

### Yêu cầu trước

| Yêu cầu | Lý do |
|-------------|--------|
| .NET 6.0 trở lên | Cung cấp các tính năng ngôn ngữ hiện đại và hỗ trợ lâu dài. |
| Aspose.Words for .NET (NuGet `Aspose.Words`) | Cung cấp lớp `Document` và chức năng mail‑merge. |
| Một mẫu Word (`template.docx`) chứa các trường merge như `«FirstName»` và `«LastName»` | Nguồn của **tài liệu mail merge Word**. |
| Kiến thức cơ bản về C# | Cần thiết để hiểu luồng code. |

> **Mẹo chuyên nghiệp:** Đặt mẫu của bạn trong một thư mục là một phần của dự án và thiết lập thuộc tính *Copy to Output Directory* thành *Copy always*; điều này đảm bảo đường dẫn hoạt động cả trong Visual Studio và sau khi publish.

## Thực hiện mail merge với Aspose.Words

Cốt lõi của giải pháp là quy trình năm bước phản ánh đoạn code dưới đây. Mỗi bước được giải thích, sau đó là một chương trình hoàn chỉnh, có thể chạy được.

### Bước 1 – Tải mẫu Word

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Lý do quan trọng*: Việc tải mẫu tạo ra một đối tượng `Document` trong bộ nhớ, đại diện cho **tài liệu mail merge Word**. Nếu không tìm thấy file, Aspose.Words sẽ ném `FileNotFoundException`, vì vậy việc dùng `Path.Combine` với `AppContext.BaseDirectory` giúp có đường dẫn tin cậy.

### Bước 2 – Tạo và điền dữ liệu vào `DataTable`

```csharp
using System.Data;

// Step 2: Build a DataTable that matches the merge fields
DataTable dataTable = new DataTable();
dataTable.Columns.Add("FirstName");
dataTable.Columns.Add("LastName");

// Add rows – each row becomes one merged document instance
dataTable.Rows.Add("John", "Doe");
dataTable.Rows.Add("Jane", "Smith");
```

*Lý do quan trọng*: `DataTable` đóng vai trò là nguồn dữ liệu cho thao tác **điền mẫu Word**. Tên cột phải khớp chính xác với tên trường merge trong mẫu; nếu không, trường sẽ không thay đổi trong kết quả.

### Bước 3 – Thực hiện mail‑merge

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

Khi bạn **thực hiện mail merge**, Aspose.Words sẽ lặp qua từng `DataRow`, thay thế các trường merge tương ứng, và ghi lại kết quả vào `doc`. Phương thức sẽ ném `ArgumentException` nếu bất kỳ tên cột nào không tồn tại trong mẫu, giúp bạn phát hiện sự không khớp sớm.

### Bước 4 – Lưu kết quả đã merge

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

Việc lưu tài liệu ghi **kết quả tự động hoá merge Word** ra đĩa. File kết quả chứa một tài liệu liên tục với tất cả các hàng được merge tuần tự. Nếu bạn cần tạo file riêng cho mỗi hàng, có thể lặp qua các hàng và clone mẫu cho mỗi lần (xem phần “Kịch bản nâng cao” bên dưới).

### Bước 5 – Xác nhận hoạt động

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

Thông báo trên console xác nhận merge thành công và cho biết vị trí file đã tạo.

## Tải mẫu Word – các thực tiễn tốt nhất

* **Đường dẫn tuyệt đối vs. tương đối** – Sử dụng `Path.Combine(AppContext.BaseDirectory, "template.docx")` để triển khai ổn định.  
* **Mã hoá** – Mẫu phải là file Open XML `.docx` hợp lệ. Các file nhị phân `.doc` cũng được hỗ trợ nhưng có thể cần chuyển đổi.  
* **Bảo vệ chỉ đọc** – Nếu mẫu ở chế độ chỉ đọc, Aspose.Words vẫn tải được, nhưng hãy chắc chắn đường dẫn xuất ra trỏ tới vị trí có quyền ghi.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## Điền dữ liệu động vào mẫu Word

Ngoài `DataTable` đơn giản, bạn có thể cung cấp một tập hợp các đối tượng CLR thuần. Aspose.Words sẽ tự động ánh xạ tên thuộc tính tới các trường merge.

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }
}

// Example usage
var people = new List<Person>
{
    new Person { FirstName = "Alice", LastName = "Brown" },
    new Person { FirstName = "Bob",   LastName = "White" }
};

Document doc = new Document(templatePath);
doc.MailMerge.Execute(people);
doc.Save(Path.Combine(AppContext.BaseDirectory, "merged_people.docx"));
```

Cách tiếp cận này cảm thấy tự nhiên hơn khi dữ liệu của bạn xuất phát từ một ORM như Entity Framework.

## Tự động hoá merge Word cho công việc batch

Khi cần tạo hàng ngàn thư cá nhân hoá mỗi đêm, hãy gói logic merge trong một background service hoặc Azure Function được lên lịch. Các điểm chính:

* **Tái sử dụng mẫu** – Tải một lần, sau đó clone cho mỗi vòng lặp để tránh I/O lặp lại.  
* **Stream đầu ra** – Dùng `MemoryStream` để tránh I/O đĩa khi kết quả được gửi trực tiếp tới email hoặc lưu trữ đám mây.  
* **Xử lý trường thiếu** – Đặt `doc.MailMerge.UseNonMergeFields = true` để giữ các trường không biết nguyên trạng, hoặc ghi log để sửa sau.

```csharp
foreach (var person in people)
{
    // Clone the original template to keep it pristine
    Document clone = (Document)doc.Clone();

    // Execute the merge for a single record
    clone.MailMerge.Execute(new[] { person });

    // Write to a memory stream instead of a file
    using var stream = new MemoryStream();
    clone.Save(stream, SaveFormat.Docx);
    // Send `stream` to an email service or upload to Azure Blob Storage
}
```

## Ví dụ hoàn chỉnh có thể chạy

Sao chép đoạn code dưới đây vào một dự án console `.NET 6` mới, thêm package NuGet `Aspose.Words`, và đặt file `template.docx` ở thư mục gốc dự án.

```csharp
using System;
using System.Data;
using System.IO;
using Aspose.Words;

namespace MailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // Step 1: Load the Word template that contains merge fields
            // -----------------------------------------------------------------
            string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
            Document doc = new Document(templatePath);

            // -----------------------------------------------------------------
            // Step 2: Build the data source (DataTable) for the merge fields
            // -----------------------------------------------------------------
            DataTable dataTable = new DataTable();
            dataTable.Columns.Add("FirstName");
            dataTable.Columns.Add("LastName");
            dataTable.Rows.Add("John", "Doe");
            dataTable.Rows.Add("Jane", "Smith");

            // -----------------------------------------------------------------
            // Step 3: Execute the mail‑merge – this is where we *execute mail merge*
            // -----------------------------------------------------------------
            doc.MailMerge.Execute(dataTable);

            // -----------------------------------------------------------------
            // Step 4: Save the merged document – the result of the *automate word merge* step
            // -----------------------------------------------------------------
            string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
            doc.Save(outputPath);

            // -----------------------------------------------------------------
            // Step 5: Verify the operation
            // -----------------------------------------------------------------
            Console.WriteLine($"Merged document saved to: {outputPath}");
        }
    }
}
```

**Kết quả mong đợi**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

Mở `merged.docx` – bạn sẽ thấy hai lá thư, một cho **John Doe** và một cho **Jane Smith**, mỗi lá đều có các trường merge được thay thế tương ứng.

## Câu hỏi thường gặp và xử lý các trường hợp đặc biệt

| Câu hỏi | Trả lời |
|----------|--------|
| *Nếu một trường merge bị thiếu trong mẫu thì sao?* | `doc.MailMerge.Execute` ném `ArgumentException`. Hãy kiểm tra tên cột trước, hoặc đặt `doc.MailMerge.UseNonMergeFields = true` để bỏ qua các trường thiếu. |
| *Có thể merge hình ảnh hoặc nội dung phong phú không?* | Có. Triển khai `doc.MailMerge.FieldMergingCallback` và gọi `DocumentBuilder.InsertImage` trong callback. |
| *Làm sao tạo file riêng cho mỗi hàng?* | Lặp qua `DataTable.Rows`, clone `Document` gốc cho mỗi hàng, thực hiện merge cho hàng đó, và gọi `Save` với tên file duy nhất. |
| *Merge có an toàn đa luồng không?* | Lớp `Document` **không** an toàn đa luồng. Tạo một thể hiện `Document` riêng cho mỗi luồng hoặc bảo vệ merge bằng lock. |

## Kết luận

Bạn đã biết cách **thực hiện mail merge** trong C# bằng cách tải mẫu Word, điền dữ liệu, và **tự động hoá merge Word** cho cả trường hợp tài liệu đơn và batch. Từ đây, bạn có thể thử nghiệm các callback tùy chỉnh cho hình ảnh, stream kết quả tới dịch vụ đám mây, hoặc tích hợp logic vào các worker nền để tạo tài liệu quy mô lớn. Chúc bạn lập trình vui vẻ!

## Bạn nên học gì tiếp theo?

Các tutorial sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ code hoàn chỉnh với giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách thực hiện Mail Merge và chuyển DOCX sang PDF trong C# – Hướng dẫn đầy đủ Aspose](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Di chuyển tới trường Merge trong tài liệu Word](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [Chèn tài liệu vào Mail Merge](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}