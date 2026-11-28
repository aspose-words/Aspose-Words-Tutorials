---
category: general
date: 2026-11-28
description: Học cách tạo biểu đồ tròn trong Word bằng Aspose.Words, thêm các đường
  dẫn (leader lines) vào biểu đồ và tùy chỉnh hoàn toàn biểu đồ trong tài liệu Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: vi
lastmod: 2026-11-28
og_description: Tạo biểu đồ tròn trong Word nhanh chóng với Aspose.Words. Hướng dẫn
  này chỉ cho bạn cách thêm các đường dẫn vào biểu đồ và tùy chỉnh kết quả trong tài
  liệu Word.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Tạo biểu đồ tròn trong Word bằng Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  headline: Create pie chart in Word with Aspose.Words
  type: TechArticle
- description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  name: Create pie chart in Word with Aspose.Words
  steps:
  - name: – Create a new blank document
    text: First, instantiate a `Document` object and a `DocumentBuilder`. The builder
      gives you a fluent API for inserting content.
  - name: – Insert the pie chart into the Word document
    text: Aspose.Words provides `InsertChart` which creates a chart of the requested
      type and size. Here we ask for a **Pie** chart that is 400 × 300 points.
  - name: – Access the chart’s data series
    text: A pie chart contains a single data series by default. You retrieve it through
      the `Series` collection, which allows you to modify slice behavior and label
      options.
  - name: – Customize the series – explode slices and add leader lines
    text: 'Now we apply three common customizations:'
  - name: – Save the document containing the chart
    text: Finally, write the document to disk. The file can be opened in Microsoft
      Word, Google Docs, or any compatible viewer.
  - name: Add data to the pie series
    text: 'By default the chart contains placeholder data. Replace it with real values:'
  - name: Change chart size dynamically
    text: 'If the document layout requires a different size, adjust the dimensions
      when you call `InsertChart`:'
  - name: Use a doughnut chart instead of a pie
    text: 'Switch the chart type and keep the same series customizations:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Chart
- Word automation
title: Tạo biểu đồ tròn trong Word bằng Aspose.Words
url: /vi/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tạo biểu đồ tròn trong Word bằng Aspose.Words

Nếu bạn cần **tạo biểu đồ tròn trong Word**, hướng dẫn này sẽ chỉ cho bạn các bước chính xác để tạo một biểu đồ chuyên nghiệp trực tiếp từ C#. Bạn cũng sẽ học cách **thêm đường dẫn dẫn (leader lines) vào biểu đồ**, giúp cải thiện khả năng đọc nhãn, và xem cách nhúng biểu đồ vào tài liệu Word.

Việc tạo biểu đồ trong tệp Word thường cảm giác như một quy trình đa bước, nhưng Aspose.Words trừu tượng hoá sự phức tạp. Khi kết thúc tutorial này, bạn sẽ có thể **tạo biểu đồ trong tài liệu Word** một cách lập trình, tùy chỉnh giao diện của nó, và lưu kết quả dưới dạng tệp .docx sẵn sàng phân phối.

## Các điều kiện tiên quyết

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

* .NET 6.0 (hoặc mới hơn) đã được cài đặt – Aspose.Words hỗ trợ .NET Standard 2.0 trở lên.
* Một bản sao có giấy phép của **Aspose.Words for .NET** (bản dùng thử miễn phí đủ cho việc thử nghiệm).
* Một IDE như Visual Studio 2022 hoặc Visual Studio Code.

Không cần thêm bất kỳ gói NuGet nào ngoài `Aspose.Words`.

## Cách tạo biểu đồ tròn trong Word

Quy trình chính bao gồm bốn bước logic: tạo tài liệu, chèn biểu đồ tròn, định dạng series, và lưu tệp. Mỗi bước được giải thích dưới đây.

### Bước 1 – Tạo tài liệu trống mới

Đầu tiên, khởi tạo một đối tượng `Document` và một `DocumentBuilder`. Builder cung cấp cho bạn một API dạng fluent để chèn nội dung.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Lý do quan trọng*: `Document` đại diện cho container sẽ chứa biểu đồ, trong khi `DocumentBuilder` theo dõi vị trí chèn. Bắt đầu với một tài liệu sạch sẽ đảm bảo biểu đồ xuất hiện trên trang đầu tiên.

### Bước 2 – Chèn biểu đồ tròn vào tài liệu Word

Aspose.Words cung cấp `InsertChart` để tạo một biểu đồ với loại và kích thước yêu cầu. Ở đây chúng ta yêu cầu một biểu đồ **Pie** có kích thước 400 × 300 points.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Lý do quan trọng*: `InsertChart` tự động thêm một đoạn văn mới, đặt biểu đồ vào trong đó, và trả về một đối tượng `Chart` mà bạn có thể tùy chỉnh thêm. Biểu đồ hiện đã là một phần của lớp vẽ trong tài liệu Word.

### Bước 3 – Truy cập series dữ liệu của biểu đồ

Một biểu đồ tròn mặc định chỉ chứa một series dữ liệu duy nhất. Bạn lấy nó thông qua collection `Series`, cho phép chỉnh sửa hành vi các lát và tùy chọn nhãn.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Lý do quan trọng*: Đối tượng `ChartSeries` cung cấp các thuộc tính kiểm soát các khía cạnh hình ảnh như nổ lát (slice explosion), kích thước lỗ bánh donut, và đường dẫn dẫn (leader lines). Điều chỉnh các thuộc tính này giúp biểu đồ phù hợp với phong cách báo cáo của bạn.

