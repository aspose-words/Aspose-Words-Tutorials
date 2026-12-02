---
category: general
date: 2026-12-01
description: C# में कस्टम शेप्स वर्ड का उपयोग करके आयताकार आकार डालना, कई आकारों को
  समूहित करना, और वर्ड दस्तावेज़ में वर्ड आकार को छिपाना सीखें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: hi
lastmod: 2026-12-01
og_description: C# में कस्टम शेप्स वर्ड आपको आयताकार आकार डालने, कई आकारों को समूहित
  करने और कुछ ही कोड लाइनों से वर्ड आकार को छिपाने की सुविधा देता है।
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: C# में कस्टम शैप्स वर्ड – शैप्स को सम्मिलित करें, समूहित करें और छिपाएँ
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
title: C# में कस्टम शैप्स वर्ड के साथ कैसे काम करें
url: /hi/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# में कस्टम शेप्स वर्ड के साथ कैसे काम करें

यदि आपको .docx फ़ाइल में कस्टम शेप्स वर्ड के साथ काम करना है, तो यह गाइड पूरी प्रक्रिया दिखाता है। आप सीखेंगे कि कैसे rectangle shape डालें, कई shapes को group करें, और Aspose.Words for .NET का उपयोग करके word shape को hide करें।

Word दस्तावेज़ों में shapes बनाना और प्रबंधित करना अक्सर एक अलग UI कार्य जैसा लगता है, लेकिन प्रोग्रामेटिक नियंत्रण आपको दोहराने योग्य, स्वचालित परिणाम देता है। यह ट्यूटोरियल सब कुछ कवर करता है, प्रोजेक्ट सेटअप से लेकर पूरी तरह चलने वाले उदाहरण तक।

## पूर्वापेक्षाएँ

* .NET 6.0 SDK या बाद का संस्करण स्थापित हो  
* Visual Studio 2022 (या कोई भी IDE जो .NET का समर्थन करता हो)  
* Aspose.Words for .NET लाइसेंस (टेस्टिंग के लिए फ्री ट्रायल काम करता है)  

आपको `Aspose.Words` NuGet पैकेज का रेफ़रेंस भी चाहिए:

```bash
dotnet add package Aspose.Words
```

## C# के साथ Word में कस्टम शेप्स बनाएं

पहला कदम एक नया `Document` ऑब्जेक्ट और एक `DocumentBuilder` बनाना है। बिल्डर आपको दस्तावेज़ में कहीं भी shapes रखने के लिए मेथड्स देता है।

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

`Document` क्लास पूरी .docx फ़ाइल का प्रतिनिधित्व करता है, जबकि `DocumentBuilder` एक कर्सर की तरह काम करता है जो आपको पैराग्राफ, टेबल और shapes जोड़ने की अनुमति देता है।

## एक rectangle shape डालें

**insert rectangle shape** दिखाने के लिए, `InsertShape` को `ShapeType.Rectangle` के साथ कॉल करें। यह मेथड shape प्रकार और उसकी चौड़ाई/ऊँचाई पॉइंट्स में लेता है (1 pt = 1/72 inch)।

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

अब rectangle वर्तमान पृष्ठ पर मौजूद है। आवश्यकता पड़ने पर आप इसके `Left` और `Top` प्रॉपर्टीज़ को समायोजित करके इसे बाद में ले जा सकते हैं।

## एक ellipse shape डालें (वैकल्पिक)

एक rectangle का सामान्य साथी ellipse है। ellipse जोड़ना वही पैटर्न फॉलो करता है।

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

दोनों shapes स्वतंत्र ऑब्जेक्ट हैं जिन्हें आप व्यक्तिगत रूप से हेर-फेर कर सकते हैं।

## कई shapes को group करें

जब आप कई shapes को एक इकाई के रूप में ट्रीट करना चाहते हैं, तो आप **how to group shapes** `GroupShape` बनाकर कर सकते हैं। समूह एक कंटेनर की तरह कार्य करता है; समूह पर लागू कोई भी ट्रांसफ़ॉर्मेशन सभी चाइल्ड shapes को प्रभावित करता है।

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

इस बिंदु पर rectangle और ellipse **group multiple shapes** साथ में हो गए हैं। आप समूह को पूरी तरह से घुमा, आकार बदल या ले जा सकते हैं।

## Word shape को hide करें

कभी-कभी आपको एक shape को दस्तावेज़ संरचना में मौजूद रखना होता है लेकिन पाठक को दिखाई नहीं देना चाहिए। `Hidden` प्रॉपर्टी **hide word shape** को लागू करती है।

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

जब `Hidden` `true` होता है, तो shape रेंडर किए गए दस्तावेज़ में दिखाई नहीं देता, फिर भी वह XML में बना रहता है। यह मेटाडेटा या प्लेसहोल्डर को संग्रहीत करने के लिए उपयोगी है, जिन्हें आप बाद में प्रोग्रामेटिक रूप से प्रकट कर सकते हैं।

## समूहित shapes वाली दस्तावेज़ को सहेजें

अंत में, दस्तावेज़ को डिस्क पर लिखें। फ़ाइल में छिपा हुआ समूह होगा, जिसे आप Microsoft Word में दस्तावेज़ खोलकर “Show hidden text” (File → Options → Display) टॉगल करके सत्यापित कर सकते हैं।

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

