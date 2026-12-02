---
category: general
date: 2026-12-01
description: ActiveX के साथ दस्तावेज़ में कमांड बटन डालें। इंटरैक्टिव बटन जोड़ना,
  बटन टेक्स्ट सेट करना, और कुछ चरणों में ActiveX नियंत्रण जोड़ना सीखें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: hi
lastmod: 2026-12-01
og_description: ActiveX नियंत्रणों का उपयोग करके कमांड बटन डालें। यह गाइड दिखाता है
  कि इंटरैक्टिव बटन कैसे जोड़ें, बटन का टेक्स्ट कैसे सेट करें, और ActiveX नियंत्रण
  को जल्दी से कैसे जोड़ें।
og_image_alt: Diagram of a document with an inserted command button
og_title: ActiveX के साथ कमांड बटन डालें – चरण-दर-चरण गाइड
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
title: ActiveX नियंत्रणों का उपयोग करके दस्तावेज़ में कमांड बटन सम्मिलित करें
url: /hi/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# ActiveX नियंत्रणों का उपयोग करके दस्तावेज़ में कमांड बटन डालें

यदि आपको किसी दस्तावेज़ में **insert command button** डालने की आवश्यकता है, तो यह ट्यूटोरियल पूरी प्रक्रिया दिखाता है। आप देखेंगे कि इंटरैक्टिव बटन कैसे जोड़ें, उसका कैप्शन सेट करें, और केवल कुछ लाइनों के कोड से ActiveX नियंत्रण को एम्बेड करें।

कई डेवलपर्स सोचते हैं कि **how to add button** ऑब्जेक्ट्स को Word‑स्टाइल लेआउट में बिना पूरी UI खोले कैसे जोड़ें। इस गाइड के अंत तक आपके पास एक पुन: उपयोग योग्य स्निपेट होगा जो किसी भी OLE‑aware बिल्डर लाइब्रेरी के साथ काम करता है, और आप साइजिंग, पोजिशनिंग, और कैप्शन हैंडलिंग की समस्याओं को समझेंगे।

## आवश्यकताएँ

* एक .NET प्रोजेक्ट जो .NET 6 या बाद के संस्करण को टार्गेट करता है (कोड .NET Framework 4.8 पर भी काम करता है)।  
* एक रेफ़रेंस जो `builder.insertForms2OleControl` को एक्सपोज़ करने वाली दस्तावेज़‑बिल्डिंग लाइब्रेरी का।  
* C# और OLE/ActiveX अवधारणाओं की बुनियादी परिचितता।

बिल्डर लाइब्रेरी के अलावा कोई अतिरिक्त NuGet पैकेज आवश्यक नहीं हैं।

## दस्तावेज़ बिल्डर के साथ कमांड बटन डालें

पहला कदम है बिल्डर की `insertForms2OleControl` मेथड को कॉल करना। यह मेथड **CommandButton** प्रकार का OLE नियंत्रण बनाता है और एक `Forms2OleControl` इंस्टेंस लौटाता है जिसे आप आगे कॉन्फ़िगर कर सकते हैं।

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

**Why this works:**  
`InsertForms2OleControl` नियंत्रण को OLE ऑब्जेक्ट के रूप में रजिस्टर करता है, जिसे होस्ट दस्तावेज़ किसी भी अन्य एम्बेडेड एलिमेंट की तरह ट्रीट करता है। यह मेथड एक स्ट्रॉन्गली‑टाइप्ड रैपर (`Forms2OleControl`) लौटाता है जो `Caption`, `Enabled`, और इवेंट हुक जैसी प्रॉपर्टीज़ को एक्सपोज़ करता है।

## लेआउट में इंटरैक्टिव बटन जोड़ें

दस्तावेज़ में नियंत्रण मौजूद होने के बाद, आप इसे दृश्य रूप से अलग दिखाना चाह सकते हैं या अतिरिक्त UI व्यवहार जोड़ सकते हैं। बिल्डर आमतौर पर रिटर्न किए गए ऑब्जेक्ट पर सीधे प्रॉपर्टीज़ सेट करने के लिए मेथड्स प्रदान करता है।

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Pro tip:** जब आप दस्तावेज़ को उन उपयोगकर्ताओं को वितरित करने की योजना बनाते हैं जिनके स्क्रीन DPI सेटिंग्स अलग हो सकते हैं, तो पिक्सेल वैल्यूज़ की बजाय पॉइंट यूनिट्स (जैसा दिखाया गया है) को प्राथमिकता दें। इससे बटन विभिन्न डिवाइसों पर सही ढंग से स्केल होता है।

## बटन टेक्स्ट (कैप्शन) सेट करें

सबसे सामान्य आवश्यकताओं में से एक है **set button text** ताकि उपयोगकर्ता जान सकें कि नियंत्रण क्या करता है। `Caption` प्रॉपर्टी CommandButton पर दिखाई देने वाले लेबल को नियंत्रित करती है।

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

