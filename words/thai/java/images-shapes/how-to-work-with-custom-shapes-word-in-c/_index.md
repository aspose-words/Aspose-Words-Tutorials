---
category: general
date: 2026-12-01
description: เรียนรู้วิธีใช้ custom shapes ของ Word ใน C# เพื่อแทรกรูปสี่เหลี่ยม,
  จัดกลุ่มหลายรูป, และซ่อนรูปในเอกสาร Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: th
lastmod: 2026-12-01
og_description: Custom shapes word ใน C# ช่วยให้คุณแทรกรูปสี่เหลี่ยม, จัดกลุ่มหลายรูป,
  และซ่อนรูปคำด้วยเพียงไม่กี่บรรทัดของโค้ด.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: รูปร่างที่กำหนดเองใน Word ด้วย C# – แทรก, จัดกลุ่ม, และซ่อนรูปร่าง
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
title: วิธีทำงานกับรูปทรงกำหนดเองใน Word ด้วย C#
url: /th/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีการทำงานกับ custom shapes word ใน C#

หากคุณต้องการทำงานกับ custom shapes word ในไฟล์ .docx คำแนะนำนี้จะแสดงกระบวนการทั้งหมด คุณจะได้เรียนรู้วิธีแทรกรูปสี่เหลี่ยมผืนผ้า, จัดกลุ่มหลายรูป, และซ่อนรูป word ด้วย Aspose.Words for .NET

การสร้างและจัดการรูปในเอกสาร Word มักรู้สึกเหมือนเป็นงาน UI แยกต่างหาก แต่การควบคุมด้วยโค้ดทำให้ได้ผลลัพธ์ที่ทำซ้ำได้และอัตโนมัติ บทเรียนนี้ครอบคลุมทุกอย่างที่คุณต้องการ ตั้งแต่การตั้งค่าโปรเจกต์จนถึงตัวอย่างที่สามารถรันได้เต็มรูปแบบ

## Prerequisites

ก่อนเริ่มทำงาน โปรดตรวจสอบว่าคุณมี:

* .NET 6.0 SDK หรือใหม่กว่าติดตั้งอยู่  
* Visual Studio 2022 (หรือ IDE ใด ๆ ที่รองรับ .NET)  
* ใบอนุญาต Aspose.Words for .NET (รุ่นทดลองฟรีใช้สำหรับการทดสอบได้)  

คุณยังต้องอ้างอิงแพ็กเกจ NuGet `Aspose.Words` ด้วย:

```bash
dotnet add package Aspose.Words
```

## Create custom shapes in Word with C#

ขั้นตอนแรกคือการสร้างอ็อบเจ็กต์ `Document` ใหม่และ `DocumentBuilder` ตัวสร้างจะให้เมธอดสำหรับวางรูปใด ๆ ในเอกสาร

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

คลาส `Document` แทนไฟล์ .docx ทั้งหมด ในขณะที่ `DocumentBuilder` ทำงานเหมือนเคอร์เซอร์ที่ให้คุณเพิ่มย่อหน้า, ตาราง, และรูปต่าง ๆ

## Insert a rectangle shape

เพื่อสาธิต **insert rectangle shape** ให้เรียก `InsertShape` พร้อม `ShapeType.Rectangle` เมธอดนี้รับประเภทของรูปและความกว้าง/ความสูงเป็นหน่วยจุด (1 pt = 1/72 inch)

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

ตอนนี้สี่เหลี่ยมผืนผ้าอยู่บนหน้าปัจจุบัน คุณสามารถย้ายมันได้ในภายหลังโดยปรับคุณสมบัติ `Left` และ `Top` หากต้องการ

## Insert an ellipse shape (optional)

รูปวงรีเป็นคู่หูที่พบบ่อยของสี่เหลี่ยมผืนผ้า การเพิ่มวงรีทำตามรูปแบบเดียวกัน

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

รูปทั้งสองเป็นอ็อบเจ็กต์อิสระที่คุณสามารถจัดการแยกกันได้

## Group multiple shapes

เมื่อคุณต้องการจัดหลายรูปเป็นหน่วยเดียว คุณ **how to group shapes** โดยการสร้าง `GroupShape` กลุ่มทำหน้าที่เป็นคอนเทนเนอร์; การแปลงใด ๆ ที่นำไปใช้กับกลุ่มจะส่งผลต่อรูปลูกทั้งหมด

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

ในขั้นตอนนี้สี่เหลี่ยมผืนผ้าและวงรีถูก **group multiple shapes** เข้าด้วยกัน คุณสามารถหมุน, ปรับขนาด, หรือย้ายกลุ่มทั้งหมดได้ในคราวเดียว

## Hide a Word shape

บางครั้งคุณต้องการให้รูปอยู่ในโครงสร้างเอกสารแต่ไม่ให้ผู้อ่านเห็น คุณสมบัติ `Hidden` ทำหน้าที่ **hide word shape**

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

เมื่อ `Hidden` เป็น `true` รูปจะไม่ปรากฏในเอกสารที่แสดงผล แต่ยังคงอยู่ใน XML ซึ่งมีประโยชน์สำหรับเก็บเมตาดาต้าหรือพลาเซฮอลเดอร์ที่คุณจะเปิดเผยต่อไปโดยโปรแกรม

## Save the document containing the grouped shapes

สุดท้ายให้บันทึกเอกสารลงดิสก์ ไฟล์จะมีกลุ่มที่ซ่อนอยู่ ซึ่งคุณสามารถตรวจสอบได้โดยเปิดเอกสารใน Microsoft Word แล้วเปิด “Show hidden text” (File → Options → Display)

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

