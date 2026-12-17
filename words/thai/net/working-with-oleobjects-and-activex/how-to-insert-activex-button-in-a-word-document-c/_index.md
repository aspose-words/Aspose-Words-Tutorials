---
category: general
date: 2026-11-28
description: เรียนรู้วิธีแทรกปุ่มคำสั่ง ActiveX ในเอกสาร Word ด้วย C# เพิ่มปุ่มคำสั่ง
  ตั้งค่าคำบรรยายของปุ่ม และสร้างปุ่มโต้ตอบด้วย Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: th
lastmod: 2026-11-28
og_description: วิธีแทรกปุ่มคำสั่ง ActiveX ในเอกสาร Word ด้วย C# ทำตามคู่มือขั้นตอนต่อขั้นตอนเพื่อเพิ่มปุ่ม
  ตั้งค่าคำบรรยายของปุ่ม และสร้างปุ่มที่โต้ตอบได้.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: วิธีแทรกปุ่ม ActiveX ในเอกสาร Word (C#) – คู่มือฉบับสมบูรณ์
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
title: วิธีแทรกปุ่ม ActiveX ในเอกสาร Word (C#)
url: /th/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีแทรกปุ่ม ActiveX ในเอกสาร Word (C#)

หากคุณต้องการรู้ **วิธีแทรก ActiveX** คอนโทรลลงในไฟล์ Word คำแนะนำนี้จะแสดงขั้นตอนที่แน่นอนด้วย Aspose.Words for .NET คุณจะ **เพิ่มปุ่มคำสั่ง**, **ตั้งค่าคำบรรยายของปุ่ม**, และ **สร้างปุ่มเชิงโต้ตอบ** ที่ทำงานเมื่อเปิดเอกสาร

การสร้างปุ่มเชิงโต้ตอบในเอกสาร Word มีประโยชน์สำหรับแบบฟอร์ม, แม่แบบ, หรือสถานการณ์ใด ๆ ที่ผู้ใช้ต้องเรียกแมโครหรือการกระทำภายนอก ส่วนต่อไปนี้จะพาคุณผ่านทุกรายละเอียด ตั้งแต่การตั้งค่าโปรเจกต์จนถึงการทดสอบไฟล์ *.docx* สุดท้าย

## ข้อกำหนดเบื้องต้น

ก่อนเริ่มทำงาน โปรดตรวจสอบว่าคุณมี:

- .NET 6.0 SDK หรือใหม่กว่า  
- Visual Studio 2022 (หรือ IDE ใด ๆ ที่รองรับ C#)  
- ใบอนุญาต Aspose.Words for .NET ที่ใช้งานได้ (รุ่นทดลองฟรีใช้เพื่อประเมิน)  
- ความคุ้นเคยพื้นฐานกับ C# และแนวคิดเอกสาร Word  

ไม่จำเป็นต้องเพิ่ม NuGet package ใด ๆ นอกจาก **Aspose.Words**  

## ขั้นตอนที่ 1: ตั้งค่า Aspose.Words ในโปรเจกต์ของคุณ

1. สร้างโปรเจกต์คอนโซลใหม่:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. เพิ่มแพ็กเกจ Aspose.Words:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. เปิดไฟล์ `Program.cs` ที่สร้างขึ้น; คุณจะเขียนโค้ดทั้งหมดในไฟล์นี้เพื่อความง่าย

> **เคล็ดลับ:** หากคุณมีใบอนุญาตแบบชำระเงิน ให้เรียก `License license = new License(); license.SetLicense("Aspose.Words.lic");` ที่จุดเริ่มต้นของ `Main` เพื่อหลีกเลี่ยงลายน้ำการประเมิน  

## ขั้นตอนที่ 2: สร้างเอกสารเปล่าใหม่

ส่วนแรกของ **วิธีแทรก ActiveX** คือการมีอ็อบเจ็กต์ `Document` ที่จะทำงานด้วย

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

`DocumentBuilder` จะวางเคอร์เซอร์, แทรกข้อความ, รูปภาพ, และที่สำคัญสำหรับเรา คือคอนโทรล ActiveX  

## ขั้นตอนที่ 3: เพิ่มปุ่มคำสั่ง (ขั้นตอน “add command button”)

คอนโทรล ActiveX จะถูกแทรกผ่านเมธอด `InsertForms2OleControl` ที่นี่เราจะวาง **ปุ่มคำสั่ง** ที่ตำแหน่งเฉพาะบนหน้า

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

ค่า enum `OleControlType.CommandButton` บอก Aspose.Words ให้สร้างปุ่มที่สามารถยกเหตุการณ์คลิกเมื่อเอกสารเปิดใน Word  

## ขั้นตอนที่ 4: ตั้งค่าคำบรรยายของปุ่ม (ขั้นตอน “set button caption”)

ปุ่มที่ไม่มีป้ายชื่อจะทำให้ผู้ใช้สับสน ใช้คุณสมบัติ `Caption` เพื่อกำหนดข้อความที่ผู้ใช้จะเห็น

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

คุณยังสามารถปรับคุณสมบัติดูอื่น ๆ เช่น `ForeColor`, `BackColor` หรือ `Font` ได้ คุณสมบัติเหล่านี้เป็นส่วนของคลาส `Forms2OleControl` และทำงานเช่นเดียวกับคอนโทรล WinForms ปกติ  

## ขั้นตอนที่ 5: บันทึกเอกสารที่มีปุ่ม

เมื่อตั้งค่าปุ่มเรียบร้อยแล้ว ให้บันทึกเอกสารลงดิสก์

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

เมื่อคุณเปิด `CommandButton.docx` ใน Microsoft Word คุณจะเห็นปุ่มที่สามารถคลิกได้โดยมีข้อความ **Click Me!** หากการตั้งค่าความปลอดภัยของแมโครอนุญาต การคลิกปุ่มจะเรียก Action เริ่มต้น (คุณสามารถผูกกับแมโคร VBA ได้ในภายหลัง)  

## ขั้นตอนที่ 6: สร้างปุ่มเชิงโต้ตอบ – ทดสอบผลลัพธ์

เพื่อยืนยันว่าปุ่มทำงานเชิงโต้ตอบจริง ๆ:

1. เปิดไฟล์ที่บันทึกไว้ใน Microsoft Word  
2. หาก **Design Mode** ปิดอยู่ คุณจะเห็นปุ่มปกติที่สามารถคลิกได้  
3. เปิด **Design Mode** (Developer → Design Mode) เพื่อแก้ไขคุณสมบัติหรือกำหนดแมโคร  

> **ทำไมวิธีนี้ถึงได้ผล:** คอนโทรล ActiveX จะถูกเก็บเป็นอ็อบเจ็กต์ OLE ภายในแพ็กเกจ *.docx* Word จะตีความข้อมูล OLE และเรนเดอร์คอนโทรลในเวลารันไทม์ ทำให้คุณได้ UI ที่เป็นชีวิตและเชิงโต้ตอบ  

## ข้อผิดพลาดทั่วไปเมื่อเรียนรู้วิธีแทรก ActiveX

| อาการ | สาเหตุ | วิธีแก้ |
|---------|-------|-----|
| ปุ่มไม่ปรากฏใน Word | พิกัดสี่เหลี่ยมอยู่ด้านนอกขอบหน้ากระดาษ | ใช้ `builder.PageSetup` เพื่อดึงขนาดหน้าและเก็บสี่เหลี่ยมไว้ภายใน |
| คำบรรยายว่าง | คุณสมบัติ `Caption` ถูกตั้งหลังจากบันทึกเอกสาร | ตั้งค่า `Caption` **ก่อน** เรียก `doc.Save` เสมอ |
| คำเตือนความปลอดภัยเมื่อเปิดไฟล์ | การตั้งค่าความปลอดภัยของแมโคร/ActiveX ใน Word | แนะนำผู้ใช้ให้เปิดใช้งานควบคุม ActiveX สำหรับตำแหน่งของเอกสาร หรือเซ็นเอกสารด้วยดิจิทัล |
| ควบคุมดูบิดเบี้ยว | อัตราส่วนความกว้าง/ความสูงไม่ถูกต้อง | ปรับค่าของ `RectangleF` เพื่อรักษาอัตราส่วนที่เหมาะสม (เช่น 120 × 30 จุด) |

## โค้ดต้นฉบับเต็ม – สร้างปุ่มเอกสาร Word ในไฟล์เดียว

ด้านล่างเป็นโปรแกรมเต็มที่สามารถรันได้ซึ่งสาธิต **วิธีแทรก ActiveX**, **เพิ่มปุ่มคำสั่ง**, **ตั้งค่าคำบรรยายของปุ่ม**, และ **สร้างปุ่มเชิงโต้ตอบ** บันทึกเป็น `Program.cs` แล้วรันด้วย `dotnet run`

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

**ผลลัพธ์ที่คาดหวัง:** หลังจากรันโปรแกรม คอนโซลจะแสดงเส้นทางไฟล์ และเมื่อเปิด `CommandButton.docx` ที่สร้างขึ้น จะเห็นปุ่มที่มีข้อความ **Click Me!** อยู่ห่างจากขอบซ้ายและบนของหน้า 100 pt  

## ขยายโซลูชัน – ขั้นตอนต่อไป

ตอนนี้คุณรู้แล้วว่า **วิธีแทรก ActiveX** และมีตัวอย่าง **การสร้างปุ่มเอกสาร Word** ที่ทำงานได้แล้ว คุณสามารถสำรวจต่อได้:

- **กำหนดแมโคร VBA** ให้กับปุ่ม (`commandButton.OnClick = "MyMacro"` ผ่านตัวแก้ไขแมโครของ Word)  
- **เพิ่มคอนโทรล ActiveX อื่น** เช่น `CheckBox`, `ComboBox`, หรือ `TextBox` (เปลี่ยนค่า enum `OleControlType`)  
- **การจัดรูปแบบปุ่ม**  

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีโค้ดตัวอย่างทำงานครบถ้วนพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการทำงานแบบอื่นในโปรเจกต์ของคุณ

- [วิธีเพิ่มปุ่ม ActiveX ในเอกสาร Word ด้วย Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Create Word Document with ActiveX Button – C# Guide](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}