यदि आपको बाद में रनटाइम स्थितियों के आधार पर कैप्शन बदलना हो, तो बस `Caption` को नई स्ट्रिंग असाइन करें। यह परिवर्तन OLE स्ट्रीम में सहेजा जाता है, इसलिए अगली बार दस्तावेज़ खोलने पर नया टेक्स्ट दिखेगा।

## ActiveX नियंत्रण जोड़ें – अंतिम विचार

जब आप **add activex control** ऑब्जेक्ट्स जोड़ते हैं, तो निम्न बातों को ध्यान में रखें:

| विचार                | सिफारिश                                            |
|----------------------|----------------------------------------------------|
| सुरक्षा सेटिंग्स    | सुनिश्चित करें कि होस्ट एप्लिकेशन ActiveX नियंत्रण पर भरोसा करता है। |
| अनुकूलता            | जिस न्यूनतम Office संस्करण को आप सपोर्ट करना चाहते हैं, उस पर परीक्षण करें। |
| इवेंट हैंडलिंग      | अधिकांश बिल्डर आपको इन्सर्शन के बाद VBA या .NET इवेंट्स बाइंड करने देते हैं। |
| सीरियलाइज़ेशन       | डेटा हानि से बचने के लिए प्रत्येक संशोधन के बाद दस्तावेज़ को सहेजें। |

नीचे एक कॉम्पैक्ट संस्करण है जो सभी चरणों को एक ही मेथड में जोड़ता है जिसे आप अपने प्रोजेक्ट में कहीं भी पुन: उपयोग कर सकते हैं:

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

**How to add button** का उपयोग हेल्पर द्वारा:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

प्रोग्राम चलाने से एक दस्तावेज़ बनता है जिसमें एक पूरी तरह कार्यात्मक CommandButton होता है, जो उपयोगकर्ता इंटरैक्शन के लिए तैयार है।

## अपेक्षित आउटपुट

जब आप उत्पन्न दस्तावेज़ को एक संगत होस्ट (जैसे, Microsoft Word) में खोलते हैं, तो आपको दिखना चाहिए:

* बाएँ किनारे से 200 pt और ऊपर से 100 pt की दूरी पर स्थित एक आयताकार बटन।  
* बटन का आकार 150 pt × 50 pt है।  
* लेबल **Click Me** (या जो भी कैप्शन आपने दिया है) पढ़ता है।  

बटन पर क्लिक करने से उसकी डिफ़ॉल्ट कार्रवाई ट्रिगर होगी (आमतौर पर एक मैक्रो प्लेसहोल्डर) जब तक आप कस्टम इवेंट कोड नहीं जोड़ते।

## सामान्य समस्याएँ और उन्हें कैसे टालें

| लक्षण                              | कारण                              | समाधान |
|------------------------------------|-----------------------------------|--------|
| बटन एक खाली बॉक्स जैसा दिखता है   | होस्ट एप्लिकेशन ActiveX को ब्लॉक करता है | सुरक्षा सेटिंग्स समायोजित करें या नियंत्रण को साइन करें। |
| कैप्शन नहीं दिखता                  | गलत प्रॉपर्टी (`Text` बनाम `Caption`) | `CommandButton` नियंत्रणों के लिए `Caption` का उपयोग करें। |
| बटन गलत संरेखित है                | पिक्सेल और पॉइंट यूनिट्स का मिश्रण | पॉइंट्स का उपयोग करें; बिल्डर पॉइंट्स की अपेक्षा करता है। |

## अगले कदम

* **Add interactive button** क्रियाएँ नियंत्रण को VBA मैक्रो या .NET इवेंट हैंडलर से लिंक करके जोड़ें।  
* इसी `InsertForms2OleControl` पैटर्न का उपयोग करके अन्य ActiveX नियंत्रणों (जैसे, `CheckBox`, `ComboBox`) का अन्वेषण करें।  
* यदि आपको कई पृष्ठों में **add interactive button** जोड़ने की आवश्यकता है, तो ऊपर दिखाए अनुसार इन्सर्शन लॉजिक को एक यूटिलिटी क्लास में एन्कैप्सुलेट करें।

---

### निष्कर्ष

अब आप जानते हैं कि कैसे **insert command button** को दस्तावेज़ में डालें, **add interactive button** सुविधाएँ जोड़ें, **set button text** सेट करें, और एक सरल C# स्निपेट का उपयोग करके सही ढंग से **add activex control** करें। विभिन्न आकारों, कैप्शन, और इवेंट बाइंडिंग्स के साथ प्रयोग करें ताकि बटन को अपने एप्लिकेशन के वर्कफ़्लो के अनुसार अनुकूलित कर सकें।

कोडिंग का आनंद लें, और टिप्पणी में अपने विविधताओं को साझा करने में संकोच न करें!

## आगे आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण-दर-चरण व्याख्याएँ शामिल हैं जो आपको अतिरिक्त API फीचर्स में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन एप्रोच को एक्सप्लोर करने में मदद करेंगे।

- [Word में ActiveX बटन कैसे डालें – बटन कैप्शन सेट करें](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [Java के साथ Word दस्तावेज़ में बटन की स्थिति कैसे सेट करें](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [एक खाली Word दस्तावेज़ बनाएं और ActiveX बटन जोड़ें (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}