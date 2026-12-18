---
category: general
date: 2026-12-01
description: Aspose.Words C# के साथ Word में आकृतियों को समूहित करना सीखें। यह चरण‑दर‑चरण
  गाइड आकृति निर्माण, समूह बनाना और दस्तावेज़ को सहेजने को कवर करता है।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: hi
lastmod: 2026-12-01
og_description: Aspose.Words C# का उपयोग करके Word में आकृतियों को कैसे समूहित करें।
  आयत, वृत्त बनाकर उन्हें प्रोग्रामेटिकली समूहित करने के लिए इस ट्यूटोरियल का पालन
  करें।
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Aspose.Words के साथ Word में आकृतियों को समूहित करने की पूरी C# गाइड
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Aspose.Words C# का उपयोग करके Word में आकृतियों को कैसे समूहित करें
url: /hi/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Word में आकृतियों को समूहित करने का तरीका Aspose.Words C# का उपयोग करके

यदि आपको रिपोर्ट, फ़्लायर या स्वचालित दस्तावेज़ के लिए **Word में आकृतियों को समूहित करने का तरीका** चाहिए, तो यह गाइड तैयार‑चलाने योग्य समाधान प्रदान करता है। Aspose.Words C# API का उपयोग करके आप आयत, दीर्घवृत्त या कस्टम ड्रॉइंग का कोई भी संयोजन बना सकते हैं और फिर उन्हें एकल समूह आकृति में बंडल कर सकते हैं जो एक इकाई की तरह व्यवहार करती है।

आकृतियों को समूहित करने से स्थिति निर्धारण, आकार बदलना और सामूहिक फ़ॉर्मेटिंग सरल हो जाता है—बिल्कुल वही जैसा आप Word UI में कई वस्तुओं को मैन्युअल रूप से चुनते समय देखते हैं। अगले अनुभागों में हम हर चरण को विस्तार से देखेंगे, प्रत्येक कॉल का महत्व समझाएंगे, और पूर्ण, चलाने योग्य कोड दिखाएंगे।

आप यह भी देखेंगे कि **Aspose.Words आकृति समूहित करने** सुविधा **C# Word shape API** के साथ कैसे एकीकृत होती है, **InsertGroupShape मेथड** का उपयोग कैसे किया जाता है, और नेस्टेड ग्रुप या विभिन्न दस्तावेज़ फ़ॉर्मेट जैसी किनारी स्थितियों पर क्या विचार करना चाहिए।

## आवश्यकताएँ

शुरू करने से पहले सुनिश्चित करें कि आपके पास हैं:

