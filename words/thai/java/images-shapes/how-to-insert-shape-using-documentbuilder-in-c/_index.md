---
category: general
date: 2026-11-28
description: แทรกรูปร่างโดยใช้ DocumentBuilder ใน C# เพื่อสร้างรูปทรงที่จัดกลุ่มในไฟล์
  DOCX ทำตามคู่มือ Aspose.Words แบบขั้นตอนต่อขั้นตอนพร้อมโค้ดเต็ม
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: th
lastmod: 2026-11-28
og_description: แทรกรูปร่างโดยใช้ DocumentBuilder ใน C# เพื่อสร้างรูปสี่เหลี่ยมที่จัดกลุ่มในไฟล์
  DOCX เรียนรู้โค้ดทั้งหมด เหตุผลที่แต่ละขั้นตอนสำคัญ และวิธีการขยายต่อไป
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: แทรกรูปทรงโดยใช้ DocumentBuilder ใน C# – คู่มือฉบับสมบูรณ์
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: วิธีแทรกรูปทรงโดยใช้ DocumentBuilder ใน C#
url: /th/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีแทรกรูปทรงโดยใช้ DocumentBuilder ใน C#

หากคุณต้องการ **แทรกรูปทรงโดยใช้ DocumentBuilder** ในไฟล์ .docx, บทเรียนนี้จะแสดงวิธีทำอย่างละเอียดด้วย Aspose.Words for .NET ไม่ว่าคุณจะสร้างสัญญา รายงาน หรือแผนภาพแบบกำหนดเอง คุณจะได้เรียนรู้การสร้างกลุ่มรูปทรง (GroupShape) เพิ่มรูปสี่เหลี่ยม (Rectangle) และบันทึกผลลัพธ์—ทั้งหมดในไม่กี่บรรทัดของ C# ที่กระชับ

การทำงานกับรูปทรงจะง่ายขึ้นเมื่อคุณเข้าใจความสัมพันธ์ระหว่าง **DocumentBuilder**, **GroupShape**, และอ็อบเจ็กต์ **Rectangle shape** แต่ละตัว เมื่ออ่านจบคุณจะมีโค้ดสแนปช็อตที่นำกลับมาใช้ใหม่ได้ รู้เหตุผลที่ต้องเรียกแต่ละเมธอด และพร้อมปรับใช้รูปแบบนี้กับรูปทรงประเภทอื่น ๆ

## ข้อกำหนดเบื้องต้น

ก่อนเริ่มทำโปรเจกต์ ตรวจสอบให้แน่ใจว่าคุณมี:

* .NET 6.0 (หรือใหม่กว่า) ติดตั้งอยู่
* ใบอนุญาต Aspose.Words for .NET ที่ถูกต้อง หรือใบอนุญาตทดลองใช้ชั่วคราว
* ความคุ้นเคยพื้นฐานกับ C# และ Visual Studio (หรือ IDE ที่คุณชื่นชอบ)

ไม่ต้องติดตั้งแพคเกจ NuGet เพิ่มเติมนอกจาก `Aspose.Words`

## สิ่งที่บทเรียนนี้ครอบคลุม

* การสร้าง `Document` ว่างเปล่าและ `DocumentBuilder`
* การแทรก **group shape** ที่ทำหน้าที่เป็นคอนเทนเนอร์
* การเพิ่ม **rectangle shape** เข้าไปในคอนเทนเนอร์
* การบันทึกเอกสารลงดิสก์
* การขยายรูปแบบนี้ไปยังรูปทรงประเภทอื่น ๆ

คุณจะได้เห็นโปรแกรมเต็มรูปแบบที่สามารถรันได้และการอธิบายสั้น ๆ เกี่ยวกับวัตถุประสงค์ของแต่ละขั้นตอน

## ขั้นตอนที่ 1: ตั้งค่าโปรเจกต์และนำเข้า namespace

สร้างโปรเจกต์คอนโซลใหม่และเพิ่มการอ้างอิง Aspose.Words:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

ในไฟล์ `Program.cs` นำเข้า namespace ที่จำเป็น:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Namespace เหล่านี้ทำให้คุณเข้าถึง `Document`, `DocumentBuilder` และคลาสที่เกี่ยวกับรูปทรงที่จำเป็นสำหรับ **การแทรกรูปทรงใน C#** 

## ขั้นตอนที่ 2: เริ่มต้น Document และ DocumentBuilder

สิ่งแรกที่คุณทำเมื่อ **ต้องการแทรกรูปทรงโดยใช้ DocumentBuilder** คือสร้าง `Document` ว่างเปล่าและผูก `DocumentBuilder` เข้ากับมัน Builder จะให้เมธอดแบบ fluent สำหรับเพิ่มเนื้อหา รวมถึงรูปทรงต่าง ๆ

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*ทำไมสิ่งนี้ถึงสำคัญ*: `Document` แทนไฟล์ Word ทั้งไฟล์ในหน่วยความจำ `DocumentBuilder` เป็น API หลักสำหรับเติมข้อมูลลงในเอกสารนั้น หากไม่มี Builder คุณจะไม่สามารถเรียก `InsertShape` หรือ `InsertGroupShape` ได้

## ขั้นตอนที่ 3: แทรก group shape เพื่อทำหน้าที่เป็นคอนเทนเนอร์

