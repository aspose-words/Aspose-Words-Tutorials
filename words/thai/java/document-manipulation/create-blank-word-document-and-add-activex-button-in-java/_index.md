---
category: general
date: 2026-12-20
description: Create blank Word document in Java with Aspose.Words and learn how to
  insert an ActiveX command button, set button dimensions, and save the file.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: th
lastmod: 2026-12-20
og_description: Create blank Word document in Java using Aspose.Words, then insert
  an ActiveX command button, set its dimensions, and save the result.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Create blank Word document and add ActiveX button in Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create blank Word document in Java with Aspose.Words and learn how
    to insert an ActiveX command button, set button dimensions, and save the file.
  headline: Create blank Word document and add ActiveX button in Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- ActiveX
- Word automation
title: สร้างเอกสาร Word ว่างและเพิ่มปุ่ม ActiveX ด้วย Java
url: /th/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# สร้างเอกสาร Word ว่างและเพิ่มปุ่ม ActiveX ใน Java

หากคุณต้องการ **สร้างเอกสาร Word ว่าง** ใน Java คู่มือนี้จะแสดงวิธีการโดยใช้ Aspose.Words คุณจะได้เรียนรู้ **วิธีแทรกปุ่ม ActiveX** ปรับขนาดของมัน และบันทึกไฟล์ขั้นสุดท้าย ขั้นตอนเหล่านี้ทำงานได้กับ JDK เวอร์ชันล่าสุดใดก็ได้และเวอร์ชันทดลองฟรีของ Aspose.Words for Java

การสร้างไฟล์ Word ด้วยโปรแกรมช่วยให้คุณหลีกเลี่ยงการจัดรูปแบบด้วยตนเองและทำให้สามารถสร้างรายงานอัตโนมัติได้ เมื่อจบบทเรียนนี้คุณจะมีไฟล์ `.docx` ที่มีปุ่มคำสั่ง ActiveX ที่มีป้ายว่า “Click Me”

## Prerequisites

- ติดตั้ง Java 17 หรือใหม่กว่า
- Maven หรือ Gradle สำหรับการจัดการ dependencies
- ใบอนุญาต Aspose.Words for Java (หรือเวอร์ชันประเมิน)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- ความรู้พื้นฐานการเขียนโปรแกรม Java

> **เคล็ดลับ:** เมื่อคุณรันตัวอย่างเป็นครั้งแรก Aspose.Words จะเขียนไฟล์ใบอนุญาตชั่วคราว เก็บไฟล์ไว้ข้างไฟล์ JAR ที่คอมไพล์เพื่อหลีกเลี่ยงคำเตือนการประเมิน

## สร้างเอกสาร Word ว่างด้วย Aspose.Words

ขั้นตอนแรกคือการสร้างอ็อบเจกต์ `Document` การสร้าง `Document` ว่างหมายถึงไฟล์ Word ใหม่ที่ไม่มีย่อหน้า ตาราง หรือองค์ประกอบอื่นใด

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` มี API แบบ fluent สำหรับเพิ่มเนื้อหา แทรกคอนโทรล และนำทางโครงสร้างเอกสาร ในขั้นตอนนี้ไฟล์ยังอยู่ในหน่วยความจำเท่านั้น; ยังไม่ได้เขียนลงดิสก์

## วิธีแทรกปุ่ม ActiveX ลงในเอกสาร Word

Aspose.Words เปิดเผยคลาส `Forms2OleControl` เพื่อทำงานกับคอนโทรล ActiveX รุ่นเก่า คำสั่งต่อไปนี้จะสร้างคอนโทรล **CommandButton** และวางเคอร์เซอร์ที่ตำแหน่งแทรก

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

เมธอด `insertForms2OleControl` จะคืนค่า handle ที่คุณสามารถกำหนดค่าได้ก่อนบันทึกเอกสาร นี่คือหัวใจของ **วิธีแทรกปุ่ม activex** ลงในไฟล์ Word ด้วย Java

## วิธีตั้งขนาดปุ่ม

ปุ่มที่เล็กเกินไปหรือจัดตำแหน่งไม่ตรงดูไม่เป็นมืออาชีพ คุณสามารถปรับความกว้าง ความสูง และพิกัดของมันผ่านคุณสมบัติของคอนโทรล

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

บรรทัดสี่บรรทัดนี้ตอบ **วิธีตั้งขนาดปุ่ม** อย่างแม่นยำ ค่าเหล่านี้ระบุเป็นจุด (1 pt = 1/72 inch) ซึ่งสอดคล้องกับระบบหน่วยวัดภายในของ Word

## ตั้งข้อความบนปุ่ม

ข้อความที่แสดงบนปุ่มถูกควบคุมโดยคุณสมบัติ `Caption` การตั้งป้ายชื่อที่ชัดเจนช่วยเพิ่มการใช้งาน

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

คุณสามารถแทนที่ `"Click Me"` ด้วยสตริงใดก็ได้ที่เหมาะกับแอปพลิเคชันของคุณ เช่น `"Submit"` หรือ `"Generate Report"`

## บันทึกและตรวจสอบไฟล์ Word

สุดท้าย ให้บันทึกเอกสารลงดิสก์ ไฟล์จะมีหน้าเปล่าและปุ่ม ActiveX ที่แทรกใหม่

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

หลังจากรันโปรแกรม เปิดไฟล์ `output/CommandButton.docx` ด้วย Microsoft Word คุณควรเห็นหน้าเดียวที่มีปุ่มวางอยู่ที่พิกัดที่คุณระบุ การคลิกปุ่มใน Word จะเรียกพฤติกรรมเริ่มต้นของ ActiveX (ซึ่งโดยทั่วไปไม่มีการทำงานใด ๆ เว้นแต่คุณจะแนบแมโคร)

### ผลลัพธ์ที่คาดหวัง

- ไฟล์ชื่อ `CommandButton.docx` อยู่ในโฟลเดอร์ `output`.
- เอกสารมีหนึ่งหน้าว่าง.
- ActiveX **CommandButton** แสดงที่ตำแหน่ง (100 pt, 150 pt) ขนาด 120 pt × 30 pt และป้าย “Click Me”.

## ตัวอย่างเต็มที่สามารถรันได้

ด้านล่างเป็นไฟล์ซอร์สเต็มที่คุณสามารถคัดลอกไปยัง IDE ของคุณได้ การนำเข้า (import) ที่จำเป็นทั้งหมดรวมอยู่แล้ว และโค้ดสอดคล้องกับโครงสร้างขั้นตอนที่อธิบายข้างต้น

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // 1. Create a new blank document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2. Insert an ActiveX CommandButton control
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);

        // 3. Set button dimensions and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin

        // 4. Define the button caption
        commandBtn.setCaption("Click Me");

        // 5. Save the document
        doc.save("output/CommandButton.docx");
    }
}
```

