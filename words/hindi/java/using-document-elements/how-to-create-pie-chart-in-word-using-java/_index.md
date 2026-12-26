---
category: general
date: 2026-12-20
description: How to create pie chart in Word using Java. Follow this step‑by‑step
  guide to insert and format a pie chart with Aspose.Words, including slice explosion.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: hi
lastmod: 2026-12-20
og_description: जावा का उपयोग करके वर्ड में पाई चार्ट कैसे बनाएं। यह ट्यूटोरियल आपको
  Aspose.Words के साथ पाई चार्ट को सम्मिलित करने और फॉर्मेट करने की प्रक्रिया दिखाता
  है, जिसमें स्लाइस को एक्सप्लोड करना भी शामिल है।
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: जावा के साथ वर्ड में पाई चार्ट बनाएं – चरण-दर-चरण गाइड
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: जावा का उपयोग करके वर्ड में पाई चार्ट कैसे बनाएं
url: /hi/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Word में Java का उपयोग करके पाई चार्ट कैसे बनाएं

Word में Java का उपयोग करके पाई चार्ट बनाना एक सामान्य आवश्यकता है जब आप प्रोग्रामेटिक रूप से रिपोर्ट या डैशबोर्ड जनरेट करते हैं। इस ट्यूटोरियल में आप सीखेंगे कि **Aspose.Words for Java** के साथ Word दस्तावेज़ में पाई चार्ट कैसे डालें, उसे फॉर्मेट करें, और स्लाइस को उसकी एक्सप्लोजन दूरी सेट करके कैसे हाइलाइट करें।

आपके पास एक `.docx` फ़ाइल होगी जिसमें पूरी तरह से स्टाइल किया हुआ पाई चार्ट होगा, जिसे Microsoft Word या किसी भी संगत व्यूअर में खोला जा सकता है। कोड चलने के बाद कोई मैनुअल एडिटिंग आवश्यक नहीं है। यह गाइड मानती है कि आपके पास बुनियादी Java ज्ञान है और Aspose.Words (24.10 या बाद का) का नवीनतम संस्करण स्थापित है।

## आपको क्या चाहिए

* Java 17 (या कोई भी समर्थित JDK)
* Aspose.Words for Java 24.10+ – इस रिलीज़ में `setExplosion` मेथड जोड़ा गया था
* Aspose.Words JAR को प्रबंधित करने के लिए एक IDE या बिल्ड टूल (Maven/Gradle)
* उस आउटपुट डायरेक्टरी में लिखने की अनुमति जहाँ Word फ़ाइल सहेजी जाएगी

## चरण 1: Aspose.Words for Java सेट अप करें

अपने प्रोजेक्ट में Aspose.Words डिपेंडेंसी जोड़ें। यदि आप Maven का उपयोग करते हैं, तो `pom.xml` में निम्न स्निपेट शामिल करें:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Gradle के लिए, जोड़ें:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

लाइब्रेरी को क्लासपाथ पर जोड़ने के बाद, आप आवश्यक क्लासेस इम्पोर्ट कर सकते हैं:

```java
import com.aspose.words.*;
```

> **Pro tip:** रनटाइम पर अपने क्लासपाथ में Aspose.Words JAR रखें; अन्यथा `DocumentBuilder` और `Chart` क्लासेस नहीं मिल पाएँगी।

## चरण 2: एक खाली Word दस्तावेज़ बनाएं

`Document` ऑब्जेक्ट पूरे `.docx` पैकेज का प्रतिनिधित्व करता है। एक खाली दस्तावेज़ से शुरू करने से आपको जो भी कंटेंट जोड़ना है, उस पर पूर्ण नियंत्रण मिलता है।

```java
// Create a new blank document
Document document = new Document();
```

`Document` कंस्ट्रक्टर एक इन‑मेमोरी प्रतिनिधित्व बनाता है Word फ़ाइल का। इस चरण में कोई फ़ाइल I/O नहीं होता, इसलिए ऑपरेशन तेज़ और सुरक्षित है।

## चरण 3: कंटेंट जोड़ने के लिए DocumentBuilder प्राप्त करें

`DocumentBuilder` टेक्स्ट, टेबल और चार्ट डालने के लिए मुख्य API है। यह एक कर्सर की तरह काम करता है जो दस्तावेज़ में चलता है।

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

बिल्डर स्वचालित रूप से पहले सेक्शन की शुरुआत में स्थित हो जाता है, अगली इंसर्शन कमांड के लिए तैयार।

## चरण 4: विशिष्ट आकार के साथ पाई चार्ट डालें