* .NET 6.0 (या बाद का) स्थापित – Aspose.Words .NET Standard 2.0+ का समर्थन करता है।
* एक वैध Aspose.Words लाइसेंस (या मुफ्त इवैल्यूएशन कुंजी) ताकि वॉटरमार्क न आएँ।
* Visual Studio 2022 (या कोई भी C# IDE) नमूना बनाने और चलाने के लिए।
* C# सिंटैक्स और Word ऑब्जेक्ट मॉडल की बुनियादी समझ।

`Aspose.Words` के अलावा कोई अतिरिक्त NuGet पैकेज आवश्यक नहीं है।

## चरण 1: प्रोजेक्ट सेट अप करें और नेमस्पेस आयात करें

एक नया कंसोल प्रोजेक्ट बनाएं और Aspose.Words पैकेज जोड़ें:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

फिर `Program.cs` खोलें और आवश्यक `using` निर्देश जोड़ें:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

ये नेमस्पेस **C# Word shape API** को उजागर करते हैं जो आपको आकृतियों को बनाने, स्थित करने और समूहित करने की सुविधा देता है।

## चरण 2: एक खाली दस्तावेज़ और DocumentBuilder बनाएं

`Document` Word फ़ाइल का प्रतिनिधित्व करता है, जबकि `DocumentBuilder` सामग्री सम्मिलित करने के लिए एक फ़्लुएंट इंटरफ़ेस प्रदान करता है।

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*यह क्यों महत्वपूर्ण है*: बिल्डर सम्मिलन बिंदु को ट्रैक करता है, इसलिए आप जो भी आकृति जोड़ते हैं वह कर्सर की वर्तमान स्थिति पर दिखाई देगी।

## चरण 3: व्यक्तिगत आकृतियों को परिभाषित करें

### 3.1 आयत आकृति

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 वृत्त (दीर्घवृत्त) आकृति

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*यह क्यों महत्वपूर्ण है*: `Left` सेट करने से वृत्त आयत के मूल बिंदु के सापेक्ष स्थित होता है, जो समूह बनाने के बाद दोनों आकृतियों के ओवरलैप को निर्धारित करता है।

## चरण 4: आकृतियों को एक साथ समूहित करें

Aspose.Words `InsertGroupShape` मेथड प्रदान करता है, जो `Shape` ऑब्जेक्ट्स की एक एरे लेता है और एक नया पैरेंट `Shape` लौटाता है जिसमें वे सम्मिलित होते हैं।

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### समूह क्या करता है

* सभी चाइल्ड आकृतियाँ Word में समूह को ड्रैग करने पर साथ‑साथ चलती हैं।
* समूह का आकार बदलने से प्रत्येक चाइल्ड अनुपातिक रूप से स्केल होता है।
* यदि बाद में विस्तृत नियंत्रण चाहिए तो आप `group.GetChildNodes(NodeType.Shape, true)` के माध्यम से व्यक्तिगत सदस्य तक पहुँच सकते हैं।

## चरण 5: दस्तावेज़ को सहेजें

अंत में, दस्तावेज़ को डिस्क पर लिखें। आप कोई भी समर्थित फ़ॉर्मेट (`.docx`, `.pdf`, `.html`, आदि) चुन सकते हैं। यहाँ हम इसे Word दस्तावेज़ के रूप में सहेजते हैं:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

जब आप `GroupShapeExample.docx` को Microsoft Word में खोलेंगे, तो आपको एक आयत के साथ एक वृत्त दिखाई देगा जो आंशिक रूप से ओवरलैप करता है, दोनों एक ही समूह के भीतर लॉक हैं।

## पूर्ण, चलाने योग्य उदाहरण

नीचे पूरा प्रोग्राम दिया गया है जिसे आप बिना किसी संशोधन के (लाइसेंस को छोड़कर) कॉपी, पेस्ट और चलाएँ।

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### अपेक्षित आउटपुट

प्रोग्राम चलाने पर एक पुष्टि पंक्ति प्रदर्शित होगी, जैसे:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

जनरेट किए गए `.docx` को खोलने पर समूहित आकृतियाँ ठीक वैसी ही दिखेंगी जैसा वर्णित है।

## सामान्य प्रश्न और किनारी‑स्थिति संभालना

| प्रश्न | उत्तर |
|----------|--------|
| **क्या मैं दो से अधिक आकृतियों को समूहित कर सकता हूँ?** | हाँ। `InsertGroupShape` में किसी भी संख्या में `Shape` ऑब्जेक्ट पास करें। |
| **यदि मुझे नेस्टेड ग्रुप चाहिए तो?** | पहले एक समूह बनाएं, फिर उस समूह को एक आकृति के रूप में ले कर दूसरे `InsertGroupShape` कॉल में पास करें। |
| **क्या समूह पुराने Word संस्करणों (जैसे Word 2003) में काम करेगा?** | Aspose.Words समूह को Office Open XML स्कीमा का उपयोग करके सहेजता है, जो Word 2007+ द्वारा समर्थित है। लेगेसी `.doc` फ़ाइलों के लिए पहले दस्तावेज़ को नए फ़ॉर्मेट में बदलना आवश्यक है। |
| **प्रोग्रामmatically समूह को कैसे अन‑ग्रुप करूँ?** | `group.GetChildNodes(NodeType.Shape, true)` पर इटररेट करें और प्रत्येक चाइल्ड को दस्तावेज़ में वापस डालें, फिर समूह आकृति को हटा दें। |
| **बहुत सारे समूहों से प्रदर्शन पर असर पड़ेगा?** | समूह बनाना स्वयं हल है; प्रदर्शन समस्या केवल तब आती है जब हजारों आकृतियों से निपटना पड़े, उस स्थिति में लेआउट को सरल करने पर विचार करें। |

## मजबूत आकृति समूहित करने के प्रो टिप्स

* समूहित करने के बाद यदि आपको विशिष्ट टेक्स्ट‑रैपिंग चाहिए तो प्रत्येक चाइल्ड आकृति पर `WrapType` सेट करें।
* समूह को पेज मार्जिन या कॉलम के सापेक्ष उत्तरदायी बनाने के लिए `RelativeHorizontalPosition` और `RelativeVerticalPosition` का उपयोग करें।
* यदि आप नहीं चाहते कि समूह के पीछे कोई बैकग्राउंड रंग दिखे तो समूह पर पारदर्शी फ़िल (`FillColor = System.Drawing.Color.Transparent`) लागू करें।
* **लाइसेंस पहले सेट करें**: `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` को किसी भी दस्तावेज़ बनाने से पहले कॉल करें ताकि इवैल्यूएशन वॉटरमार्क न आएँ।

## निष्कर्ष

इस ट्यूटोरियल में आपने **Aspose.Words C# लाइब्रेरी** का उपयोग करके **Word में आकृतियों को समूहित करने का तरीका** सीखा। हमने व्यक्तिगत आकृतियों को बनाने, उन्हें स्थित करने, **InsertGroupShape मेथड** का उपयोग करने, और परिणाम को सहेजने को कवर किया। प्रदान किए गए कोड के साथ आप अब जटिल डायग्राम निर्माण को स्वचालित कर सकते हैं, ब्रांडेड टेम्पलेट बना सकते हैं, या गतिशील रिपोर्ट तैयार कर सकते हैं जो संबंधित ग्राफ़िक्स को एक साथ रखती हैं।

आगे, **समूहित आकृति में टेक्स्ट जोड़ना**, **एनिमेशन इफ़ेक्ट लागू करना**, या **समूहित दस्तावेज़ को PDF में एक्सपोर्ट करना** जैसे संबंधित विषयों का अन्वेषण करें—ये सभी वही **Aspose.Words shape grouping** API के साथ संभव हैं।

हैप्पी कोडिंग, और अपने दस्तावेज़ ऑटोमेशन आवश्यकताओं के अनुसार विभिन्न आकृतियों, रंगों और समूह पदानुक्रमों के साथ प्रयोग करने में संकोच न करें!

## अगला क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API सुविधाओं में निपुण हो सकें और अपने प्रोजेक्ट्स में वैकल्पिक कार्यान्वयन दृष्टिकोणों का पता लगा सकें।

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}