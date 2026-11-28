---
category: general
date: 2026-11-28
description: เรียนรู้วิธีเพิ่มคอนโทรล ActiveX ใน C# — แทรกคอนโทรล ActiveX, เพิ่มปุ่มคำสั่ง,
  และบันทึกเอกสารเป็น DOCX คู่มือแบบขั้นตอนต่อขั้นตอนสำหรับไฟล์ Word ที่โต้ตอบได้
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: th
lastmod: 2026-11-28
og_description: วิธีเพิ่มคอนโทรล ActiveX ใน C# — แทรกคอนโทรล ActiveX, เพิ่มปุ่มคำสั่ง,
  และบันทึกเอกสารเป็น DOCX. ปฏิบัติตามคู่มือฉบับเต็มนี้สำหรับไฟล์ Word ที่โต้ตอบได้.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: วิธีเพิ่มคอนโทรล ActiveX ลงในเอกสาร Word ด้วย C#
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
title: วิธีเพิ่มคอนโทรล ActiveX ลงในเอกสาร Word ด้วย C#
url: /th/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีเพิ่มคอนโทรล ActiveX ลงในเอกสาร Word ด้วย C#

หากคุณต้องการ **how to add activex** ไปยังไฟล์ Microsoft Word คำแนะนำนี้จะแสดงขั้นตอนที่แม่นยำ คุณจะได้เห็นวิธีแทรกคอนโทรล ActiveX, เพิ่มปุ่มคำสั่ง, และสุดท้าย **save document as docx** โดยไม่ต้องออกจาก IDE.

การเพิ่มปุ่มโต้ตอบลงในเอกสาร Word เป็นความต้องการทั่วไปเมื่อคุณต้องการให้ผู้ใช้เรียกใช้แมโครหรือกระบวนการภายนอกโดยตรงจากไฟล์ ในส่วนต่อไปนี้เราจะครอบคลุมทุกอย่างที่คุณต้องการ—รวมถึงข้อกำหนดเบื้องต้น, รายการโค้ดเต็ม, และเคล็ดลับสำหรับจัดการกรณีขอบ.

## ข้อกำหนดเบื้องต้น

* .NET 6.0 หรือใหม่กว่า (ตัวอย่างทำงานกับ .NET Core และ .NET Framework)  
* ใบอนุญาตสำหรับ **Aspose.Words for .NET** (รุ่นทดลองฟรีใช้สำหรับการประเมิน)  
* Visual Studio 2022 หรือโปรแกรมแก้ไขที่รองรับ C# ใด ๆ  
* ความคุ้นเคยพื้นฐานกับ C# และ Word object model  

> **Pro tip:** ติดตั้งแพคเกจ NuGet ของ Aspose.Words ด้วย `dotnet add package Aspose.Words` เพื่อหลีกเลี่ยงการจัดการ DLL ด้วยตนเอง.

## ขั้นตอนที่ 1: ตั้งค่าโปรเจกต์และนำเข้า namespace

สร้างแอปพลิเคชันคอนโซลใหม่และเพิ่ม `using` directives ที่จำเป็น ขั้นตอนนี้เตรียมสภาพแวดล้อมสำหรับทำงานกับเอกสาร Word.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

`namespace` `Aspose.Words` มีคลาส `Document`, `DocumentBuilder`, และ `Forms2OleControl` ที่เราจะใช้เพื่อ **insert activex control**.

## ขั้นตอนที่ 2: สร้างเอกสาร Word ว่าง

บรรทัดแรกที่ทำงานได้ในบทแนะนำสร้างอ็อบเจกต์เอกสารใหม่ที่ว่างเปล่า อ็อบเจกต์นี้เป็นตัวแทนของไฟล์ `.docx` ทั้งหมดในหน่วยความจำ.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

การสร้าง `Document` ใหม่ช่วยให้แน่ใจว่าไม่มีการจัดรูปแบบที่ซ่อนอยู่ขัดขางคอนโทรล ActiveX ที่เราจะเพิ่มในภายหลัง.

## ขั้นตอนที่ 3: เริ่มต้น DocumentBuilder

