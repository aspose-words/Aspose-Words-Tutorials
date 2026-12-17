---
category: general
date: 2026-12-01
description: Chèn nút lệnh vào tài liệu bằng ActiveX. Tìm hiểu cách thêm nút tương
  tác, đặt văn bản cho nút và thêm điều khiển ActiveX trong vài bước.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: vi
lastmod: 2026-12-01
og_description: Chèn nút lệnh bằng điều khiển ActiveX. Hướng dẫn này chỉ cách thêm
  nút tương tác, đặt văn bản cho nút và nhanh chóng thêm điều khiển ActiveX.
og_image_alt: Diagram of a document with an inserted command button
og_title: Chèn nút lệnh với ActiveX – hướng dẫn từng bước
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Insert command button into a document with ActiveX. Learn how to add
    interactive button, set button text, and add activex control in a few steps.
  headline: Insert command button into a document using ActiveX controls
  type: TechArticle
tags:
- ActiveX
- OLE
- UI controls
- document automation
title: Chèn nút lệnh vào tài liệu bằng điều khiển ActiveX
url: /vi/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Chèn nút lệnh vào tài liệu bằng điều khiển ActiveX

Nếu bạn cần **chèn nút lệnh** vào tài liệu, hướng dẫn này sẽ trình bày toàn bộ quy trình. Bạn sẽ thấy cách thêm một nút tương tác, đặt chú thích của nó, và nhúng điều khiển ActiveX chỉ với vài dòng mã.

Nhiều nhà phát triển tự hỏi **cách thêm nút** vào bố cục kiểu Word mà không mở giao diện đầy đủ. Khi kết thúc hướng dẫn này, bạn sẽ có một đoạn mã có thể tái sử dụng hoạt động với bất kỳ thư viện builder nào hỗ trợ OLE, và bạn sẽ hiểu các khó khăn liên quan đến kích thước, vị trí và xử lý chú thích.

## Yêu cầu trước

* Một dự án .NET nhắm tới .NET 6 hoặc mới hơn (mã cũng hoạt động trên .NET Framework 4.8).  
* Tham chiếu tới thư viện xây dựng tài liệu mà cung cấp `builder.insertForms2OleControl`.  
* Kiến thức cơ bản về C# và các khái niệm OLE/ActiveX.

Không cần thêm bất kỳ gói NuGet nào ngoài thư viện builder.

## Chèn nút lệnh bằng document builder

Bước đầu tiên là gọi phương thức `insertForms2OleControl` của builder. Phương thức này tạo một điều khiển OLE loại **CommandButton** và trả về một thể hiện `Forms2OleControl` mà bạn có thể cấu hình thêm.

```csharp
using System;
using MyDocBuilder;   // Replace with the actual namespace of your builder library

class Program
{
    static void Main()
    {
        // Create a new document builder (adjust the constructor to your library)
        var builder = new DocumentBuilder();

        // Insert a CommandButton OLE control into the document.
        // Parameters: progId, width (pt), height (pt), left (pt), top (pt)
        Forms2OleControl commandButton = builder.InsertForms2OleControl(
            progId: "CommandButton",   // ProgID of the ActiveX control
            width: 150,                // Width in points
            height: 50,                // Height in points
            left: 200,                 // Left position in points
            top: 100);                 // Top position in points

        // The control is now part of the document; you can manipulate it further.
        Console.WriteLine("Command button inserted successfully.");
    }
}
```

**Tại sao cách này hoạt động:**  
`InsertForms2OleControl` đăng ký điều khiển như một đối tượng OLE, mà tài liệu chủ xử lý giống như bất kỳ phần tử nhúng nào khác. Phương thức trả về một wrapper có kiểu mạnh (`Forms2OleControl`) cung cấp các thuộc tính như `Caption`, `Enabled`, và các hook sự kiện.

## Thêm nút tương tác vào bố cục

Sau khi điều khiển đã tồn tại trong tài liệu, bạn có thể muốn làm cho nó nổi bật về mặt hình ảnh hoặc gắn thêm hành vi UI. Builder thường cung cấp các phương thức để đặt thuộc tính trực tiếp trên đối tượng trả về.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Mẹo chuyên nghiệp:** Khi bạn dự định phân phối tài liệu cho người dùng có thể có cài đặt DPI màn hình khác nhau, hãy ưu tiên sử dụng đơn vị point (như trong ví dụ) thay vì giá trị pixel. Điều này đảm bảo nút được thu phóng đúng trên mọi thiết bị.

## Đặt văn bản nút (caption)

