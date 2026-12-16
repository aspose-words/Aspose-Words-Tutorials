---
category: general
date: 2026-11-28
description: C# में ActiveX नियंत्रण कैसे जोड़ें सीखें—ActiveX नियंत्रण डालें, कमांड
  बटन जोड़ें, और दस्तावेज़ को DOCX के रूप में सहेजें। इंटरैक्टिव Word फ़ाइलों के लिए
  चरण‑दर‑चरण गाइड।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: hi
lastmod: 2026-11-28
og_description: C# में ActiveX नियंत्रण कैसे जोड़ें—ActiveX नियंत्रण डालें, कमांड
  बटन जोड़ें, और दस्तावेज़ को DOCX के रूप में सहेजें। इंटरैक्टिव Word फ़ाइलों के लिए
  इस पूर्ण गाइड का पालन करें।
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: C# के साथ Word दस्तावेज़ में ActiveX नियंत्रण कैसे जोड़ें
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
title: C# के साथ Word दस्तावेज़ में ActiveX नियंत्रण कैसे जोड़ें
url: /hi/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# के साथ Word दस्तावेज़ में ActiveX नियंत्रण कैसे जोड़ें

यदि आपको Microsoft Word फ़ाइल में **ActiveX कैसे जोड़ें** की आवश्यकता है, तो यह गाइड आपको सटीक चरण दिखाता है। आप देखेंगे कि कैसे ActiveX नियंत्रण डालें, एक command button जोड़ें, और अंत में **डॉक्यूमेंट को docx के रूप में सहेजें** बिना IDE छोड़े।

Word दस्तावेज़ में एक इंटरैक्टिव बटन जोड़ना एक सामान्य आवश्यकता है जब आप चाहते हैं कि उपयोगकर्ता फ़ाइल से सीधे मैक्रो या बाहरी प्रक्रियाएँ ट्रिगर कर सकें। नीचे के सेक्शन में हम सब कुछ कवर करेंगे—पूर्वापेक्षाएँ, पूर्ण कोड लिस्टिंग, और किनारे के मामलों को संभालने के टिप्स सहित।

## पूर्वापेक्षाएँ

* .NET 6.0 या बाद का संस्करण (उदाहरण .NET Core और .NET Framework के साथ काम करता है)
* **Aspose.Words for .NET** का लाइसेंस (नि:शुल्क ट्रायल मूल्यांकन के लिए उपलब्ध है)
* Visual Studio 2022 या कोई भी C#‑compatible एडिटर
* C# और Word ऑब्जेक्ट मॉडल की बुनियादी परिचितता

> **Pro tip:** मैन्युअल DLL हैंडलिंग से बचने के लिए `dotnet add package Aspose.Words` के साथ Aspose.Words NuGet पैकेज इंस्टॉल करें।

## चरण 1: प्रोजेक्ट सेट अप करें और नेमस्पेस इम्पोर्ट करें

एक नया कंसोल एप्लिकेशन बनाएं और आवश्यक `using` निर्देश जोड़ें। यह चरण Word दस्तावेज़ों के साथ काम करने के लिए वातावरण तैयार करता है।

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

`Aspose.Words` नेमस्पेस `Document`, `DocumentBuilder`, और `Forms2OleControl` क्लासेज़ प्रदान करता है जिन्हें हम **activex नियंत्रण डालें** के लिए उपयोग करेंगे।

## चरण 2: एक खाली Word दस्तावेज़ बनाएं

ट्यूटोरियल की पहली कार्रवाई वाली लाइन एक नया, खाली दस्तावेज़ ऑब्जेक्ट बनाती है। यह ऑब्जेक्ट पूरी `.docx` फ़ाइल को मेमोरी में दर्शाता है।

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

एक नया `Document` बनाकर यह सुनिश्चित होता है कि कोई छिपा हुआ फ़ॉर्मेटिंग बाद में जोड़ने वाले ActiveX नियंत्रण में बाधा न डाले।

## चरण 3: DocumentBuilder को इनिशियलाइज़ करें