Aspose.Words `insertChart` मेथड प्रदान करता है, जो अनुरोधित `ChartType` का चार्ट बनाता है। यह मेथड एक `Chart` ऑब्जेक्ट लौटाता है जिसे आप आगे कस्टमाइज़ कर सकते हैं।

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*इस आकार का कारण?* 400 pt (≈5.5 इंच) चौड़ाई और 300 pt (≈4.2 इंच) ऊँचाई वाला चार्ट मानक A4 या लेटर पेज पर आराम से फिट हो जाता है, बिना अतिरिक्त स्केलिंग की आवश्यकता के।

## चरण 5: स्लाइस को उसकी एक्सप्लोजन दूरी सेट करके हाइलाइट करें

`Explosion` प्रॉपर्टी पाई के केंद्र से एक स्लाइस को बाहर खींचती है, जिससे पाठक का ध्यान उस हिस्से की ओर जाता है। यह फीचर Aspose.Words 24.10 में पेश किया गया था, इसलिए सुनिश्चित करें कि आप उस संस्करण या उससे नए का उपयोग कर रहे हैं।

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*यह कैसे काम करता है:* `getSeries()` डेटा सीरीज़ का संग्रह लौटाता है; पाई चार्ट में आमतौर पर एक ही सीरीज़ होती है। `setExplosion(15)` स्लाइस को 15 pt बाहर की ओर ले जाता है, जिससे एक विज़ुअल हाइलाइट बनता है।

### अतिरिक्त फॉर्मेटिंग विकल्प (वैकल्पिक)

आप चार्ट को उसके `ChartData` और `ChartTitle` ऑब्जेक्ट्स को एक्सेस करके और अधिक कस्टमाइज़ कर सकते हैं:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

ये कॉल्स बुनियादी "Word में पाई चार्ट कैसे बनाएं" परिदृश्य के लिए आवश्यक नहीं हैं, लेकिन **Word दस्तावेज़ चार्ट API** की लचीलापन दर्शाते हैं।

## चरण 6: फॉर्मेटेड पाई चार्ट वाला दस्तावेज़ सहेजें

अंत में, दस्तावेज़ को डिस्क पर लिखें। ऐसी लोकेशन चुनें जहाँ आपका Java प्रोसेस लिख सके।

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

जब आप `PieChart.docx` को Microsoft Word में खोलेंगे, तो आपको पहला स्लाइस 15 pts द्वारा एक्सप्लोडेड पाई चार्ट, एक शीर्षक, और यदि आपने जोड़े हों तो डेटा लेबल्स दिखेंगे।

## परिणाम की जाँच करें

1. Word में जेनरेट की गई फ़ाइल खोलें।
2. पुष्टि करें कि चार्ट अपेक्षित आकार (≈5.5 × 4.2 इंच) में दिख रहा है।
3. जाँचें कि पहला स्लाइस बाकी से स्पष्ट रूप से अलग है (एक्सप्लोजन इफ़ेक्ट)।
4. यदि आपने शीर्षक या डेटा लेबल्स जोड़े हैं, तो सुनिश्चित करें कि वे सही ढंग से दिख रहे हैं।

यदि चार्ट गायब है या स्लाइस एक्सप्लोड नहीं हुआ है, तो दोबारा जाँचें कि आप Aspose.Words 24.10+ का उपयोग कर रहे हैं और `setExplosion` कॉल चार्ट बनने के बाद निष्पादित हो रही है।

## सामान्य समस्याएँ और उन्हें कैसे टालें

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| `NoSuchMethodError` for `setExplosion` | पुराने Aspose.Words संस्करण का उपयोग करना | 24.10 या बाद के संस्करण में अपग्रेड करें |
| Chart appears blank | कोई डेटा सीरीज़ नहीं जोड़ी गई या सीरीज़ खाली है | `setExplosion` कॉल करने से पहले कम से कम एक डेटा पॉइंट के साथ सीरीज़ को पॉपुलेट करें |
| File not found on save | आउटपुट डायरेक्टरी मौजूद नहीं है या लिखने की अनुमति नहीं है | डायरेक्टरी बनाएं (`new File("output").mkdirs()`) या लिखने योग्य पाथ चुनें |
| Chart size is too large for the page | चौड़ाई/ऊँचाई पेज मार्जिन से अधिक है | आकार घटाएँ (जैसे, 350 × 250 pt) या पेज मार्जिन समायोजित करें |

## पूर्ण, चलाने योग्य उदाहरण



## अब आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन संबंधित विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण-दर-चरण व्याख्याएँ शामिल हैं, जो आपको अतिरिक्त API फीचर्स में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन एप्रोच को एक्सप्लोर करने में मदद करेंगे।

- [Java में पाई स्लाइस को एक्सप्लोड कैसे करें – Aspose.Words चार्ट ट्यूटोरियल](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [Word में पाई चार्ट कैसे बनाएं और docx को PDF के रूप में सहेजें](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [Java का उपयोग करके Word दस्तावेज़ में पाई चार्ट कैसे डालें](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}