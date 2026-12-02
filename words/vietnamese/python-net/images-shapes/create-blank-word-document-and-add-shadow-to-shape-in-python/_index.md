---
category: general
date: 2026-12-01
description: Tạo tài liệu Word trống bằng Python, sau đó học cách thêm bóng cho một
  hình dạng, áp dụng hiệu ứng bóng và thay đổi độ trong suốt của bóng để có tài liệu
  hoàn thiện.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: vi
lastmod: 2026-12-01
og_description: Tạo tài liệu Word trống bằng Python, sau đó thêm bóng cho một hình
  dạng, áp dụng hiệu ứng bóng và thay đổi độ trong suốt của bóng để có tài liệu hoàn
  thiện.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Tạo tài liệu Word trống và thêm đổ bóng cho hình dạng trong Python
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Create blank word document in Python, then learn how to add shadow
    to a shape, apply shadow effect, and change shadow opacity for polished documents.
  headline: Create blank word document and add shadow to shape in Python
  type: TechArticle
tags:
- Aspose.Words
- Python
- Word automation
- Shadow effect
title: Tạo tài liệu Word trống và thêm bóng cho hình dạng trong Python
url: /vi/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tạo tài liệu Word trống và thêm bóng cho hình dạng trong Python

Nếu bạn cần **tạo tài liệu Word trống** với Aspose.Words cho Python, hướng dẫn này sẽ chỉ cho bạn các bước chính xác. Bạn cũng sẽ khám phá **cách thêm bóng** cho một hình dạng, **áp dụng hiệu ứng bóng**, và **thay đổi độ mờ của bóng** để có vẻ ngoài chuyên nghiệp.

Một tài liệu trống là nền tảng cho mọi nhiệm vụ tự động hoá Word. Khi kết thúc tutorial này, bạn sẽ có thể tạo một file `.docx` rỗng, chèn một hình dạng, và tùy chỉnh giao diện bóng của nó — chỉ với vài dòng mã Python.

## Những gì bạn cần

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

* Python 3.8 hoặc mới hơn.
* Gói `aspose-words` (`pip install aspose-words`).
* Kiến thức cơ bản về lập trình Python.
* IDE hoặc trình soạn thảo văn bản mà bạn chọn.

Những điều kiện tiên quyết này đảm bảo mã chạy mà không cần cấu hình thêm.

## Tạo tài liệu Word trống – cài đặt ban đầu

Bước đầu tiên là khởi tạo một đối tượng `Document` rỗng. Đối tượng này đại diện cho một file Word hoàn toàn trống mà bạn có thể sau này điền nội dung.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` tạo ra một biểu diễn trong bộ nhớ của file `.docx` không có đoạn văn, bảng hay hình dạng nào. Bắt đầu từ một trang trắng giúp mọi định dạng bạn thêm vào được kiểm soát hoàn toàn.

## Thêm một hình dạng vào tài liệu

Bóng chỉ có thể được áp dụng cho một đối tượng vẽ. Ở đây chúng ta chèn một hình chữ nhật đơn giản vào trang đầu tiên.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` cung cấp một API tiện lợi để chèn các đối tượng. Hình dạng trở thành nút con đầu tiên của cây node trong tài liệu, điều này cần thiết cho bước tiếp theo để lấy hình dạng.

## Cách thêm bóng vào một hình dạng

Bây giờ chúng ta xác định hình dạng vừa chèn và bật bóng cho nó. Đối tượng `ShadowFormat` kiểm soát mọi khía cạnh hình ảnh của bóng.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Đặt `visible` thành `True` sẽ bật bóng. Nếu tài liệu không chứa hình dạng nào, `get_child` sẽ gây lỗi; vì vậy hãy chắc chắn rằng đã có một hình dạng trước khi gọi phương thức này (như chúng ta đã làm ở bước trước).

## Áp dụng cài đặt hiệu ứng bóng