`DocumentBuilder` Aspose.Words की फ़्लुएंट API है जो कंटेंट डालने के लिए उपयोग होती है। इसे इनिशियलाइज़ करने से बिल्डर उस दस्तावेज़ से जुड़ जाता है जिसे हमने अभी बनाया था।

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

बिल्डर होने से हम कर्सर की स्थिति निर्धारित कर सकते हैं, पैराग्राफ जोड़ सकते हैं, और सबसे महत्वपूर्ण **इंटरैक्टिव बटन जोड़ें** तत्व जोड़ सकते हैं।

## चरण 4: ActiveX कमांड बटन डालें

अब हम वास्तव में **कमांड बटन जोड़ें**—ActiveX नियंत्रण जो Word के अंदर क्लिक करने योग्य बटन के रूप में दिखाई देता है। `InsertForms2OleControl` मेथड एक `Forms2OleControl` ऑब्जेक्ट लौटाता है जिसे हम कॉन्फ़िगर कर सकते हैं।

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

`Forms2OleControlType.CommandButton` एन्‍म वैल्यू Aspose.Words को एक स्टैंडर्ड Windows कमांड बटन बनाने के लिए बताती है। यदि आपको कोई अलग नियंत्रण चाहिए (जैसे चेकबॉक्स), तो एन्‍म को उसी अनुसार बदलें।

### Forms2OleControl का उपयोग क्यों करें?

* **Compatibility** – ActiveX नियंत्रण Microsoft Word पर Windows में पूरी तरह सपोर्टेड हैं।
* **Interactivity** – उपयोगकर्ता बटन पर क्लिक करके मैक्रो चला सकते हैं, URL लॉन्च कर सकते हैं, या COM ऑब्जेक्ट निष्पादित कर सकते हैं।
* **Portability** – नियंत्रण `.docx` पैकेज के अंदर संग्रहीत रहता है, इसलिए फ़ाइल एकल, स्व-निहित दस्तावेज़ बनी रहती है।

## चरण 5: बटन का कैप्शन कॉन्फ़िगर करें

टेक्स्ट के बिना बटन भ्रमित करने वाला होता है। `SetCaption` मेथड वह लेबल निर्धारित करता है जो अंतिम‑उपयोगकर्ता देखता है।

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

आप आकार, फ़ॉन्ट, या मैक्रो नाम जैसी अन्य प्रॉपर्टीज़ भी समायोजित कर सकते हैं। एक त्वरित डेमो के लिए, कैप्शन “Click Me” पर्याप्त है।

## चरण 6: दस्तावेज़ को DOCX फ़ाइल के रूप में सहेजें

अंत में, हम **डॉक्यूमेंट को docx के रूप में सहेजें**। `Save` मेथड इन‑मेमोरी प्रतिनिधित्व को डिस्क पर लिखता है, जिससे ActiveX नियंत्रण फ़ाइल के भीतर एम्बेड हो जाता है।

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

फ़ाइल `ActiveXExample.docx` अब एक इंटरैक्टिव बटन रखती है जो Microsoft Word (केवल Windows) में काम करता है। Word में फ़ाइल खोलने पर एक क्लिक करने योग्य **इंटरैक्टिव बटन जोड़ें** दिखेगा।

> **Note:** यदि आप उत्पन्न फ़ाइल को macOS या Office Online पर खोलते हैं, तो ActiveX नियंत्रण डिसेबल दिखेगा क्योंकि ये प्लेटफ़ॉर्म ActiveX को सपोर्ट नहीं करते।

## पूर्ण, चलाने योग्य उदाहरण

सभी हिस्सों को मिलाकर, यहाँ एक पूरा प्रोग्राम है जिसे आप कॉपी, पेस्ट और रन कर सकते हैं:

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

### अपेक्षित आउटपुट

प्रोग्राम चलाने पर यह प्रिंट करेगा:

```
Document created successfully: ActiveXExample.docx
```

जब आप `ActiveXExample.docx` को Microsoft Word (Windows) में खोलेंगे, तो आपको **Click Me** लेबल वाला बटन दिखाई देगा। डिफ़ॉल्ट रूप से क्लिक करने पर कुछ नहीं होता क्योंकि कोई मैक्रो संलग्न नहीं है, लेकिन नियंत्रण पूरी तरह कार्यात्मक है और बाद में VBA मैक्रो से जोड़ा जा सकता है।

