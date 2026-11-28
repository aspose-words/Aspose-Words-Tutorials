---
category: general
date: 2026-11-28
description: Aspose.Words का उपयोग करके Word में पाई चार्ट बनाना सीखें, चार्ट में
  लीडर लाइन्स जोड़ें, और Word दस्तावेज़ में चार्ट को पूरी तरह से कस्टमाइज़ करें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: hi
lastmod: 2026-11-28
og_description: Aspose.Words के साथ Word में जल्दी से पाई चार्ट बनाएं। यह गाइड आपको
  दिखाता है कि चार्ट में लीडर लाइन्स कैसे जोड़ें और Word दस्तावेज़ में परिणाम को कैसे
  अनुकूलित करें।
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Aspose.Words के साथ Word में पाई चार्ट बनाएं
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  headline: Create pie chart in Word with Aspose.Words
  type: TechArticle
- description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  name: Create pie chart in Word with Aspose.Words
  steps:
  - name: – Create a new blank document
    text: First, instantiate a `Document` object and a `DocumentBuilder`. The builder
      gives you a fluent API for inserting content.
  - name: – Insert the pie chart into the Word document
    text: Aspose.Words provides `InsertChart` which creates a chart of the requested
      type and size. Here we ask for a **Pie** chart that is 400 × 300 points.
  - name: – Access the chart’s data series
    text: A pie chart contains a single data series by default. You retrieve it through
      the `Series` collection, which allows you to modify slice behavior and label
      options.
  - name: – Customize the series – explode slices and add leader lines
    text: 'Now we apply three common customizations:'
  - name: – Save the document containing the chart
    text: Finally, write the document to disk. The file can be opened in Microsoft
      Word, Google Docs, or any compatible viewer.
  - name: Add data to the pie series
    text: 'By default the chart contains placeholder data. Replace it with real values:'
  - name: Change chart size dynamically
    text: 'If the document layout requires a different size, adjust the dimensions
      when you call `InsertChart`:'
  - name: Use a doughnut chart instead of a pie
    text: 'Switch the chart type and keep the same series customizations:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Chart
- Word automation
title: Aspose.Words के साथ Word में पाई चार्ट बनाएं
url: /hi/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Words के साथ Word में पाई चार्ट बनाएं

यदि आपको **Word में पाई चार्ट बनाना** है, तो यह गाइड आपको C# से सीधे एक पेशेवर‑दिखावट वाला चार्ट बनाने के सटीक चरण दिखाता है। आप यह भी सीखेंगे कि **चार्ट में लीडर लाइन्स कैसे जोड़ें**, जिससे लेबल की पठनीयता बेहतर होती है, और देखेंगे कि चार्ट को Word दस्तावेज़ में कैसे एम्बेड किया जाता है।

Word फ़ाइल में चार्ट बनाना अक्सर कई‑स्टेप प्रक्रिया जैसा लगता है, लेकिन Aspose.Words जटिलता को सारांशित करता है। इस ट्यूटोरियल के अंत तक आप प्रोग्रामेटिकली **Word दस्तावेज़ में चार्ट बनाना**, उसकी उपस्थिति को अनुकूलित करना, और परिणाम को .docx फ़ाइल के रूप में सहेजना जान पाएँगे, जिसे वितरण के लिए तैयार किया जा सकता है।

## आवश्यकताएँ

शुरू करने से पहले सुनिश्चित करें कि आपके पास है:

* .NET 6.0 (या बाद का) स्थापित – Aspose.Words .NET Standard 2.0 और उससे ऊपर को सपोर्ट करता है।
* **Aspose.Words for .NET** की लाइसेंस प्राप्त कॉपी (नि:शुल्क ट्रायल प्रयोग के लिए काम करता है)।
* Visual Studio 2022 या Visual Studio Code जैसा कोई IDE।

`Aspose.Words` के अलावा कोई अतिरिक्त NuGet पैकेज आवश्यक नहीं है।

## Word में पाई चार्ट कैसे बनाएं

मुख्य कार्यप्रवाह चार तार्किक चरणों में विभाजित है: दस्तावेज़ बनाना, पाई चार्ट डालना, सीरीज़ को फ़ॉर्मेट करना, और फ़ाइल सहेजना। प्रत्येक चरण नीचे समझाया गया है।

