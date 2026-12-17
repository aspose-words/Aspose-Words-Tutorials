---
category: general
date: 2026-12-01
description: แทรกปุ่มคำสั่งลงในเอกสารด้วย ActiveX. เรียนรู้วิธีเพิ่มปุ่มโต้ตอบ ตั้งข้อความบนปุ่ม
  และเพิ่มคอนโทรล ActiveX ในไม่กี่ขั้นตอน.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: th
lastmod: 2026-12-01
og_description: แทรกปุ่มคำสั่งโดยใช้คอนโทรล ActiveX คู่มือนี้แสดงวิธีเพิ่มปุ่มโต้ตอบ
  ตั้งค่าข้อความบนปุ่ม และเพิ่มคอนโทรล ActiveX อย่างรวดเร็ว
og_image_alt: Diagram of a document with an inserted command button
og_title: แทรกปุ่มคำสั่งด้วย ActiveX – คู่มือทีละขั้นตอน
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
title: แทรกปุ่มคำสั่งลงในเอกสารด้วยคอนโทรล ActiveX
url: /th/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# แทรกปุ่มคำสั่งลงในเอกสารโดยใช้ ActiveX controls

หากคุณต้องการ **insert command button** ลงในเอกสาร, บทแนะนำนี้แสดงกระบวนการทั้งหมด คุณจะได้เห็นวิธีเพิ่มปุ่มแบบโต้ตอบ, ตั้งค่าข้อความบรรยาย, และฝัง ActiveX control ด้วยเพียงไม่กี่บรรทัดของโค้ด

นักพัฒนาหลายคนสงสัย **how to add button** objects ไปยังเลย์เอาต์สไตล์ Word โดยไม่ต้องเปิด UI ทั้งหมด เมื่ออ่านจบคู่มือนี้คุณจะมีโค้ดสั้นที่นำกลับมาใช้ใหม่ได้ซึ่งทำงานกับไลบรารี builder ที่รองรับ OLE ใด ๆ และคุณจะเข้าใจข้อผิดพลาดที่อาจเกิดขึ้นเกี่ยวกับขนาด, ตำแหน่ง, และการจัดการ caption

## ข้อกำหนดเบื้องต้น

* โปรเจกต์ .NET ที่กำหนดเป้าหมายเป็น .NET 6 หรือใหม่กว่า (โค้ดนี้ยังทำงานได้บน .NET Framework 4.8).  
* การอ้างอิงไปยังไลบรารีการสร้างเอกสารที่เปิดเผย `builder.insertForms2OleControl`.  
* ความคุ้นเคยพื้นฐานกับ C# และแนวคิด OLE/ActiveX.

ไม่จำเป็นต้องใช้แพ็กเกจ NuGet เพิ่มเติมนอกจากไลบรารี builder เอง.

## แทรกปุ่มคำสั่งด้วย document builder

ขั้นตอนแรกคือการเรียกเมธอด `insertForms2OleControl` ของ builder เมธอดนี้จะสร้าง OLE control ชนิด **CommandButton** และคืนค่าอินสแตนซ์ `Forms2OleControl` ที่คุณสามารถกำหนดค่าเพิ่มเติมได้.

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

**ทำไมวิธีนี้ถึงได้ผล:**  
`InsertForms2OleControl` ลงทะเบียนคอนโทรลเป็นวัตถุ OLE ซึ่งเอกสารโฮสต์จะถือว่าเป็นองค์ประกอบที่ฝังอยู่เช่นเดียวกัน เมธอดนี้คืนค่า wrapper ที่มีชนิดชัดเจน (`Forms2OleControl`) ที่เปิดเผยคุณสมบัติต่าง ๆ เช่น `Caption`, `Enabled` และ event hooks.

## เพิ่มปุ่มแบบโต้ตอบลงในเลย์เอาต์

เมื่อคอนโทรลมีอยู่ในเอกสารแล้ว คุณอาจต้องการทำให้มันโดดเด่นทางสายตาหรือผนวกพฤติกรรม UI เพิ่มเติม Builder ส่วนใหญ่จะมีเมธอดให้ตั้งค่าคุณสมบัติโดยตรงบนอ็อบเจ็กต์ที่คืนค่า.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**เคล็ดลับ:** เมื่อคุณวางแผนแจกจ่ายเอกสารให้ผู้ใช้ที่อาจมีการตั้งค่า DPI ของหน้าจอแตกต่างกัน ควรใช้หน่วย point (ตามที่แสดง) แทนค่าพิกเซล ซึ่งจะทำให้ปุ่มปรับขนาดอย่างถูกต้องบนอุปกรณ์ต่าง ๆ.

## ตั้งค่าข้อความปุ่ม (caption)

หนึ่งในความต้องการที่พบบ่อยที่สุดคือ **set button text** เพื่อให้ผู้ใช้ทราบว่าคอนโทรลทำอะไร คุณสมบัติ `Caption` ควบคุมป้ายชื่อที่มองเห็นได้บน CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

