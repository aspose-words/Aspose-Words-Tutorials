---
category: general
date: 2026-12-20
description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: th
lastmod: 2026-12-20
og_description: สร้างรูปสี่เหลี่ยมในเอกสาร Word ด้วย Java จากนั้นจัดกลุ่มรูปใน Word
  เพิ่มรูปเส้น ตั้งค่าสีเติม และตั้งค่าสีเส้น
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: สร้างรูปสี่เหลี่ยมและจัดกลุ่มรูปใน Word ด้วย Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create rectangle shape in a Word document using Java, then group shapes
    in Word, add line shape, set fill color, and set line color.
  headline: Create rectangle shape and group shapes in Word with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: สร้างรูปสี่เหลี่ยมผืนผ้าและจัดกลุ่มรูปใน Word ด้วย Java
url: /th/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# สร้างรูปสี่เหลี่ยมและจัดกลุ่มรูปใน Word ด้วย Java

หากคุณต้องการ **สร้างรูปสี่เหลี่ยม** ในเอกสาร Word ด้วย Java คู่มือนี้จะแสดงวิธีทำอย่างละเอียด คุณยังจะได้เรียนรู้การ **จัดกลุ่มรูปใน Word**, **เพิ่มรูปเส้น**, **ตั้งค่าสีเติม**, และ **ตั้งค่าสีเส้น** — ทั้งหมดในตัวอย่างที่สามารถรันได้ในครั้งเดียว

การทำงานกับ Word ผ่านโปรแกรมมักรู้สึกเหมือนต้องจัดการกับวัตถุเล็ก ๆ จำนวนมาก บทเรียนนี้จะขจัดความสับสนโดยพาคุณผ่านทุกขั้นตอน ตั้งแต่การเริ่มต้นเอกสารจนถึงการบันทึกไฟล์สุดท้าย เมื่อเสร็จสิ้นคุณจะได้ไฟล์ `.docx` ที่มีรูปสี่เหลี่ยมและเส้น ทั้งสองอยู่ภายใน `GroupShape`

## Prerequisites

ก่อนเริ่มทำงาน โปรดตรวจสอบว่าคุณมี:

* Java 17 (หรือ JDK รุ่นใหม่ใดก็ได้) ติดตั้งอยู่
* ไลบรารี Aspose.Words for Java เพิ่มเข้าในโปรเจกต์ของคุณ (พิกัด Maven Central: `com.aspose:aspose-words:23.12`)
* ความคุ้นเคยพื้นฐานกับไวยากรณ์ Java และการเขียนโปรแกรมเชิงวัตถุ

ไม่ต้องใช้เครื่องมือเพิ่มเติม; โค้ดสามารถทำงานบนแพลตฟอร์มใดก็ได้ที่รองรับ Java

## Step 1: Create rectangle shape with DocumentBuilder

งานแรกคือสร้างเอกสารเปล่าและแทรกรูปสี่เหลี่ยม รูปสี่เหลี่ยมนี้จะถูกนำไปเป็นส่วนหนึ่งของกลุ่มรูปในภายหลัง

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Initialize a new empty document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Insert a rectangle shape (300 × 200 points) as a container
        // This container will later hold the rectangle and the line.
        GroupShape group = builder.insertGroupShape(300, 200);
```

*เหตุผลที่ขั้นตอนนี้สำคัญ:* `DocumentBuilder` ให้ API ระดับสูงสำหรับแทรกวัตถุโดยตรงเข้าสู่โฟลว์ของเอกสาร การสร้าง `GroupShape` ก่อนจะทำให้รูปสี่เหลี่ยมและเส้นใช้ระบบพิกัดเดียวกัน ทำให้การกำหนดตำแหน่งในขั้นต่อไปคาดเดาได้ง่าย

## Step 2: Group shapes in Word using a GroupShape

`GroupShape` ทำหน้าที่เหมือนแคนวาสที่สามารถบรรจุรูปย่อยหลายรูป การเพิ่มรูปสี่เหลี่ยมเข้าไปในกลุ่มช่วยให้จัดระเบียบได้ดีและสามารถทำการแปลงร่วมกัน (เช่น ย้ายรูปทั้งสองพร้อมกัน)

```java
        // Create a rectangle shape
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);          // Width in points
        rectangle.setHeight(80);          // Height in points
        rectangle.setLeft(10);            // X‑offset inside the group
        rectangle.setTop(10);             // Y‑offset inside the group

        // Add the rectangle to the group
        group.appendChild(rectangle);
```

*เคล็ดลับ:* ปรับค่า `setLeft` และ `setTop` เพื่อกำหนดตำแหน่งของรูปสี่เหลี่ยมให้ตรงตามที่ต้องการภายในกลุ่ม

## Step 3: Add line shape to the group

ต่อไปเราจะใส่เส้นที่ใช้ระบบพิกัดเดียวกับรูปสี่เหลี่ยม ขั้นตอนนี้แสดงวิธี **add line shape** ไปยังคอลเลกชันที่จัดกลุ่ม

```java
        // Create a line shape
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);               // Length of the line
        line.setHeight(0);                // Height is zero for a straight line
        line.setLeft(120);                // Position it to the right of the rectangle
        line.setTop(40);                  // Align vertically with the rectangle

        // Add the line to the same group
        group.appendChild(line);
