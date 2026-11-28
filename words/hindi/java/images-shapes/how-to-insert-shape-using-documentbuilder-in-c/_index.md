---
category: general
date: 2026-11-28
description: C# में DocumentBuilder का उपयोग करके DOCX फ़ाइल में समूहित आकार बनाने
  के लिए आकार सम्मिलित करें। पूर्ण कोड के साथ इस चरण‑दर‑चरण Aspose.Words गाइड का पालन
  करें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: hi
lastmod: 2026-11-28
og_description: C# में DocumentBuilder का उपयोग करके DOCX फ़ाइल में समूहित आयताकार
  आकार बनाने के लिए आकार सम्मिलित करें। पूर्ण कोड जानें, प्रत्येक चरण का महत्व समझें,
  और इसे कैसे विस्तारित किया जाए।
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: C# में DocumentBuilder का उपयोग करके आकार सम्मिलित करें – पूर्ण गाइड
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
title: C# में DocumentBuilder का उपयोग करके आकार कैसे सम्मिलित करें
url: /hi/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# DocumentBuilder का उपयोग करके C# में shape कैसे डालें

यदि आपको .docx फ़ाइल में **DocumentBuilder का उपयोग करके shape डालना** है, तो यह ट्यूटोरियल आपको Aspose.Words for .NET के साथ इसे कैसे करें, बिल्कुल दिखाता है। चाहे आप कॉन्ट्रैक्ट, रिपोर्ट या कस्टम डायग्राम बना रहे हों, आप एक group shape बनाना, एक rectangle जोड़ना, और परिणाम को सहेजना सीखेंगे—सिर्फ कुछ संक्षिप्त C# लाइनों में।

Shapes के साथ काम करना सरल हो जाता है जब आप **DocumentBuilder**, **GroupShape**, और व्यक्तिगत **Rectangle shape** ऑब्जेक्ट्स के बीच संबंध को समझ लेते हैं। इस गाइड के अंत तक आपके पास एक पुन: उपयोग योग्य कोड स्निपेट होगा, आप जानेंगे कि प्रत्येक कॉल क्यों आवश्यक है, और आप अन्य shape प्रकारों के लिए इस पैटर्न को अनुकूलित करने के लिए तैयार होंगे।

## आवश्यकताएँ

* .NET 6.0 (या बाद का) स्थापित हो।
* एक वैध Aspose.Words for .NET लाइसेंस या अस्थायी मूल्यांकन लाइसेंस।
* C# और Visual Studio (या कोई भी पसंदीदा IDE) की बुनियादी परिचितता।

`Aspose.Words` के अलावा कोई अतिरिक्त NuGet पैकेज आवश्यक नहीं है।

## इस ट्यूटोरियल में क्या कवर किया गया है

* एक खाली `Document` और एक `DocumentBuilder` बनाना।
* एक **group shape** डालना जो कंटेनर के रूप में कार्य करता है।
* कंटेनर में एक **rectangle shape** जोड़ना।
* दस्तावेज़ को डिस्क पर सहेजना।
* पैटर्न को अन्य shape प्रकारों तक विस्तारित करना।

आप पूरी, चलाने योग्य प्रोग्राम और प्रत्येक चरण के उद्देश्य की संक्षिप्त चर्चा देखेंगे।

## चरण 1: प्रोजेक्ट सेट अप करें और नेमस्पेस इम्पोर्ट करें

एक नया कंसोल प्रोजेक्ट बनाएं और Aspose.Words रेफ़रेंस जोड़ें:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

`Program.cs` में आवश्यक नेमस्पेस इम्पोर्ट करें:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

इन नेमस्पेस से आपको `Document`, `DocumentBuilder`, और shape‑संबंधित क्लासेज़ तक पहुंच मिलती है जो **C# shape insertion** के लिए आवश्यक हैं।

## चरण 2: दस्तावेज़ और DocumentBuilder को इनिशियलाइज़ करें

जब आप **DocumentBuilder का उपयोग करके shape डालना** चाहते हैं, तो सबसे पहला काम एक खाली `Document` बनाना और उस पर `DocumentBuilder` संलग्न करना है। बिल्डर कंटेंट जोड़ने के लिए फ्लुएंट मेथड्स प्रदान करता है, जिसमें shapes भी शामिल हैं।

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*क्यों यह महत्वपूर्ण है*: `Document` मेमोरी में पूरे Word फ़ाइल का प्रतिनिधित्व करता है। `DocumentBuilder` उस दस्तावेज़ को भरने के लिए मुख्य API है। बिल्डर के बिना आप `InsertShape` या `InsertGroupShape` नहीं कॉल कर सकते।

## चरण 3: कंटेनर के रूप में एक group shape डालें