प्रोग्राम चलाने पर आउटपुट फ़ोल्डर में `GroupedShapes.docx` बनता है। फ़ाइल खोलने पर कोई दृश्य shape नहीं दिखता क्योंकि समूह छिपा हुआ है, लेकिन XML अभी भी rectangle और ellipse को संदर्भित करता है।

![कस्टम शेप्स वर्ड उदाहरण](https://example.com/images/custom-shapes-word.png "कस्टम शेप्स वर्ड उदाहरण")

*स्क्रीनशॉट छिपे हुए समूह को दर्शाता है (केवल तब दिखाई देता है जब hidden text सक्षम हो)।*

## सामान्य विविधताएँ और किनारे के मामले

### दो से अधिक shapes जोड़ना

आप किसी भी संख्या में shapes को `GroupShape` में जोड़ सकते हैं। प्रत्येक नए shape के लिए बस `groupShape.AppendChild` कॉल करें। ध्यान रखें कि प्रत्येक चाइल्ड को उसी `DocumentBuilder` इंस्टेंस के साथ बनाना चाहिए; अन्यथा आपको `ArgumentException` मिलेगा।

### सहेजने के बाद दृश्यता बदलना

यदि आपको बाद में किसी छिपे हुए shape को प्रकट करना है, तो दस्तावेज़ लोड करें, समूह को खोजें, और `Hidden = false` सेट करें।

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### टेक्स्ट के सापेक्ष shapes की स्थिति निर्धारित करना

डिफ़ॉल्ट रूप से, डाली गई shapes उस पैराग्राफ से एंकर होती हैं जहाँ बिल्डर स्थित है। उन्हें किसी विशिष्ट पृष्ठ या मार्जिन से एंकर करने के लिए `RelativeHorizontalPosition` और `RelativeVerticalPosition` प्रॉपर्टीज़ को समायोजित करें।

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### पुराने Word संस्करणों के साथ संगतता

Aspose.Words आधुनिक Open XML फ़ॉर्मेट लिखता है, जिसे Word 2007 और बाद के संस्करण पढ़ सकते हैं। यदि आपको Word 2003 का समर्थन चाहिए, तो दस्तावेज़ को `.doc` के रूप में सहेजें, `.docx` के बजाय। shape API समान रहती है।

## व्यावहारिक टिप्स

* **Pro tip:** जब आप चाहते हैं कि shape टेक्स्ट के ऊपर फ्लोट करे और लेआउट को प्रभावित न करे, तो `Shape.WrapType = WrapType.None` सेट करें।  
* **Watch out for:** यदि आप उसी shape instance को दो बार समूह में जोड़ते हैं तो `InvalidOperationException` फेंका जाएगा। हमेशा नया shape बनाकर जोड़ें।  
* **Performance note:** कई shapes को group करने से फ़ाइल आकार बढ़ सकता है क्योंकि प्रत्येक shape की geometry अलग से संग्रहीत होती है। यदि आपको केवल एक दृश्य संयोजन चाहिए, तो समूह के बजाय जटिल पाथ वाले एक ही shape को ड्रॉ करने पर विचार करें।

## पूर्ण स्रोत सूची

नीचे पूरा, तैयार‑से‑चलाने वाला प्रोग्राम दिया गया है। इसे एक नए कंसोल प्रोजेक्ट में कॉपी करें, NuGet पैकेज रिस्टोर करें, और निष्पादित करें।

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

प्रोग्राम चलाने पर `GroupedShapes.docx` बनता है। Word में फ़ाइल खोलने पर कोई दृश्य shape नहीं दिखता जब तक hidden text प्रदर्शित न किया जाए, जिससे यह पुष्टि होती है कि **hide word shape** अपेक्षित रूप से काम किया।

## निष्कर्ष

अब आप जानते हैं कि C# में **custom shapes word** का उपयोग करके rectangle shape कैसे डालें, **group multiple shapes** कैसे बनाएं, और आवश्यकता पड़ने पर **hide word shape** कैसे लागू करें। पूरा उदाहरण एक व्यावहारिक वर्कफ़्लो दर्शाता है जिसे आप अधिक जटिल दस्तावेज़‑जनरेशन परिदृश्यों जैसे डायनामिक डायग्राम, बाद में डेटा के लिए प्लेसहोल्डर, या इंटरैक्टिव टेम्पलेट में अनुकूलित कर सकते हैं।

**अगले कदम**

* अन्य shape प्रकारों जैसे `ShapeType.Polygon` या `ShapeType.Line` का अन्वेषण करें।  
* समूहित shapes को content controls के साथ मिलाकर पुन: उपयोग योग्य टेम्पलेट बनाएं।  
* shape गुणों को संरक्षित रखते हुए दस्तावेज़ को PDF में निर्यात करना सीखें।

कोड के साथ प्रयोग करने, आयाम समायोजित करने, या shapes के अंदर टेक्स्ट जोड़ने में संकोच न करें। कस्टम शेप्स वर्ड में महारत हासिल करने से आप साधारण टेक्स्ट से परे उन्नत Word ऑटोमेशन की दुनिया में प्रवेश करेंगे। Happy coding!

## आगे आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स करीबी संबंधित विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में निपुण हो सकें और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन अप्रोच का अन्वेषण कर सकें।

- [Aspose.Words DocumentBuilder का उपयोग करके C# में shape कैसे डालें और कई shapes को group करें](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [C# में rectangle shape बनाएं और कई shapes को group करें](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [C# और Aspose.Words का उपयोग करके Word में shapes को कैसे group करें](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}