**Group shape** จะรวมวัตถุวาดหลาย ๆ ตัวให้เคลื่อนที่และปรับขนาดพร้อมกัน ซึ่งมีประโยชน์สำหรับไดอะแกรมเชิงประกอบหรือเมื่อคุณต้องการจัดการหลายรูปทรงเป็นหน่วยเดียว

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` จะคืนค่าอ็อบเจ็กต์ `GroupShape` ที่วางอยู่ที่ตำแหน่งเคอร์เซอร์ปัจจุบัน คุณสามารถปรับขนาด ตำแหน่ง หรือการหมุนภายหลังได้

## ขั้นตอนที่ 4: แทรก rectangle shape และเพิ่มเข้าไปใน group

ต่อไปเราจะเพิ่ม **rectangle shape**—หนึ่งในรูปทรงที่ใช้บ่อยที่สุด คุณสามารถเปลี่ยน `ShapeType.RECTANGLE` เป็น `ShapeType` อื่น ๆ (เช่น `ELLIPSE`, `POLYLINE`) เพื่อสร้างกราฟิกที่แตกต่างกัน

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*ทำไมต้องใช้ `AppendChild`*: รูปสี่เหลี่ยมถูกสร้างใน main story ของเอกสาร แต่เราต้องการให้มันเป็นส่วนหนึ่งของกลุ่ม `AppendChild` จะย้ายรูปสี่เหลี่ยมเข้าไปในคอลเลกชันภายในของกลุ่ม ทำให้รูปสี่เหลี่ยมรับการแปลงของกลุ่มด้วย

คุณยังสามารถตั้งค่าสีเติม, สไตล์เส้น, หรือข้อความภายในสี่เหลี่ยมได้:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

การตั้งค่าเหล่านี้เป็นตัวเลือกที่แสดงวิธีปรับแต่งลักษณะของรูปทรง

## ขั้นตอนที่ 5: บันทึกเอกสาร

สุดท้ายให้บันทึกเอกสารลงดิสก์ เมธอด `Save` จะเขียนไฟล์ DOCX โดยอัตโนมัติ รวมถึงรูปทรงที่จัดกลุ่มทั้งหมด

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

เมื่อเปิดไฟล์ที่สร้างขึ้นใน Microsoft Word คุณจะเห็นอ็อบเจ็กต์กลุ่มเดียวที่มีสี่เหลี่ยมสีฟ้าอ่อนพร้อมป้าย “Demo”

## ตัวอย่างเต็มที่สามารถรันได้

ด้านล่างเป็นโปรแกรมทั้งหมดที่คุณสามารถคัดลอก วาง และรันได้ รวมถึงคอมเมนต์ช่วยอธิบายบางส่วน

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### ผลลัพธ์ที่คาดหวัง

การรันโปรแกรมจะสร้างไฟล์ `GroupShape.docx` การเปิดไฟล์จะแสดง:

* **Group shape** หนึ่งอันที่บรรจุ **rectangle shape** หนึ่งอัน
* สี่เหลี่ยมมีขนาด 100 pt × 50 pt, เติมสีฟ้าอ่อน, มีขอบสีน้ำเงินเข้ม และข้อความ “Demo”
* สามารถเลือกกลุ่มทั้งหมดแล้วปรับขนาดหรือหมุนได้ ซึ่งจะส่งผลต่อสี่เหลี่ยมอย่างสม่ำเสมอ

## การขยายรูปแบบ

### เพิ่มรูปทรงอื่น ๆ

คุณสามารถต่อเติมรูปทรงเพิ่มเติม (เช่น `ShapeType.Ellipse`) ลงใน `GroupShape` เดียวกันได้:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### เปลี่ยนตำแหน่งของกลุ่ม

หลังจากเพิ่มรูปทรงลูกทั้งหมดแล้ว คุณอาจต้องการย้ายกลุ่มทั้งหมด:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### ใช้รูปทรงประเภทอื่น

Aspose.Words รองรับค่า `ShapeType` มากมาย เช่น `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture` แค่เปลี่ยน `ShapeType.Rectangle` เป็นสมาชิก enum ใด ๆ ก็จะได้ภาพที่แตกต่างกัน

## ข้อผิดพลาดทั่วไปและเคล็ดลับระดับมืออาชีพ

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| Shapes appear on the wrong page | The builder’s cursor was moved before inserting the group | Call `builder.MoveToDocumentEnd()` or set `builder.CurrentParagraph` before `InsertGroupShape`. |
| Group does not contain the shape | You called `InsertShape` after the group but forgot `AppendChild` | Always use `groupShape.AppendChild(shape)` to attach the shape to the group. |
| Saved file is corrupted | Missing license leads to evaluation watermarks that truncate the file | Apply a valid license (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## สรุป

คุณได้เรียนรู้วิธี **แทรกรูปทรงโดยใช้ DocumentBuilder** เพื่อสร้างกราฟิกแบบกลุ่มในเอกสาร Word ด้วย C# โซลูชันสมบูรณ์จะสร้าง `GroupShape`, เพิ่ม `Rectangle shape`, ปรับแต่งลักษณะของมัน และบันทึกไฟล์ จากนี้คุณสามารถทดลองใช้รูปทรงประเภทอื่น ๆ, สร้างหลายกลุ่ม, หรือกำหนดตำแหน่งแบบไดนามิกตามความต้องการของการสร้างเอกสารของคุณ

---

*ขั้นตอนต่อไป*: สำรวจการแปลง **group shape** (การหมุน, การสเกล), ฝัง **pictures** ภายในกลุ่ม, หรือสร้างแผนภาพแบบ flow‑chart โดยรวมหลายรูปทรงเข้าด้วยกัน ทั้งหมดนี้อิงพื้นฐาน **Aspose.Words DocumentBuilder** ที่แสดงในบทเรียนนี้

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่อธิบายในคู่มือนี้ แต่ละแหล่งรวมโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการใช้งานอื่น ๆ ในโปรเจกต์ของคุณ

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Insert Content Using DocumentBuilder in Aspose.Words for .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}