```

*เหตุผลที่วิธีนี้ทำงาน:* รูปแบบการแสดงผลของเส้นกำหนดโดยความกว้างและคุณสมบัติ `LineFormat` ไม่ได้โดยความสูง การตั้งค่าความสูงเป็น `0` ทำให้เส้นอยู่ในแนวนอนอย่างสมบูรณ์

## Step 4: Set fill color for the rectangle

รูปสี่เหลี่ยมที่ไม่มีการเติมสีจะมองไม่เห็นบนหน้าขาว ใช้ **set fill color** เพื่อทำให้มันโดดเด่น

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*หมายเหตุเชิงปฏิบัติ:* `java.awt.Color` มีสีที่กำหนดไว้ล่วงหน้ามากมาย คุณยังสามารถสร้างสีกำหนดเองด้วย `new Color(r, g, b)` ได้อีกด้วย

## Step 5: Set line color for the line

เช่นเดียวกับรูปสี่เหลี่ยม เส้นก็ต้องการสีเส้นเพื่อให้มองเห็นได้ ขั้นตอนนี้แสดงวิธี **set line color**

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*เคล็ดลับ:* `LineFormat` ควบคุมไม่เพียงแต่สี แต่ยังรวมถึงสไตล์เส้น, ความหนา, และปลายเส้น ใช้ `setWeight`, `setDashStyle` ฯลฯ เพื่อสร้างภาพที่หลากหลายยิ่งขึ้น

## Step 6: Save the document with the grouped shapes

สุดท้ายให้บันทึกเอกสารลงดิสก์ ไฟล์ที่ได้จะมีรูปสี่เหลี่ยมและเส้น ทั้งสองอยู่ในกลุ่มเดียวกัน

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**ผลลัพธ์ที่คาดหวัง:** เปิดไฟล์ `GroupShapeDemo.docx` ด้วย Microsoft Word จะเห็นรูปสี่เหลี่ยมสีเทาอ่อนและเส้นสีฟ้าแนวนอน ทั้งสองเลือกได้เป็นอ็อบเจ็กต์ที่จัดกลุ่มเดียวกัน คุณสามารถย้าย, ปรับขนาด, หรือหมุนได้พร้อมกัน ซึ่งเหมาะสำหรับการสร้างไดอะแกรมซับซ้อนโดยอัตโนมัติ

## Full, runnable example

ด้านล่างเป็นโปรแกรมเต็มรูปแบบโดยไม่มีส่วนใดถูกละเว้น คัดลอกไปยังไฟล์ `InsertGroupShapeDemo.java` เพิ่ม dependency ของ Aspose.Words แล้วรัน

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Step 2: Insert a GroupShape that will act as a container
        GroupShape group = builder.insertGroupShape(300, 200);

        // Step 3: Create a rectangle, configure its size, position and fill
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);
        rectangle.setHeight(80);
        rectangle.setLeft(10);
        rectangle.setTop(10);
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
        group.appendChild(rectangle);

        // Step 4: Create a line, set its dimensions, position and color
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);
        line.setHeight(0);
        line.setLeft(120);
        line.setTop(40);
        line.getLineFormat().setColor(java.awt.Color.BLUE);
        group.appendChild(line);

        // Step 5: Save the document
        doc.save("GroupShapeDemo.docx");
    }
}
```

รันโปรแกรมด้วยคำสั่ง:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

ไฟล์ `GroupShapeDemo.docx` ที่สร้างขึ้นจะอยู่ในไดเรกทอรีปัจจุบัน

## Common questions and edge cases

| Question | Answer |
|----------|--------|
| **Can I add more than two shapes?** | Yes. Call `group.appendChild(yourShape)` for every additional shape. |
| **What if I need a rotated group?** | After creating the group, use `group.setRotationAngle(angleInDegrees)` to rotate the entire collection. |
| **Is there a limit to the group size?** | The group size is defined by the dimensions you pass to `insertGroupShape(width, height)`. Increase these values if your shapes extend beyond the current bounds. |
| **How do I change the rectangle’s border?** | Use `rectangle.getLineFormat().setColor(Color.BLACK)` and `rectangle.getLineFormat().setWeight(1.0)` to set border color and thickness. |
| **What version of Aspose.Words is required?** | The code works with Aspose.Words for Java 23.12 and later; earlier versions may have different method signatures. |

## Conclusion

คุณได้เรียนรู้วิธี **create rectangle shape** ในเอกสาร Word ด้วย Java, **group shapes in Word**, **add line shape**, **set fill color**, และ **set line color** ตัวอย่างแบบครบวงจรนี้ให้พื้นฐานที่มั่นคงสำหรับการสร้างเอกสาร Word ที่ซับซ้อนโดยอัตโนมัติ

ต่อไปลองสำรวจ:

* **Applying text to shapes** (`Shape.setText`)  
* **Using `ShapeType.OVAL` or `ShapeType.PICTURE`** เพื่อเพิ่มความหลากหลายของภาพ  
* **Exporting the document to PDF** (`doc.save("output.pdf", SaveFormat.PDF)`)

อย่ากลัวที่จะทดลองสี, ขนาด, และการแปลงกลุ่มต่าง ๆ เพื่อให้ตรงกับความต้องการของการรายงานหรือการสร้างไดอะแกรมของคุณเอง ขอให้สนุกกับการเขียนโค้ด!

## What Should You Learn Next?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีโค้ดตัวอย่างทำงานเต็มรูปแบบพร้อมคำอธิบายขั้นตอนเพื่อช่วยคุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการทำงานอื่น ๆ ในโปรเจกต์ของคุณ

- [Add rectangle shape and group shapes in Java](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create word document java – hide shape and set fill color](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}