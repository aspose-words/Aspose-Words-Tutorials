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
language: hi
lastmod: 2026-12-20
og_description: जावा का उपयोग करके वर्ड दस्तावेज़ में आयताकार आकार बनाएं, फिर वर्ड
  में आकारों को समूहित करें, रेखा आकार जोड़ें, भराव रंग सेट करें, और रेखा रंग सेट
  करें।
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: जावा के साथ वर्ड में आयताकार आकार बनाएं और आकारों को समूहित करें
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
title: जावा का उपयोग करके वर्ड में आयताकार आकार बनाएं और आकारों को समूहित करें
url: /hi/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Word में Java के साथ rectangle shape बनाएं और shapes को group करें

यदि आपको Java का उपयोग करके Word दस्तावेज़ में **rectangle shape बनाना** है, तो यह गाइड आपको बिल्कुल वही दिखाएगा। आप **Word में shapes को group करना**, **line shape जोड़ना**, **fill color सेट करना**, और **line color सेट करना** भी सीखेंगे—सब कुछ एक ही चलाने योग्य उदाहरण में।

Word को प्रोग्रामेटिकली संभालना अक्सर कई छोटे‑छोटे ऑब्जेक्ट्स को जुगलबंदी करने जैसा लगता है। यह ट्यूटोरियल अनुमान को हटाकर आपको हर कदम से ले जाता है, दस्तावेज़ को इनिशियलाइज़ करने से लेकर अंतिम फ़ाइल को सेव करने तक। अंत में आपके पास एक `.docx` फ़ाइल होगी जिसमें एक rectangle और एक line होगी, दोनों `GroupShape` के अंदर लिपटे हुए।

## Prerequisites

शुरू करने से पहले सुनिश्चित करें कि आपके पास है:

* Java 17 (या कोई भी हालिया JDK) स्थापित।
* Aspose.Words for Java लाइब्रेरी आपके प्रोजेक्ट में जोड़ी हुई (Maven Central coordinates: `com.aspose:aspose-words:23.12`)।
* Java सिंटैक्स और ऑब्जेक्ट‑ओरिएंटेड प्रोग्रामिंग की बुनियादी समझ।

कोई अतिरिक्त टूल्स आवश्यक नहीं हैं; कोड किसी भी प्लेटफ़ॉर्म पर चलता है जो Java को सपोर्ट करता है।

## Step 1: Create rectangle shape with DocumentBuilder

पहला काम एक खाली दस्तावेज़ बनाना और उसमें rectangle डालना है। बाद में यह rectangle एक grouped shape का हिस्सा बन जाएगा।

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

*इस कदम का महत्व:* `DocumentBuilder` एक हाई‑लेवल API प्रदान करता है जिससे आप ऑब्जेक्ट्स को सीधे दस्तावेज़ प्रवाह में डाल सकते हैं। पहले `GroupShape` बनाकर आप सुनिश्चित करते हैं कि rectangle और line दोनों एक ही कोऑर्डिनेट स्पेस शेयर करें, जिससे बाद में पोजिशनिंग पूर्वानुमेय हो जाती है।

## Step 2: Group shapes in Word using a GroupShape

`GroupShape` एक कैनवास की तरह काम करता है जिसमें कई चाइल्ड shapes रखे जा सकते हैं। rectangle को group में जोड़ने से वह व्यवस्थित रहता है और सामूहिक ट्रांसफ़ॉर्मेशन (जैसे दोनों shapes को एक साथ मूव करना) संभव हो जाता है।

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

*टिप:* `setLeft` और `setTop` को समायोजित करके rectangle को group के अंदर ठीक उसी जगह रखें जहाँ आपको चाहिए।

## Step 3: Add line shape to the group

अब हम एक line डालते हैं जो rectangle के समान कोऑर्डिनेट सिस्टम को शेयर करेगी। यह दिखाता है कि **line shape कैसे जोड़ें** एक grouped collection में।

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

*यह क्यों काम करता है:* line की दृश्य उपस्थिति उसकी चौड़ाई और `LineFormat` प्रॉपर्टीज़ से निर्धारित होती है, न कि उसकी ऊँचाई से। ऊँचाई को `0` सेट करने से line पूरी तरह क्षैतिज रहती है।

## Step 4: Set fill color for the rectangle