`DocumentBuilder` เป็น Fluent API ของ Aspose.Words สำหรับแทรกเนื้อหา การเริ่มต้นมันทำให้ Builder เชื่อมต่อกับเอกสารที่เราสร้างไว้.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

การมี Builder ทำให้เราสามารถกำหนดตำแหน่งเคอร์เซอร์, เพิ่มย่อหน้า, และสำคัญที่สุดคือ **add interactive button**.

## ขั้นตอนที่ 4: แทรกปุ่มคำสั่ง ActiveX

ตอนนี้เราจริง ๆ **add command button**—คอนโทรล ActiveX ที่ปรากฏเป็นปุ่มที่คลิกได้ภายใน Word เมธอด `InsertForms2OleControl` จะคืนค่าอ็อบเจกต์ `Forms2OleControl` ที่เราสามารถกำหนดค่าได้.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

ค่า enum `Forms2OleControlType.CommandButton` บอก Aspose.Words ให้สร้างปุ่มคำสั่ง Windows มาตรฐาน หากคุณต้องการคอนโทรลอื่น (เช่น checkbox) ให้แทนที่ enum ตามต้องการ.

### ทำไมต้องใช้ Forms2OleControl?

* **Compatibility** – คอนโทรล ActiveX ได้รับการสนับสนุนเต็มรูปแบบโดย Microsoft Word บน Windows.  
* **Interactivity** – ผู้ใช้สามารถคลิกปุ่มเพื่อเรียกแมโคร, เปิด URL, หรือดำเนินการ COM object.  
* **Portability** – คอนโทรลถูกเก็บไว้ในแพ็กเกจ `.docx` ทำให้ไฟล์เป็นเอกสารเดียวที่บรรจุเอง.

## ขั้นตอนที่ 5: กำหนดข้อความแคปชันของปุ่ม

ปุ่มที่ไม่มีข้อความจะทำให้สับสน เมธอด `SetCaption` กำหนดป้ายชื่อที่ผู้ใช้เห็น.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

คุณยังสามารถปรับคุณสมบัติอื่น ๆ เช่น ขนาด, ฟอนต์, หรือชื่อแมโคร สำหรับการสาธิตอย่างรวดเร็ว แคปชัน “Click Me” ก็เพียงพอ.

## ขั้นตอนที่ 6: บันทึกเอกสารเป็นไฟล์ DOCX

สุดท้าย เรา **save document as docx** เมธอด `Save` จะเขียนการแสดงผลในหน่วยความจำลงดิสก์ พร้อมฝังคอนโทรล ActiveX ไว้ในไฟล์.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

ไฟล์ `ActiveXExample.docx` ตอนนี้มีปุ่มโต้ตอบที่ทำงานใน Microsoft Word (เฉพาะ Windows) การเปิดไฟล์ใน Word จะทำให้แสดง **add interactive button** ที่คลิกได้.

> **Note:** หากคุณเปิดไฟล์ที่สร้างบน macOS หรือใน Office Online คอนโทรล ActiveX จะปรากฏเป็นสถานะปิดใช้งาน เนื่องจากแพลตฟอร์มนั้นไม่สนับสนุน ActiveX.

## ตัวอย่างเต็มที่สามารถรันได้

รวมส่วนต่าง ๆ เข้าด้วยกัน นี่คือโปรแกรมเต็มที่คุณสามารถคัดลอก, วาง, และรันได้:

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

### ผลลัพธ์ที่คาดหวัง

การรันโปรแกรมจะพิมพ์:

```
Document created successfully: ActiveXExample.docx
```

เมื่อคุณเปิด `ActiveXExample.docx` ใน Microsoft Word (Windows) คุณจะเห็นปุ่มที่มีป้าย **Click Me** การคลิกจะไม่มีผลโดยค่าเริ่มต้นเนื่องจากไม่มีแมโครเชื่อมต่อ แต่คอนโทรลทำงานเต็มที่และสามารถเชื่อมต่อกับแมโคร VBA ในภายหลังได้.

## ความแตกต่างทั่วไปและกรณีขอบ