การรันโปรแกรมจะสร้างไฟล์ `GroupedShapes.docx` ในโฟลเดอร์ output การเปิดไฟล์จะแสดงไม่มีรูปที่มองเห็นได้เพราะกลุ่มถูกซ่อนอยู่ แต่ XML ยังคงอ้างอิงสี่เหลี่ยมผืนผ้าและวงรี

![ตัวอย่าง custom shapes word](https://example.com/images/custom-shapes-word.png "ตัวอย่าง custom shapes word")

*ภาพหน้าจอแสดงกลุ่มที่ซ่อนอยู่ (มองเห็นได้เฉพาะเมื่อเปิดแสดงข้อความที่ซ่อน)*

## Common variations and edge cases

### Adding more than two shapes

คุณสามารถเพิ่มรูปได้ไม่จำกัดจำนวนลงใน `GroupShape` เพียงเรียก `groupShape.AppendChild` สำหรับแต่ละรูปใหม่ จำไว้ว่าแต่ละรูปลูกต้องสร้างด้วยอินสแตนซ์ `DocumentBuilder` เดียวกัน; มิฉะนั้นจะเกิด `ArgumentException`

### Changing visibility after saving

หากต้องการเปิดเผยรูปที่ซ่อนไว้ในภายหลัง ให้โหลดเอกสาร, ค้นหากลุ่ม, แล้วตั้งค่า `Hidden = false`

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Positioning shapes relative to text

โดยค่าเริ่มต้น รูปที่แทรกจะถูกยึดกับย่อหน้าที่ `DocumentBuilder` อยู่ หากต้องการยึดกับหน้าเฉพาะหรือขอบกระดาษ ให้ปรับคุณสมบัติ `RelativeHorizontalPosition` และ `RelativeVerticalPosition`

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Compatibility with older Word versions

Aspose.Words เขียนในรูปแบบ Open XML สมัยใหม่ ซึ่ง Word 2007 ขึ้นไปสามารถอ่านได้ หากต้องการรองรับ Word 2003 ให้บันทึกเอกสารเป็น `.doc` แทน `.docx` API ของรูปยังคงเหมือนเดิม

## Practical tips

* **Pro tip:** ตั้งค่า `Shape.WrapType = WrapType.None` เมื่อคุณต้องการให้รูปลอยเหนือข้อความโดยไม่กระทบการจัดวาง  
* **Watch out for:** การเพิ่มรูปเข้าไปในกลุ่มที่มีอ็อบเจ็กต์รูปเดียวกันอยู่แล้วจะทำให้เกิด `InvalidOperationException` ควรสร้างรูปใหม่ก่อนทำการเพิ่ม  
* **Performance note:** การจัดกลุ่มรูปจำนวนมากอาจทำให้ไฟล์ขนาดใหญ่ขึ้น เนื่องจากเรขาคณิตของแต่ละรูปถูกเก็บแยกกัน หากคุณต้องการภาพรวมแบบเดียวกัน ควรพิจารณาวาดรูปเดียวที่มีเส้นทางซับซ้อนแทนการใช้กลุ่ม

## Full source listing

ด้านล่างเป็นโปรแกรมที่พร้อมรันเต็มรูปแบบ คัดลอกไปยังโปรเจกต์คอนโซลใหม่, ทำการรีสโตร์แพ็กเกจ NuGet, แล้วดำเนินการ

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

การรันโปรแกรมจะสร้างไฟล์ `GroupedShapes.docx` การเปิดไฟล์ใน Word จะไม่แสดงรูปใด ๆ เว้นแต่เปิดแสดงข้อความที่ซ่อนอยู่ ซึ่งยืนยันว่า **hide word shape** ทำงานตามที่คาดหวัง

## Conclusion

คุณได้เรียนรู้วิธีใช้ **custom shapes word** ใน C# เพื่อแทรกสี่เหลี่ยมผืนผ้า, **group multiple shapes**, และ **hide word shape** เมื่อจำเป็น ตัวอย่างเต็มแสดงขั้นตอนการทำงานที่คุณสามารถปรับใช้กับสถานการณ์การสร้างเอกสารที่ซับซ้อนขึ้น เช่น แผนภาพไดนามิก, พลาเซฮอลเดอร์สำหรับข้อมูลภายหลัง, หรือเทมเพลตเชิงโต้ตอบ

**Next steps**

* สำรวจประเภทรูปอื่น ๆ เช่น `ShapeType.Polygon` หรือ `ShapeType.Line`  
* ผสานรูปที่จัดกลุ่มกับ content controls เพื่อสร้างเทมเพลตที่นำกลับมาใช้ใหม่ได้  
* เรียนรู้วิธีส่งออกเอกสารเป็น PDF พร้อมคงคุณสมบัติของรูป

ลองปรับเปลี่ยนโค้ด, ปรับขนาด, หรือเพิ่มข้อความภายในรูปได้ตามต้องการ การเชี่ยวชาญ custom shapes word จะเปิดประตูสู่การทำอัตโนมัติ Word ที่ซับซ้อนเกินกว่าข้อความธรรมดา ขอให้สนุกกับการเขียนโค้ด!

## What Should You Learn Next?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีโค้ดตัวอย่างทำงานครบถ้วนพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานแบบต่าง ๆ ในโปรเจกต์ของคุณ

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create rectangle shape and group multiple shapes in C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [How to group shapes in Word using C# and Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}