หากคุณต้องการเปลี่ยน caption ในภายหลังตามเงื่อนไขเวลารัน เพียงกำหนดสตริงใหม่ให้กับ `Caption` การเปลี่ยนแปลงจะถูกบันทึกใน OLE stream ดังนั้นเอกสารจะสะท้อนข้อความใหม่เมื่อเปิดครั้งต่อไป.

## เพิ่ม ActiveX control – ข้อควรพิจารณาสุดท้าย

เมื่อคุณ **add activex control** อ็อบเจ็กต์, โปรดคำนึงถึงสิ่งต่อไปนี้:

| ข้อพิจารณา                | คำแนะนำ                                            |
|------------------------------|---------------------------------------------------|
| การตั้งค่าความปลอดภัย            | ตรวจสอบให้แน่ใจว่าแอปพลิเคชันโฮสต์เชื่อถือ ActiveX control.   |
| ความเข้ากันได้                | ทดสอบบนเวอร์ชัน Office ที่ต่ำที่สุดที่คุณตั้งใจจะสนับสนุน. |
| การจัดการเหตุการณ์               | ส่วนใหญ่ของ builder จะให้คุณผูกเหตุการณ์ VBA หรือ .NET หลังการแทรก. |
| การทำซีเรียลไลซ์                | บันทึกเอกสารหลังการแก้ไขแต่ละครั้งเพื่อหลีกเลี่ยงการสูญเสียข้อมูล. |

ด้านล่างเป็นเวอร์ชันย่อที่รวมทุกขั้นตอนไว้ในเมธอดเดียวที่คุณสามารถนำกลับมาใช้ใหม่ทั่วทั้งโปรเจกต์ของคุณ:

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

**How to add button** ด้วยตัวช่วย:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

การรันโปรแกรมจะสร้างเอกสารที่มี CommandButton ทำงานเต็มรูปแบบพร้อมสำหรับการโต้ตอบของผู้ใช้.

## ผลลัพธ์ที่คาดหวัง

เมื่อคุณเปิดเอกสารที่สร้างขึ้นในโฮสต์ที่รองรับ (เช่น Microsoft Word) คุณควรเห็น:

* ปุ่มสี่เหลี่ยมที่ตำแหน่งห่างจากขอบซ้าย 200 pt และจากขอบบน 100 pt.  
* ขนาดของปุ่มคือ 150 pt × 50 pt.  
* ป้ายชื่อแสดง **Click Me** (หรือ caption ใด ๆ ที่คุณกำหนด).  

การคลิกปุ่มจะเรียกการทำงานเริ่มต้น (โดยทั่วไปเป็น placeholder ของ macro) เว้นแต่คุณจะผูกโค้ดเหตุการณ์แบบกำหนดเอง.

## ข้อผิดพลาดทั่วไปและวิธีหลีกเลี่ยง

| อาการ                              | สาเหตุ                              | วิธีแก้ |
|--------------------------------------|------------------------------------|-----|
| ปุ่มปรากฏเป็นกล่องว่าง       | แอปพลิเคชันโฮสต์บล็อก ActiveX   | ปรับการตั้งค่าความปลอดภัยหรือเซ็นคอนโทรล. |
| Caption ไม่แสดง                | ใช้ property ผิด (`Text` แทน `Caption`) | ใช้ `Caption` สำหรับ CommandButton controls. |
| ปุ่มจัดตำแหน่งไม่ตรง                  | ผสมหน่วยพิกเซลและจุด       | ใช้หน่วย point เท่านั้น; builder คาดหวังเป็น point. |

## ขั้นตอนต่อไป

* **Add interactive button** โดยเชื่อมคอนโทรลกับ VBA macro หรือ .NET event handler.  
* สำรวจ ActiveX control อื่น ๆ (เช่น `CheckBox`, `ComboBox`) ด้วยรูปแบบ `InsertForms2OleControl` เดียวกัน.  
* หากคุณต้องการ **add interactive button** ในหลายหน้า ให้ห่อหุ้มตรรกะการแทรกในคลาสยูทิลิตี้ตามที่แสดงด้านบน.

---

### สรุป

ตอนนี้คุณรู้วิธี **insert command button** ลงในเอกสาร, **add interactive button** ฟีเจอร์, **set button text**, และการ **add activex control** อย่างถูกต้องโดยใช้สคริปต์ C# อย่างง่าย ทดลองกับขนาด, caption, และการผูกเหตุการณ์ต่าง ๆ เพื่อปรับปุ่มให้สอดคล้องกับกระบวนการทำงานของแอปพลิเคชันของคุณ.

ขอให้เขียนโค้ดอย่างสนุกสนาน และอย่าลังเลที่จะแบ่งปันรูปแบบของคุณในคอมเมนต์!

## สิ่งที่คุณควรเรียนต่อไป

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดซึ่งต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานครบถ้วนพร้อมคำอธิบายทีละขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการนำไปใช้แบบอื่นในโปรเจกต์ของคุณ.

- [วิธีแทรกปุ่ม ActiveX ใน Word – ตั้งค่า Caption ของปุ่ม](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [วิธีตั้งค่าตำแหน่งปุ่มในเอกสาร Word ด้วย Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [สร้างเอกสาร Word เปล่าและเพิ่มปุ่ม ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}