| Scenario | How to handle it |
|----------|------------------|
| **Add a macro to the button** | หลังจากแทรกคอนโทรล ใช้ Word object model (`Microsoft.Office.Interop.Word`) เพื่อกำหนดชื่อแมโครผ่าน `commandButton.MacroName = "MyMacro"` (ต้องใช้ COM interop). |
| **Change button size** | เรียก `commandButton.SetSize(width, height)` โดยที่ width และ height มีหน่วยเป็น points. |
| **Insert other ActiveX types** | แทนที่ `Forms2OleControlType.CommandButton` ด้วย `Forms2OleControlType.CheckBox`, `ComboBox` เป็นต้น. |
| **Target non‑Windows platforms** | ActiveX รองรับเฉพาะ Windows; พิจารณาใช้ content controls (`InsertContentControl`) เพื่อโต้ตอบข้ามแพลตฟอร์ม. |
| **Multiple buttons in one document** | ทำซ้ำขั้นตอน 3‑5 สำหรับแต่ละปุ่ม, ย้ายเคอร์เซอร์ของ builder ตามต้องการ (`builder.Writeln();`). |

## เคล็ดลับระดับมืออาชีพสำหรับการใช้งานที่มั่นคง

* **Dispose objects** – ห่อ `Document` และ `DocumentBuilder` ด้วย `using` หากคุณทำงานในแอปพลิเคชันขนาดใหญ่เพื่อปล่อยทรัพยากรที่ไม่ได้จัดการโดยเร็ว.  
* **Version compatibility** – Aspose.Words 24.10+ รองรับการแทรก ActiveX อย่างเต็มรูปแบบ เวอร์ชันเก่าอาจต้องใช้การเรียก API ที่แตกต่าง.  
* **Testing** – ควรทดสอบ DOCX ที่สร้างบนเวอร์ชัน Word เป้าหมายเสมอ เพราะการตั้งค่าความปลอดภัยอาจบล็อกคอนโทรล ActiveX โดยค่าเริ่มต้น.  
* **Security** – หากคุณแจกจ่ายเอกสารภายนอก ให้ลงลายเซ็นแมโคร (ถ้ามี) และแจ้งผู้ใช้ว่าไฟล์มีคอมโพเนนต์ ActiveX.

## สรุป

ตอนนี้คุณรู้แล้วว่า **how to add activex** คอนโทรลลงในเอกสาร Word ด้วย C# บทแนะนำได้ครอบคลุมการสร้างเอกสาร, **insert activex control**, **add command button**, การปรับแต่งแคปชันของปุ่ม, และ **save document as docx** ด้วยโค้ดที่สมบูรณ์และรันได้ คุณสามารถเริ่มสร้างไฟล์ Word โต้ตอบสำหรับเครื่องมือภายใน, รายงาน, หรือแบบฟอร์มการป้อนข้อมูลได้แล้ว.

### ขั้นตอนต่อไป

* สำรวจเหตุการณ์ **add interactive button** โดยเชื่อมโยงกับแมโคร VBA.  
* แทนที่ปุ่มคำสั่งด้วยคอนโทรล ActiveX ประเภทอื่น เช่น **insert activex control** → `Forms2OleControlType.CheckBox`.  
* ผสานคอนโทรล ActiveX กับ content controls ของ **Aspose.Words** เพื่อประสบการณ์ผู้ใช้ที่ดียิ่งขึ้น.  
* ตรวจสอบเอกสาร Aspose.Words ที่ [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) เพื่อการปรับแต่งเชิงลึก.

คุณสามารถทดลองโค้ด ปรับให้เข้ากับกระบวนการทำงานของคุณเอง และแชร์ผลลัพธ์ในความคิดเห็น!

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดซึ่งต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการนำไปใช้ทางเลือกในโครงการของคุณ.

- [วิธีเพิ่มคอนโทรล ActiveX ใน Word ด้วย C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [วิธีเพิ่มปุ่มคำสั่งโดยโปรแกรมในเอกสาร Word](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [สร้างเอกสาร Word โดยโปรแกรมและเพิ่มปุ่ม ActiveX](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}