### चरण 1 – नया खाली दस्तावेज़ बनाएं

सबसे पहले, एक `Document` ऑब्जेक्ट और एक `DocumentBuilder` इंस्टैंसिएट करें। बिल्डर आपको सामग्री डालने के लिए एक फ़्लुएंट API प्रदान करता है।

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*यह क्यों महत्वपूर्ण है*: `Document` वह कंटेनर दर्शाता है जिसमें चार्ट रहेगा, जबकि `DocumentBuilder` इन्सर्शन पॉइंट को ट्रैक करता है। एक साफ़ दस्तावेज़ से शुरू करने से चार्ट पहले पृष्ठ पर दिखाई देगा।

### चरण 2 – Word दस्तावेज़ में पाई चार्ट डालें

Aspose.Words `InsertChart` प्रदान करता है जो अनुरोधित प्रकार और आकार का चार्ट बनाता है। यहाँ हम **Pie** चार्ट 400 × 300 पॉइंट्स के आकार में मांगते हैं।

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*यह क्यों महत्वपूर्ण है*: `InsertChart` स्वचालित रूप से एक नया पैराग्राफ जोड़ता है, चार्ट को उसके अंदर रखता है, और एक `Chart` ऑब्जेक्ट लौटाता है जिसे आप आगे कस्टमाइज़ कर सकते हैं। अब चार्ट Word दस्तावेज़ की ड्राइंग लेयर का हिस्सा बन गया है।

### चरण 3 – चार्ट की डेटा सीरीज़ तक पहुँचें

डिफ़ॉल्ट रूप से पाई चार्ट में एक ही डेटा सीरीज़ होती है। आप इसे `Series` कलेक्शन के माध्यम से प्राप्त करते हैं, जिससे आप स्लाइस व्यवहार और लेबल विकल्पों को संशोधित कर सकते हैं।

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*यह क्यों महत्वपूर्ण है*: `ChartSeries` ऑब्जेक्ट उन प्रॉपर्टीज़ को उजागर करता है जो दृश्य पहलुओं जैसे स्लाइस एक्सप्लोजन, डोनट होल साइज, और लीडर लाइन्स को नियंत्रित करती हैं। इन प्रॉपर्टीज़ को समायोजित करने से चार्ट आपके रिपोर्टिंग स्टाइल के अनुकूल बनता है।

### चरण 4 – सीरीज़ को कस्टमाइज़ करें – स्लाइस एक्सप्लोड करें और लीडर लाइन्स जोड़ें

अब हम तीन सामान्य कस्टमाइज़ेशन लागू करते हैं:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*यह क्यों महत्वपूर्ण है*:  

* **स्लाइस एक्सप्लोड करना** प्रत्येक सेगमेंट पर ध्यान आकर्षित करता है, जो प्रस्तुतियों में उपयोगी है।  
* **DoughnutHoleSize** केवल डोनट चार्ट के लिए मायने रखता है, लेकिन पूर्णता के लिए यह प्रॉपर्टी रखी गई है।  
* **ShowLeaderLines** (चार्ट में **लीडर लाइन्स जोड़ने** का चरण) लेबल लाइन्स को दृश्यमान बनाता है, जिससे लंबे स्लाइस लेबल के ओवरलैप से बचा जा सके।

### चरण 5 – चार्ट वाला दस्तावेज़ सहेजें

अंत में, दस्तावेज़ को डिस्क पर लिखें। फ़ाइल को Microsoft Word, Google Docs, या किसी भी संगत व्यूअर में खोला जा सकता है।

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

जब आप `PieChart.docx` खोलेंगे, तो आपको एक पाई चार्ट दिखेगा जिसमें एक्सप्लोडेड स्लाइस और प्रत्येक लेबल को उसके स्लाइस से जोड़ने वाली स्पष्ट लीडर लाइन्स होंगी।

## Word दस्तावेज़ में चार्ट बनाना – वैकल्पिक परिदृश्य

नीचे कुछ विविधताएँ दी गई हैं जो आप विभिन्न व्यावसायिक आवश्यकताओं के लिए **Word दस्तावेज़ में चार्ट बनाते** समय सामना कर सकते हैं।

### पाई सीरीज़ में डेटा जोड़ें