एक rectangle बिना fill के सफ़ेद पेज पर अदृश्य रहता है। **set fill color** का उपयोग करके इसे प्रमुख बनाएँ।

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*व्यावहारिक नोट:* `java.awt.Color` कई प्री‑डिफाइंड रंग प्रदान करता है। आप `new Color(r, g, b)` से कस्टम रंग भी बना सकते हैं।

## Step 5: Set line color for the line

इसी तरह, line को दिखने के लिए stroke color चाहिए। यह कदम **set line color** को दर्शाता है।

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*टिप:* `LineFormat` केवल रंग ही नहीं, dash style, weight, और end caps को भी नियंत्रित करता है। अधिक समृद्ध विज़ुअल्स के लिए `setWeight`, `setDashStyle` आदि का प्रयोग करें।

## Step 6: Save the document with the grouped shapes

अंत में, दस्तावेज़ को डिस्क पर लिखें। परिणामी फ़ाइल में rectangle और line दोनों एक ही group के अंदर होंगे।

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**अपेक्षित परिणाम:** Microsoft Word में `GroupShapeDemo.docx` खोलने पर एक हल्के‑ग्रे rectangle और एक नीली क्षैतिज line दिखेगी, दोनों को एक ही grouped ऑब्जेक्ट के रूप में चुना जा सकता है। आप उन्हें साथ‑साथ मूव, रिसाइज़ या रोटेट कर सकते हैं, जो प्रोग्रामेटिकली जटिल डायग्राम बनाने के लिए आदर्श है।

## Full, runnable example

नीचे पूरा प्रोग्राम बिना किसी भाग के छोड़े गया है। इसे `InsertGroupShapeDemo.java` फ़ाइल में कॉपी करें, Aspose.Words डिपेंडेंसी जोड़ें, और चलाएँ।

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

प्रोग्राम चलाने के लिए:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

जनरेट किया गया `GroupShapeDemo.docx` वर्तमान डायरेक्टरी में स्थित होगा।

## Common questions and edge cases

| Question | Answer |
|----------|--------|
| **Can I add more than two shapes?** | हाँ। प्रत्येक अतिरिक्त shape के लिए `group.appendChild(yourShape)` कॉल करें। |
| **What if I need a rotated group?** | समूह बनाने के बाद `group.setRotationAngle(angleInDegrees)` का उपयोग करके पूरी collection को घुमा सकते हैं। |
| **Is there a limit to the group size?** | समूह का आकार `insertGroupShape(width, height)` में पास किए गए आयामों से निर्धारित होता है। यदि आपके shapes वर्तमान सीमा से बाहर निकलते हैं तो इन मानों को बढ़ाएँ। |
| **How do I change the rectangle’s border?** | `rectangle.getLineFormat().setColor(Color.BLACK)` और `rectangle.getLineFormat().setWeight(1.0)` का उपयोग करके बॉर्डर का रंग और मोटाई सेट करें। |
| **What version of Aspose.Words is required?** | कोड Aspose.Words for Java 23.12 और बाद के संस्करणों के साथ काम करता है; पुराने संस्करणों में मेथड सिग्नेचर अलग हो सकते हैं। |

## Conclusion

आपने Java के साथ Word दस्तावेज़ में **rectangle shape बनाना**, **shapes को group करना**, **line shape जोड़ना**, **fill color सेट करना**, और **line color सेट करना** सीख लिया है। यह एंड‑टू‑एंड उदाहरण आपको प्रोग्रामेटिकली अधिक समृद्ध Word दस्तावेज़ बनाने की ठोस नींव देता है।

आगे आप खोज सकते हैं:

* **Shapes में टेक्स्ट लगाना** (`Shape.setText`)।
* **`ShapeType.OVAL` या `ShapeType.PICTURE`** का उपयोग करके अधिक विज़ुअल वैरायटी।
* **दस्तावेज़ को PDF में एक्सपोर्ट करना** (`doc.save("output.pdf", SaveFormat.PDF)`)।

विभिन्न रंग, आकार, और group ट्रांसफ़ॉर्मेशन के साथ प्रयोग करें ताकि आपके रिपोर्टिंग या डायग्राम‑जनरेशन की जरूरतें पूरी हों। हैप्पी कोडिंग!

## What Should You Learn Next?

नीचे दिए गए ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ हैं, जिससे आप अतिरिक्त API फीचर्स में महारत हासिल कर सकते हैं और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन अप्रोचेज़ को एक्सप्लोर कर सकते हैं।

- [Add rectangle shape and group shapes in Java](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create word document java – hide shape and set fill color](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}