एक **group shape** कई ड्रॉइंग ऑब्जेक्ट्स को समूहित करता है ताकि वे साथ में मूव और स्केल हों। यह कॉम्पोजिट डायग्राम या जब आप कई shapes को एक इकाई के रूप में ट्रीट करना चाहते हैं, तब उपयोगी है।

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` वर्तमान कर्सर स्थान पर स्थित एक `GroupShape` ऑब्जेक्ट लौटाता है। आप बाद में इसका आकार, स्थिति, या रोटेशन समायोजित कर सकते हैं।

## चरण 4: एक rectangle shape डालें और उसे समूह में जोड़ें

अब हम एक **rectangle shape** जोड़ते हैं—जो सबसे सामान्य shape प्रकारों में से एक है। आप `ShapeType.RECTANGLE` को किसी भी अन्य `ShapeType` (जैसे `ELLIPSE`, `POLYLINE`) से बदलकर विभिन्न ग्राफिक्स बना सकते हैं।

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*हम `AppendChild` क्यों उपयोग करते हैं*: rectangle दस्तावेज़ की मुख्य कहानी में बनाया जाता है, लेकिन हम चाहते हैं कि वह समूह का हिस्सा हो। `AppendChild` rectangle को समूह के आंतरिक संग्रह में ले जाता है, जिससे वह समूह के ट्रांसफ़ॉर्मेशन को विरासत में लेता है।

आप rectangle के अंदर fill color, line style, या टेक्स्ट भी सेट कर सकते हैं:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

ये वैकल्पिक सेटिंग्स दर्शाती हैं कि shape की उपस्थिति को कैसे कस्टमाइज़ किया जा सकता है।

## चरण 5: दस्तावेज़ सहेजें

अंत में, दस्तावेज़ को डिस्क पर सहेजें। `Save` मेथड स्वचालित रूप से DOCX फ़ाइल लिखता है, जिसमें सभी समूहित shapes शामिल होते हैं।

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

जब आप उत्पन्न फ़ाइल को Microsoft Word में खोलेंगे, तो आपको एकल समूहित ऑब्जेक्ट दिखेगा जिसमें हल्के नीले रंग का rectangle होगा, जिसका लेबल “Demo” है।

## पूर्ण, चलाने योग्य उदाहरण

नीचे पूरा प्रोग्राम है जिसे आप कॉपी, पेस्ट और चलाकर उपयोग कर सकते हैं। इसमें ऊपर बताए सभी चरण और कुछ उपयोगी टिप्पणियाँ शामिल हैं।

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

### अपेक्षित आउटपुट

प्रोग्राम चलाने से `GroupShape.docx` बनता है। फ़ाइल खोलने पर दिखता है:

* एक एकल **group shape** जिसमें एक **rectangle shape** है।
* rectangle का आकार 100 pt × 50 pt है, हल्के नीले रंग से भरा हुआ, गहरे‑नीले बॉर्डर के साथ और “Demo” टेक्स्ट है।
* समूह को पूरी तरह से चयनित किया जा सकता है और रिसाइज़ या रोटेट किया जा सकता है, जिससे rectangle समान रूप से प्रभावित होता है।

## पैटर्न का विस्तार

### अधिक shapes जोड़ना

आप समान `GroupShape` में अतिरिक्त shapes (जैसे `ShapeType.Ellipse`) जोड़ सकते हैं:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### समूह की पोजिशन बदलना

सभी चाइल्ड shapes जोड़ने के बाद, आप पूरे समूह को स्थानांतरित करना चाह सकते हैं:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### अन्य shape प्रकारों का उपयोग

Aspose.Words कई `ShapeType` मानों का समर्थन करता है, जैसे `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`। विभिन्न विज़ुअल्स पाने के लिए `ShapeType.Rectangle` को किसी भी अन्य enum सदस्य से बदलें।

## सामान्य समस्याएँ और प्रो टिप्स

| समस्या | क्यों होता है | समाधान |
|-------|----------------|-----|
| Shapes गलत पृष्ठ पर दिखाई देते हैं | बिल्डर का कर्सर समूह डालने से पहले स्थानांतरित हो गया था | `builder.MoveToDocumentEnd()` कॉल करें या `InsertGroupShape` से पहले `builder.CurrentParagraph` सेट करें। |
| समूह में shape शामिल नहीं है | आपने समूह के बाद `InsertShape` कॉल किया लेकिन `AppendChild` भूल गए | हमेशा `groupShape.AppendChild(shape)` का उपयोग करके shape को समूह से जोड़ें। |
| सहेजी गई फ़ाइल भ्रष्ट है | लाइसेंस न होने से मूल्यांकन वॉटरमार्क लगते हैं जो फ़ाइल को ट्रंकेट कर देते हैं | एक वैध लाइसेंस लागू करें (`License license = new License(); license.SetLicense("Aspose.Words.lic");`)। |

## निष्कर्ष

अब आप जानते हैं कि **DocumentBuilder का उपयोग करके shape डालें** और C# के साथ Word दस्तावेज़ में समूहित ग्राफ़िक्स बनाएं। पूर्ण समाधान एक `GroupShape` बनाता है, एक `Rectangle shape` जोड़ता है, उसकी उपस्थिति को कस्टमाइज़ करता है, और फ़ाइल को सहेजता है। अब आप अन्य shape प्रकारों, कई समूहों, या डायनेमिक पोजिशनिंग के साथ प्रयोग कर सकते हैं ताकि आपके दस्तावेज़‑जनरेशन की जरूरतों को पूरा किया जा सके।

---

*अगले कदम*: **group shape** ट्रांसफ़ॉर्मेशन (रोटेशन, स्केलिंग) का अन्वेषण करें, समूहों के अंदर **pictures** एम्बेड करें, या कई shapes को मिलाकर फ्लो‑चार्ट‑स्टाइल डायग्राम बनाएं। ये सभी यहाँ दिखाए गए **Aspose.Words DocumentBuilder** मूल सिद्धांतों पर आधारित हैं।

## अब आपको क्या सीखना चाहिए?

निम्नलिखित ट्यूटोरियल्स उन निकट संबंधित विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जो आपको अतिरिक्त API फीचर सीखने और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन अप्रोच को एक्सप्लोर करने में मदद करेंगे।

- [Aspose.Words DocumentBuilder का उपयोग करके C# में shape डालें और कई shapes को समूहित करें](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Aspose.Words for .NET का उपयोग करके Word दस्तावेज़ में Group Shape बनाएं](/words/english/net/working-with-shapes/add-group-shape/)
- [Aspose.Words for .NET में DocumentBuilder का उपयोग करके कंटेंट डालें](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}