डिफ़ॉल्ट रूप से चार्ट में प्लेसहोल्डर डेटा होता है। इसे वास्तविक मानों से बदलें:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### चार्ट का आकार गतिशील रूप से बदलें

यदि दस्तावेज़ लेआउट को अलग आकार चाहिए, तो `InsertChart` कॉल करते समय आयाम समायोजित करें:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### पाई के बजाय डोनट चार्ट उपयोग करें

चार्ट प्रकार बदलें और वही सीरीज़ कस्टमाइज़ेशन रखें:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

हालाँकि इस ट्यूटोरियल का मुख्य फोकस **Word में पाई चार्ट बनाना** है, वही पैटर्न Aspose.Words द्वारा समर्थित अन्य चार्ट प्रकारों के लिए भी काम करता है।

## अपेक्षित आउटपुट

पूरा प्रोग्राम चलाने पर `PieChart.docx` फ़ाइल बनती है। फ़ाइल खोलने पर आप देखेंगे:

* एकल पृष्ठ जिसमें केंद्रित पाई चार्ट है।
* प्रत्येक स्लाइस 15 % तक बाहर की ओर एक्सप्लोड किया गया है।
* प्रत्येक डेटा लेबल से उसके स्लाइस तक लीडर लाइन्स खींची गई हैं।
* डोनट होल नहीं है (क्योंकि चार्ट प्रकार Pie है)।

दृश्य परिणाम सामान्य व्यावसायिक‑रिपोर्ट मानकों से मेल खाता है और इसे Word में आगे कॉपी, री‑साइज़ या स्टाइल किया जा सकता है।

## पूर्ण स्रोत कोड

नीचे वह पूरी, तैयार‑चलाने‑योग्य उदाहरण है जिसमें ऊपर वर्णित सभी चरण शामिल हैं।

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

class Program
{
    static void Main()
    {
        // 1️⃣ Create a new blank document and a DocumentBuilder
        Document document = new Document();
        DocumentBuilder builder = new DocumentBuilder(document);

        // 2️⃣ Insert a Pie chart with the desired size
        Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);

        // 3️⃣ Access the first series of the chart (the data series)
        ChartSeries pieSeries = pieChart.Series[0];

        // 4️⃣ Apply formatting to the series
        pieSeries.PieSliceExplosion = 15;   // explode each slice by 15 %
        pieSeries.DoughnutHoleSize = 30;    // ignored for Pie, kept for completeness
        pieSeries.ShowLeaderLines = true;   // **add leader lines to chart**

        // Optional: replace placeholder data with real values
        pieSeries.DataLabelCollection.ShowCategoryName = true;
        pieSeries.DataLabelCollection.ShowValue = true;
        pieSeries.Clear();
        pieSeries.Add(40, "Apples");
        pieSeries.Add(30, "Bananas");
        pieSeries.Add(30, "Cherries");

        // 5️⃣ Save the document containing the chart
        document.Save("PieChart.docx");
    }
}
```

> **टिप:** यदि आपको लाइसेंसिंग अपवाद मिलता है, तो `Document` ऑब्जेक्ट बनाने से पहले अपना Aspose.Words लाइसेंस लागू करना सुनिश्चित करें:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## निष्कर्ष

अब आप प्रोग्रामेटिकली **Word में पाई चार्ट बनाना**, **चार्ट में लीडर लाइन्स जोड़ना**, और परिणाम को Word दस्तावेज़ में एम्बेड करना जानते हैं। वही तरीका आपको **Word दस्तावेज़ में चार्ट बनाना** अन्य चार्ट प्रकारों के लिए, डेटा को समायोजित करने और दृश्य प्रॉपर्टीज़ को फाइन‑ट्यून करने में मदद करता है।

अब आप आगे खोज सकते हैं:

* शीर्षक जोड़ना और


## आगे क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API सुविधाओं में महारत हासिल कर सकें और अपने प्रोजेक्ट्स में वैकल्पिक कार्यान्वयन दृष्टिकोणों का अन्वेषण कर सकें।

- [Word दस्तावेज़ में पाई चार्ट कैसे बनाएं Aspose.Words के साथ](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Aspose.Words के साथ पाई चार्ट Word दस्तावेज़ बनाएं](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [Java का उपयोग करके Word दस्तावेज़ में पाई चार्ट कैसे जोड़ें](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}