---
category: general
date: 2026-11-28
description: C# का उपयोग करके Word दस्तावेज़ में ActiveX कमांड बटन कैसे डालें, सीखें।
  कमांड बटन जोड़ें, बटन का कैप्शन सेट करें, और Aspose.Words के साथ इंटरैक्टिव बटन
  बनाएं।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: hi
lastmod: 2026-11-28
og_description: C# का उपयोग करके Word दस्तावेज़ में ActiveX कमांड बटन कैसे डालें।
  बटन जोड़ने, उसका कैप्शन सेट करने और एक इंटरैक्टिव बटन बनाने के लिए चरण‑दर‑चरण मार्गदर्शिका
  का पालन करें।
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Word दस्तावेज़ में ActiveX बटन कैसे डालें (C#) – पूर्ण गाइड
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
title: Word दस्तावेज़ में ActiveX बटन कैसे डालें (C#)
url: /hi/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Word दस्तावेज़ में ActiveX बटन कैसे डालें (C#)

यदि आपको Word फ़ाइल में **ActiveX** कंट्रोल्स डालने का तरीका जानना है, तो यह गाइड Aspose.Words for .NET के साथ सटीक चरण दिखाता है। आप **कमांड बटन जोड़ेंगे**, **बटन कैप्शन सेट करेंगे**, और **इंटरैक्टिव बटन बनाएँगे** जो दस्तावेज़ खोलने पर काम करता है।

Word दस्तावेज़ में एक इंटरैक्टिव बटन बनाना फ़ॉर्म, टेम्प्लेट या किसी भी स्थिति में उपयोगी है जहाँ अंतिम‑उपयोगकर्ताओं को मैक्रो या बाहरी कार्रवाई ट्रिगर करनी होती है। नीचे के सेक्शन आपको प्रोजेक्ट सेटअप से लेकर अंतिम *.docx* फ़ाइल का परीक्षण तक हर विवरण के माध्यम से ले जाएंगे।

## आवश्यकताएँ

शुरू करने से पहले सुनिश्चित करें कि आपके पास है:

- .NET 6.0 SDK या बाद का संस्करण स्थापित हो  
- Visual Studio 2022 (या कोई भी IDE जो C# को सपोर्ट करता हो)  
- एक सक्रिय Aspose.Words for .NET लाइसेंस (मुफ़्त ट्रायल मूल्यांकन के लिए काम करता है)  
- C# और Word दस्तावेज़ अवधारणाओं की बुनियादी जानकारी  

Aspose.Words के अलावा कोई अतिरिक्त NuGet पैकेज आवश्यक नहीं है।

## चरण 1: अपने प्रोजेक्ट में Aspose.Words सेट अप करें

1. एक नया कंसोल प्रोजेक्ट बनाएं:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Aspose.Words पैकेज जोड़ें:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. जेनरेटेड `Program.cs` फ़ाइल खोलें; सरलता के लिए आप सभी कोड वहीं लिखेंगे।

> **Pro tip:** यदि आपके पास पेड लाइसेंस है, तो `Main` की शुरुआत में `License license = new License(); license.SetLicense("Aspose.Words.lic");` कॉल करें ताकि इवैल्यूएशन वाटरमार्क न दिखें।

## चरण 2: एक नया खाली दस्तावेज़ बनाएं

**ActiveX** डालने के पहले भाग के लिए आपके पास काम करने के लिये एक `Document` ऑब्जेक्ट होना चाहिए।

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

`DocumentBuilder` कर्सर की स्थिति निर्धारित करता है, टेक्स्ट, इमेजेज़ डालता है, और हमारे लिए सबसे महत्वपूर्ण, ActiveX कंट्रोल्स को इन्सर्ट करता है।

## चरण 3: कमांड बटन जोड़ें ( “add command button” चरण)

ActiveX कंट्रोल्स `InsertForms2OleControl` मेथड के माध्यम से इन्सर्ट किए जाते हैं। यहाँ हम पेज पर एक विशिष्ट स्थान पर **कमांड बटन** रखते हैं।

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

`OleControlType.CommandButton` एन्‍उम वैल्यू Aspose.Words को बताती है कि वह एक बटन बनाए जो Word में दस्तावेज़ खोलने पर क्लिक इवेंट्स को ट्रिगर कर सके।

## चरण 4: बटन कैप्शन सेट करें ( “set button caption” चरण)

बिना लेबल वाला बटन भ्रमित करने वाला होता है। उपयोगकर्ताओं को दिखने वाला टेक्स्ट परिभाषित करने के लिये `Caption` प्रॉपर्टी का उपयोग करें।

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

आप `ForeColor`, `BackColor`, या `Font` जैसी अन्य विज़ुअल प्रॉपर्टीज़ भी समायोजित कर सकते हैं। ये प्रॉपर्टीज़ `Forms2OleControl` क्लास का हिस्सा हैं और मानक WinForms कंट्रोल्स की तरह व्यवहार करती हैं।

## चरण 5: बटन वाला दस्तावेज़ सहेजें

अब बटन कॉन्फ़िगर हो गया है, दस्तावेज़ को डिस्क पर persist करें।

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

जब आप `CommandButton.docx` को Microsoft Word में खोलेंगे, तो आपको **Click Me!** लेबल वाला एक क्लिक करने योग्य बटन दिखेगा। यदि मैक्रो सुरक्षा अनुमति देती है, तो बटन पर क्लिक करने से डिफ़ॉल्ट Action ट्रिगर होगा (जिसे आप बाद में VBA मैक्रो से बाइंड कर सकते हैं)।

## चरण 6: इंटरैक्टिव बटन जेनरेट करें – परिणाम का परीक्षण

यह पुष्टि करने के लिये कि बटन वास्तव में इंटरैक्टिव है:

1. सहेजी गई फ़ाइल को Microsoft Word में खोलें।  
2. यदि **Design Mode** बंद है, तो आपको एक सामान्य बटन दिखेगा जिसे क्लिक किया जा सकता है।  
3. **Design Mode** (Developer → Design Mode) पर स्विच करें ताकि उसकी प्रॉपर्टीज़ एडिट कर सकें या मैक्रो असाइन कर सकें।

> **Why this works:** ActiveX कंट्रोल OLE ऑब्जेक्ट के रूप में *.docx* पैकेज के अंदर स्टोर किया जाता है। Word OLE डेटा को इंटरप्रेट करता है और रन‑टाइम पर कंट्रोल को रेंडर करता है, जिससे आपको एक लाइव, इंटरैक्टिव UI एलिमेंट मिलती है।

## Common pitfalls when learning how to insert ActiveX

| लक्षण | कारण | समाधान |
|---------|-------|-----|
| बटन Word में नहीं दिख रहा है | आयत के निर्देशांक पृष्ठ मार्जिन के बाहर हैं | `builder.PageSetup` का उपयोग करके पृष्ठ आयाम प्राप्त करें और आयत को उनके भीतर रखें |
| कैप्शन खाली है | `Caption` प्रॉपर्टी दस्तावेज़ सहेजने के बाद सेट की गई | `doc.Save` कॉल करने से **पहले** हमेशा `Caption` सेट करें |
| खोलते समय सुरक्षा चेतावनी | Word मैक्रो/ActiveX सुरक्षा सेटिंग्स | उपयोगकर्ताओं को दस्तावेज़ के स्थान के लिए ActiveX कंट्रोल्स सक्षम करने को कहें, या दस्तावेज़ को डिजिटल रूप से साइन करें |
| कंट्रोल विकृत दिख रहा है | गलत चौड़ाई/ऊंचाई अनुपात | `RectangleF` मानों को समायोजित करके उचित अनुपात बनाए रखें (जैसे, 120 × 30 पॉइंट्स) |

## Complete source code – create word document button in one file

नीचे पूर्ण, चलने योग्य प्रोग्राम है जो **ActiveX** डालने, **कमांड बटन जोड़ने**, **बटन कैप्शन सेट करने**, और **इंटरैक्टिव बटन जेनरेट करने** को दर्शाता है। इसे `Program.cs` के रूप में सहेजें और `dotnet run` चलाएँ।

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

**Expected output:** प्रोग्राम चलाने के बाद, कंसोल फ़ाइल पाथ प्रिंट करेगा, और जेनरेटेड `CommandButton.docx` खोलने पर बटन **Click Me!** लेबल के साथ पेज के बाएँ और ऊपर किनारे से 100 pt की दूरी पर स्थित दिखेगा।

## Extend the solution – next steps

अब जब आप **ActiveX** डालना जानते हैं और एक कार्यशील **create word document button** उदाहरण है, तो आप आगे खोज सकते हैं:

- **VBA मैक्रो** बटन को असाइन करना (`commandButton.OnClick = "MyMacro"` Word के मैक्रो एडिटर के माध्यम से)  
- `CheckBox`, `ComboBox`, या `TextBox` जैसे अन्य ActiveX कंट्रोल्स जोड़ना (`OleControlType` enum बदलें)  
- बटन को स्टाइल करना  

## What Should You Learn Next?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में महारत हासिल कर सकें और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन एप्रोच को एक्सप्लोर कर सकें।

- [Aspose.Words के साथ Word दस्तावेज़ में ActiveX बटन कैसे जोड़ें](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [ActiveX बटन के साथ Word दस्तावेज़ बनाएं – C# गाइड](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}