## คำถามทั่วไปและกรณีขอบ

| คำถาม | คำตอบ |
|----------|--------|
| **ปุ่มจะทำงานบนเวอร์ชัน Word ทั้งหมดหรือไม่?** | CommandButton เป็นคอนโทรล ActiveX รุ่นเก่าที่รองรับโดยเวอร์ชันเดสก์ท็อปของ Word บน Windows มันจะไม่ปรากฏใน Word สำหรับ macOS หรือ Word Online. |
| **ฉันสามารถเพิ่มแมโครจัดการคลิกโดยโปรแกรมได้หรือไม่?** | Aspose.Words ไม่ฝังโค้ด VBA คุณต้องเพิ่มแมโครด้วยตนเองหรือผ่าน Word object model หลังจากที่สร้างเอกสารแล้ว |
| **ถ้าฉันต้องการประเภทคอนโทรลอื่นล่ะ?** | แทนที่ `Forms2OleControlType.COMMAND_BUTTON` ด้วยค่า enum อื่น เช่น `CHECK_BOX` หรือ `OPTION_BUTTON`. |
| **จะเปลี่ยนฟอนต์หรือสีของปุ่มอย่างไร?** | ใช้เมธอด `setFontName`, `setFontSize` และ `setForeColor` บนวัตถุ `Forms2OleControl`. |
| **มีวิธีใดบ้างที่จะใส่ปุ่มลงในเอกสารที่มีอยู่แล้ว?** | โหลดไฟล์ที่มีอยู่ด้วย `new Document("Existing.docx")` แล้วทำตามขั้นตอนการแทรกเดียวกัน. |

## ขั้นตอนต่อไป

- สำรวจเทคนิค **create word document java** สำหรับการเพิ่มตาราง รูปภาพ และข้อความที่มีรูปแบบ
- รวมปุ่มกับแมโคร VBA เพื่อทำการกระทำที่กำหนดเองเมื่อผู้ใช้คลิก
- ใช้ฟีเจอร์ mail‑merge ของ Aspose.Words เพื่อสร้างจดหมายส่วนบุคคลที่มีคอนโทรล ActiveX
- สำหรับโซลูชันข้ามแพลตฟอร์ม พิจารณาใช้ Content Controls (`StructuredDocumentTag`) แทน ActiveX ซึ่งรองรับใน Word for the web

---

โดยการทำตามบทเรียนนี้ คุณจะรู้วิธี **สร้างเอกสาร Word ว่าง**, **แทรกปุ่มคำสั่ง ActiveX**, และ **ตั้งขนาดปุ่ม** ด้วย Java วิธีนี้ทำงานกับ JDK เวอร์ชันล่าสุดใดก็ได้และให้คุณควบคุมไฟล์ Word อย่างเต็มรูปแบบผ่านโปรแกรม ทำให้สามารถสร้างเอกสารอัตโนมัติสำหรับรายงาน แบบฟอร์ม และเทมเพลตแบบโต้ตอบได้

## คุณควรเรียนรู้อะไรต่อไป?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดซึ่งต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการทำงานแบบอื่นในโครงการของคุณ

- [สร้างเอกสาร Word ว่างและเพิ่มปุ่ม ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [วิธีแทรกปุ่มคำสั่งในเอกสาร Word ด้วย Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [วิธีสร้างเอกสาร Word ว่างด้วย Aspose.Words for Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}