### Bước 4 – Tùy chỉnh series – nổ các lát và thêm đường dẫn dẫn

Bây giờ chúng ta áp dụng ba tùy chỉnh phổ biến:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Lý do quan trọng*:  

* **Nổ các lát** (exploding slices) thu hút sự chú ý tới từng phần, hữu ích trong các buổi thuyết trình.  
* **DoughnutHoleSize** chỉ có ý nghĩa với biểu đồ donut, nhưng thuộc tính này được giữ lại để đầy đủ.  
* **ShowLeaderLines** (bước **thêm đường dẫn dẫn vào biểu đồ**) làm cho các đường nhãn hiển thị, ngăn ngừa việc chồng lấn khi nhãn lát dài.

### Bước 5 – Lưu tài liệu chứa biểu đồ

Cuối cùng, ghi tài liệu ra đĩa. Tệp có thể được mở bằng Microsoft Word, Google Docs, hoặc bất kỳ trình xem tương thích nào.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

Khi bạn mở `PieChart.docx`, sẽ thấy một biểu đồ tròn với các lát đã nổ và các đường dẫn dẫn rõ ràng nối mỗi nhãn với lát tương ứng.

## Tạo biểu đồ trong tài liệu Word – các kịch bản thay thế

Dưới đây là một vài biến thể bạn có thể gặp khi **tạo biểu đồ trong tài liệu Word** cho các nhu cầu kinh doanh khác nhau.

### Thêm dữ liệu vào series tròn

Mặc định biểu đồ chứa dữ liệu placeholder. Thay thế chúng bằng các giá trị thực:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Thay đổi kích thước biểu đồ một cách động

Nếu bố cục tài liệu yêu cầu kích thước khác, điều chỉnh các chiều khi gọi `InsertChart`:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Sử dụng biểu đồ donut thay vì pie

Chuyển loại biểu đồ và giữ nguyên các tùy chỉnh series:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Mặc dù trọng tâm chính của tutorial này là **tạo biểu đồ tròn trong Word**, cùng một mẫu code cũng hoạt động cho các loại biểu đồ khác được Aspose.Words hỗ trợ.

## Kết quả mong đợi

Chạy toàn bộ chương trình sẽ tạo ra tệp `PieChart.docx`. Mở tệp sẽ thấy:

* Một trang duy nhất chứa một biểu đồ tròn được căn giữa.
* Mỗi lát được nổ ra ngoài 15 %.
* Các đường dẫn dẫn được vẽ từ mỗi nhãn dữ liệu tới lát tương ứng.
* Không có lỗ donut (vì loại biểu đồ là Pie).

Kết quả hình ảnh đáp ứng các tiêu chuẩn báo cáo kinh doanh thông thường và có thể được sao chép, thay đổi kích thước, hoặc định dạng thêm trong Word.

## Mã nguồn đầy đủ

Dưới đây là ví dụ hoàn chỉnh, sẵn sàng chạy, bao gồm mọi bước đã mô tả ở trên.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

class Program
{
    static void Main()
    {
        // 1️⃣ Create a new blank document and a DocumentBuilder
        Document document = new Document();
        DocumentBuilder builder = new DocumentBuilder(document);

        // 2️⃣ Insert a Pie chart with the desired size
        Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);

        // 3️⃣ Access the first series of the chart (the data series)
        ChartSeries pieSeries = pieChart.Series[0];

        // 4️⃣ Apply formatting to the series
        pieSeries.PieSliceExplosion = 15;   // explode each slice by 15 %
        pieSeries.DoughnutHoleSize = 30;    // ignored for Pie, kept for completeness
        pieSeries.ShowLeaderLines = true;   // **add leader lines to chart**

        // Optional: replace placeholder data with real values
        pieSeries.DataLabelCollection.ShowCategoryName = true;
        pieSeries.DataLabelCollection.ShowValue = true;
        pieSeries.Clear();
        pieSeries.Add(40, "Apples");
        pieSeries.Add(30, "Bananas");
        pieSeries.Add(30, "Cherries");

        // 5️⃣ Save the document containing the chart
        document.Save("PieChart.docx");
    }
}
```

> **Mẹo:** Nếu bạn gặp lỗi giấy phép, hãy chắc chắn áp dụng giấy phép Aspose.Words của bạn trước khi tạo đối tượng `Document`:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Kết luận

Bây giờ bạn đã biết cách **tạo biểu đồ tròn trong Word** một cách lập trình bằng Aspose.Words, cách **thêm đường dẫn dẫn vào biểu đồ**, và cách nhúng kết quả vào tài liệu Word. Cùng một cách tiếp cận cho phép bạn **tạo biểu đồ trong tài liệu Word** cho các loại biểu đồ khác, điều chỉnh dữ liệu, và tinh chỉnh các thuộc tính hình ảnh.

Từ đây bạn có thể khám phá:

* Thêm tiêu đề và


## Bạn Nên Học Gì Tiếp Theo?


Các tutorial sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm mã nguồn làm việc đầy đủ với các giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [How to create pie chart in a Word document with Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Create pie chart Word document with Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [How to add a pie chart to a Word document using Java](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}