Một trong những yêu cầu phổ biến nhất là **đặt văn bản nút** để người dùng biết điều khiển thực hiện gì. Thuộc tính `Caption` điều khiển nhãn hiển thị trên CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Nếu sau này bạn cần thay đổi caption dựa trên các điều kiện thời gian chạy, chỉ cần gán một chuỗi mới cho `Caption`. Thay đổi này được lưu trong luồng OLE, vì vậy tài liệu sẽ hiển thị văn bản mới khi mở lần tiếp theo.

## Thêm điều khiển ActiveX – lưu ý cuối cùng

Khi bạn **thêm điều khiển activex** vào, hãy lưu ý các điểm sau:

| Xem xét                     | Khuyến nghị                                                                 |
|-----------------------------|-----------------------------------------------------------------------------|
| Cài đặt bảo mật             | Đảm bảo ứng dụng host tin tưởng vào điều khiển ActiveX.                     |
| Tính tương thích            | Kiểm tra trên phiên bản Office thấp nhất mà bạn dự định hỗ trợ.            |
| Xử lý sự kiện               | Hầu hết các builder cho phép bạn gắn sự kiện VBA hoặc .NET sau khi chèn.   |
| Tuần tự hoá                 | Lưu tài liệu sau mỗi lần sửa đổi để tránh mất dữ liệu.                     |

Dưới đây là phiên bản gọn gàng kết hợp tất cả các bước thành một phương thức duy nhất mà bạn có thể tái sử dụng trong toàn bộ dự án:

```csharp
public static Forms2OleControl InsertCommandButton(
    DocumentBuilder builder,
    double left = 200,
    double top = 100,
    double width = 150,
    double height = 50,
    string caption = "Click Me")
{
    // Insert the ActiveX CommandButton
    var btn = builder.InsertForms2OleControl(
        progId: "CommandButton",
        width: width,
        height: height,
        left: left,
        top: top);

    // Configure basic properties
    btn.Enabled = true;
    btn.Caption = caption;
    btn.ToolTip = $"Button at ({left},{top})";

    return btn;
}
```

**Cách thêm nút** bằng helper:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

Chạy chương trình sẽ tạo một tài liệu chứa CommandButton hoạt động đầy đủ, sẵn sàng cho người dùng tương tác.

## Kết quả mong đợi

Khi bạn mở tài liệu được tạo trong một host tương thích (ví dụ: Microsoft Word), bạn sẽ thấy:

* Một nút hình chữ nhật được đặt cách mép trái 200 pt và cách mép trên 100 pt.  
* Kích thước của nút là 150 pt × 50 pt.  
* Nhãn hiển thị **Click Me** (hoặc caption bạn đã cung cấp).  

Nhấn vào nút sẽ kích hoạt hành động mặc định của nó (thường là một placeholder macro) trừ khi bạn gắn mã sự kiện tùy chỉnh.

## Các lỗi thường gặp và cách tránh

| Triệu chứng                     | Nguyên nhân                                 | Cách khắc phục                                                            |
|--------------------------------|---------------------------------------------|---------------------------------------------------------------------------|
| Nút hiển thị dưới dạng hộp trống | Ứng dụng host chặn ActiveX                 | Điều chỉnh cài đặt bảo mật hoặc ký điều khiển.                           |
| Caption không hiển thị          | Thuộc tính sai (`Text` thay vì `Caption`)   | Sử dụng `Caption` cho các điều khiển CommandButton.                      |
| Nút lệch vị trí                 | Kết hợp đơn vị pixel và point               | Giữ nguyên đơn vị point; builder yêu cầu point.                          |

## Các bước tiếp theo

* **Thêm hành động cho nút tương tác** bằng cách liên kết điều khiển với macro VBA hoặc trình xử lý sự kiện .NET.  
* Khám phá các điều khiển ActiveX khác (ví dụ: `CheckBox`, `ComboBox`) bằng cách sử dụng cùng mẫu `InsertForms2OleControl`.  
* Nếu bạn cần **thêm nút tương tác** trên nhiều trang, hãy đóng gói logic chèn vào một lớp tiện ích như đã trình bày ở trên.

---

### Kết luận

Bây giờ bạn đã biết cách **chèn nút lệnh** vào tài liệu, **thêm tính năng nút tương tác**, **đặt văn bản nút**, và đúng cách **thêm điều khiển activex** bằng một đoạn mã C# đơn giản. Hãy thử nghiệm với các kích thước, caption và ràng buộc sự kiện khác nhau để tùy chỉnh nút phù hợp với quy trình làm việc của ứng dụng.

Chúc lập trình vui vẻ, và hãy thoải mái chia sẻ các biến thể của bạn trong phần bình luận!

## Bạn Nên Học Gì Tiếp Theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, dựa trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách chèn nút ActiveX vào Word – Đặt Caption cho nút](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [Cách đặt vị trí nút trong tài liệu Word bằng Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Tạo tài liệu Word trống và thêm nút ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}