Giao diện của bóng được định nghĩa bởi độ dịch, bán kính mờ và màu sắc. Điều chỉnh các giá trị này cho phép bạn mô phỏng ánh sáng thực tế.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` và `offset_y` di chuyển bóng so với hình dạng.
* `blur` xác định mức độ mờ của cạnh bóng.
* `color` cho phép bạn chọn bất kỳ giá trị RGB nào; màu đen là mặc định phổ biến.

Các tham số này cùng nhau tạo thành logic **áp dụng hiệu ứng bóng** mà bạn cần cho hầu hết các tài liệu.

## Thay đổi độ mờ của bóng để tinh chỉnh giao diện

Độ mờ kiểm soát mức độ trong suốt của bóng. Giá trị `0` là hoàn toàn trong suốt, trong khi `1` là hoàn toàn mờ.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

Bằng cách điều chỉnh `opacity`, bạn có thể tạo ra các dấu hiệu sâu nhẹ nhàng hoặc những bóng đậm, kịch tính. Đây là phần **thay đổi độ mờ của bóng** trong tutorial.

## Lưu tài liệu

Sau khi cấu hình bóng, ghi tài liệu ra đĩa. Bạn có thể mở file kết quả trong Microsoft Word để kiểm tra hiệu ứng.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

Khi mở *ShadowShape.docx*, bạn sẽ thấy một trang trống chứa một hình chữ nhật với bóng mềm, bán trong suốt, dịch 5 pt theo cả hai hướng.

![Kết quả của việc tạo tài liệu Word trống với một hình dạng có hiệu ứng bóng](https://example.com/placeholder-image.png){: .center-image alt="Kết quả của việc tạo tài liệu Word trống với một hình dạng có hiệu ứng bóng"}

*Hình ảnh trên hiển thị kết quả cuối cùng: một hình chữ nhật với bóng đã được áp dụng và hiển thị rõ ràng.*

## Ví dụ đầy đủ có thể chạy

Kết hợp tất cả các bước lại với nhau sẽ cho bạn một script tự chứa mà bạn có thể chạy ngay lập tức.

```python
import aspose.words as aw

def create_document_with_shadow(output_path: str):
    # Create a blank document
    doc = aw.Document()

    # Insert a rectangle shape
    builder = aw.DocumentBuilder(doc)
    builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)

    # Retrieve the shape and enable shadow
    shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
    shadow = shape.shadow_format
    shadow.visible = True

    # Configure shadow appearance
    shadow.offset_x = 5
    shadow.offset_y = 5
    shadow.blur = 3
    shadow.color = aw.drawing.Color.black

    # Change shadow opacity
    shadow.opacity = 0.5

    # Save the document
    doc.save(output_path)
    print(f"Document saved to {output_path}")

if __name__ == "__main__":
    create_document_with_shadow("ShadowShape.docx")
```

**Kết quả mong đợi:** Một file có tên *ShadowShape.docx* chứa một trang duy nhất với một hình chữ nhật tạo ra bóng mờ 50 % độ mờ, mờ nhẹ, dịch 5 pt.

## Những lỗi thường gặp và mẹo thực hành tốt

* **Sự tồn tại của hình dạng:** Luôn luôn thêm một hình dạng trước khi cố gắng truy cập `shadow_format` của nó. Việc cố gắng lấy một hình dạng không tồn tại sẽ gây ra `ValueError`.
* **Đơn vị:** Độ dịch và độ mờ được đo bằng điểm (1 pt = 1/72 in). Điều chỉnh các số này dựa trên bố cục cuối cùng của tài liệu.
* **Hiệu năng:** Bật bóng cho nhiều hình dạng có thể làm tăng kích thước file. Hãy sử dụng chúng một cách tiết kiệm cho tiêu đề hoặc đồ họa chú thích.
* **Độ nhất quán màu sắc:** Nếu tài liệu của bạn sử dụng bảng màu công ty, hãy đặt `shadow.color` sao cho phù hợp với bảng màu để đạt được giao diện đồng nhất.

## Kết luận

Bây giờ bạn đã biết cách **tạo tài liệu Word trống** trong Python, **thêm bóng cho hình dạng**, **áp dụng hiệu ứng bóng**, và **thay đổi độ mờ của bóng** để đạt được phong cách hình ảnh chuyên nghiệp. Ví dụ hoàn chỉnh minh họa một quy trình tối thiểu nhưng đầy đủ, có thể mở rộng cho các kịch bản phức tạp hơn như nhiều hình dạng, bóng gradient, hoặc độ mờ động dựa trên đầu vào của người dùng.

### Tiếp theo là gì?

* Khám phá **thêm bóng vào hình dạng** với các giá trị `ShapeType` khác nhau (ví dụ: `ELLIPSE`, `CLOUD`).
* Kết hợp bóng với các tùy chọn định dạng khác như bevels hoặc reflections.
* Tự động xử lý hàng loạt các tài liệu hiện có để thêm phong cách bóng nhất quán trên toàn bộ bộ báo cáo.

Hãy thoải mái thử nghiệm các tham số và tích hợp kỹ thuật này vào quy trình tạo tài liệu của riêng bạn. Chúc bạn lập trình vui vẻ!

## Bạn nên học gì tiếp theo?

Các tutorial sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Tạo Tài liệu Word Trống và Thêm Bóng cho Hình Dạng – Hướng Dẫn Python Đầy Đủ](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [Cách thêm bóng vào hình dạng Word bằng Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Thêm Bóng vào Hình Dạng trong Word với Python – Hướng Dẫn Toàn Diện](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}