## सामान्य विविधताएँ और किनारे के मामलों

| परिदृश्य | इसे कैसे संभालें |
|----------|------------------|
| **Add a macro to the button** | नियंत्रण डालने के बाद, Word ऑब्जेक्ट मॉडल (`Microsoft.Office.Interop.Word`) का उपयोग करके `commandButton.MacroName = "MyMacro"` के द्वारा मैक्रो नाम असाइन करें (COM इंटरोप की आवश्यकता)। |
| **Change button size** | `commandButton.SetSize(width, height)` कॉल करें जहाँ width और height पॉइंट्स में मापे जाते हैं। |
| **Insert other ActiveX types** | `Forms2OleControlType.CommandButton` को `Forms2OleControlType.CheckBox`, `ComboBox` आदि से बदलें। |
| **Target non‑Windows platforms** | ActiveX केवल Windows के लिए है; क्रॉस‑प्लेटफ़ॉर्म इंटरैक्टिविटी के लिए कंटेंट कंट्रोल्स (`InsertContentControl`) पर विचार करें। |
| **Multiple buttons in one document** | प्रत्येक बटन के लिए चरण 3‑5 दोहराएँ, आवश्यकतानुसार बिल्डर का कर्सर मूव करें (`builder.Writeln();`). |

## मजबूत कार्यान्वयन के लिए प्रो टिप्स

* **Dispose objects** – यदि आप बड़े एप्लिकेशन के भीतर काम कर रहे हैं तो `Document` और `DocumentBuilder` को `using` स्टेटमेंट्स में रैप करें ताकि अनमैनेज्ड रिसोर्सेज़ तुरंत मुक्त हो सकें।
* **Version compatibility** – Aspose.Words 24.10+ पूरी तरह ActiveX इंसर्शन को सपोर्ट करता है। पुराने संस्करणों में अलग API कॉल की आवश्यकता हो सकती है।
* **Testing** – हमेशा लक्ष्य Word संस्करण पर जेनरेटेड DOCX का परीक्षण करें क्योंकि सुरक्षा सेटिंग्स डिफ़ॉल्ट रूप से ActiveX नियंत्रण को ब्लॉक कर सकती हैं।
* **Security** – यदि आप दस्तावेज़ को बाहरी रूप से वितरित करते हैं, तो मैक्रो (यदि कोई हो) साइन करें और उपयोगकर्ताओं को सूचित करें कि फ़ाइल में ActiveX कंपोनेंट्स हैं।

## निष्कर्ष

आप अब **ActiveX कैसे जोड़ें** नियंत्रणों को C# के साथ Word दस्तावेज़ में जोड़ना जानते हैं। ट्यूटोरियल ने दस्तावेज़ बनाना, **activex नियंत्रण डालें**, **कमांड बटन जोड़ें**, बटन कैप्शन को कस्टमाइज़ करना, और **डॉक्यूमेंट को docx के रूप में सहेजें** को कवर किया। पूर्ण, चलाने योग्य कोड के साथ आप इंटरैक्टिव Word फ़ाइलें आंतरिक टूल्स, रिपोर्ट्स, या डेटा‑एंट्री फ़ॉर्म्स के लिए बना सकते हैं।

### अगले कदम

* VBA मैक्रो से लिंक करके **इंटरैक्टिव बटन जोड़ें** इवेंट्स का अन्वेषण करें।
* **activex नियंत्रण डालें** → `Forms2OleControlType.CheckBox` जैसे अन्य ActiveX प्रकारों से कमांड बटन बदलें।
* अधिक समृद्ध उपयोगकर्ता अनुभव के लिए **Aspose.Words** कंटेंट कंट्रोल्स के साथ ActiveX नियंत्रणों को संयोजित करें।
* गहरी कस्टमाइज़ेशन के लिए Aspose.Words दस्तावेज़ देखें: [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/)।

## अगला क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में निपुण हो सकें और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन अप्रोच का अन्वेषण कर सकें।

- [How to add an ActiveX control word in Word with C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [How to add a command button programmatically in a Word document](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Create word document programmatically and add ActiveX button](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}