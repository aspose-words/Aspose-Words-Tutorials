---
category: general
date: 2026-12-20
description: Lär dig hur du infogar en strukturerad dokumenttagg i ett Word‑dokument
  med Aspose.Words för Java – steg‑för‑steg‑kod, förklaringar och bästa praxis.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert structured document tag
- Aspose.Words for Java
- Java content control
- StructuredDocumentTag API
- DocumentBuilder usage
- Word document automation
language: sv
lastmod: 2026-12-20
og_description: Insert structured document tag in a Word file using Aspose.Words for
  Java. Follow this detailed tutorial to automate content controls with clean code.
og_image_alt: Screenshot of a Word document showing an inserted structured document
  tag (content control) created with Java
og_title: Insert structured document tag in Java – complete guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Learn how to insert structured document tag in a Word document using
    Aspose.Words for Java – step‑by‑step code, explanations, and best practices.
  headline: How to insert structured document tag in Java
  type: TechArticle
- description: Learn how to insert structured document tag in a Word document using
    Aspose.Words for Java – step‑by‑step code, explanations, and best practices.
  name: How to insert structured document tag in Java
  steps:
  - name: Expected output
    text: '| Location in Word | Visual result | |------------------|---------------|
      | Document body | A gray‑shaded text box containing **John Doe** (or the placeholder
      if you removed `setText`). | | Tag properties | Title = *CustomerName*, Placeholder
      = *Enter name here*, Locked = *true* (if you enabled lock'
  - name: 1. Inserting other tag types
    text: 'The `StructuredDocumentTagType` enum includes several options:'
  - name: 2. Adding the tag inside a table cell
    text: 'If you need the SDT inside a table, first create the table with `DocumentBuilder`,
      move the cursor to the desired cell, then call `insertStructuredDocumentTag`.
      Example:'
  - name: 3. Repeating tags for data‑driven scenarios
    text: When generating a form for multiple customers, loop over your data collection
      and insert a new tag for each record. Ensure each tag gets a unique title (e.g.,
      `CustomerName_1`, `CustomerName_2`) to avoid collisions during later extraction.
  - name: 4. Extracting data from an existing document
    text: 'If you receive a completed form, you can read the values back:'
  type: HowTo
tags:
- Aspose.Words
- Java
- StructuredDocumentTag
title: Hur man infogar strukturerad dokumenttagg i Java
url: /sv/java/using-document-elements/how-to-insert-structured-document-tag-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Infoga strukturerad dokumenttagg i Java – komplett guide

Om du behöver **infoga strukturerad dokumenttagg** i en Word‑fil, visar den här handledningen exakt hur du gör det med Aspose.Words för Java. Du får ett färdigt exempel som kan köras, en tydlig förklaring av varje rad och tips för att utöka lösningen till verkliga scenarier.

Att programatiskt skapa innehållskontroller tar bort manuell redigering och gör dokumentautomatisering pålitlig. I stegen nedan täcker vi allt från att initiera dokumentet till att spara den slutgiltiga .docx‑filen, och vi kommer också att diskutera vanliga variationer såsom upprepade taggar, låsning av innehåll och hantering av olika taggtyper.

## Förutsättningar

* Java 17 eller nyare installerat.
* Maven eller Gradle för att hantera beroenden.
* En Aspose.Words för Java‑licens (eller en gratis utvärderingsnyckel) – biblioteket fungerar utan licens men lägger till ett vattenmärke.
* Grundläggande kunskap om Java och objektorienterad programmering.

## Steg 1: Lägg till Aspose.Words för Java i ditt projekt

Om du använder Maven, lägg till följande beroende i din `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.9</version> <!-- use the latest stable version -->
</dependency>
```

För Gradle, placera detta i `build.gradle`:

```groovy
implementation 'com.aspose:aspose-words:24.9'
```

> **Proffstips:** Använd alltid den senaste versionen för att dra nytta av buggfixar och nya `StructuredDocumentTag`‑funktioner.

## Steg 2: Skapa ett tomt dokument och en `DocumentBuilder`

`DocumentBuilder`‑klassen ger dig ett flytande API för att infoga element i ett `Document`. Först, skapa en tom `Document` och bind en builder till den:

```java
import com.aspose.words.*;

public class InsertSDTDemo {
    public static void main(String[] args) throws Exception {
        // Step 2.1: Create a new empty Word document
        Document document = new Document();

        // Step 2.2: Initialise DocumentBuilder to edit the document
        DocumentBuilder builder = new DocumentBuilder(document);
```

*Varför detta är viktigt:* Ett tomt `Document` ger en ren arbetsyta, medan `DocumentBuilder` spårar den aktuella infogningspunkten, vilket gör det efterföljande anropet `insertStructuredDocumentTag` enkelt.

## Steg 3: Infoga en vanlig text Structured Document Tag (SDT)

Nu använder vi **StructuredDocumentTag‑API** för att infoga en innehållskontroll av typen `PLAIN_TEXT`. Argumentet `true` talar om för Aspose.Words att visa taggen som en platshållare när dokumentet öppnas i Microsoft Word.

```java
        // Step 3: Insert a plain‑text Structured Document Tag (content control)
        StructuredDocumentTag plainTextTag = builder.insertStructuredDocumentTag(
                StructuredDocumentTagType.PLAIN_TEXT, true);
```

Det returnerade `plainTextTag`‑objektet representerar den nyss skapade kontrollen och låter dig anpassa dess egenskaper.

## Steg 4: Ställ in taggens titel och platshållare

En titel är det interna namn du kan referera till senare (t.ex. vid datautvinning). Platshållaren är den grå hint‑texten som visas för användaren.

```java
        // Step 4.1: Set a friendly title for later identification
        plainTextTag.setTitle("CustomerName");

        // Step 4.2: Define the placeholder that appears in Word
        plainTextTag.setPlaceholderName("Enter name here");
```

Att ange en tydlig titel följer bästa praxis för **Word‑dokumentautomatisering**, eftersom det möjliggör pålitlig databindning och extraktion.

## Steg 5: Ange standardtext (valfritt)

Om du vill att taggen ska innehålla initialt innehåll, anropa `setText`. Detta steg är valfritt; om du utelämnar det kommer platshållaren att vara synlig.

```java
        // Step 5: Populate the tag with default text
        plainTextTag.setText("John Doe");
```

Du kan också låsa taggen för att förhindra att användare redigerar innehållet:

```java
        // Optional: lock the content so it cannot be changed in Word
        plainTextTag.setLockContentControl(true);
```

## Steg 6: Spara dokumentet

Slutligen, skriv dokumentet till disk. Välj en sökväg som din applikation kan skriva till, och använd `.docx`‑extensionen för maximal kompatibilitet.

```java
        // Step 6: Save the document with the inserted SDT
        document.save("output/CustomerForm.docx");
    }
}
```

När programmet körs skapas `CustomerForm.docx`. När du öppnar den i Microsoft Word ser du en vanlig text‑innehållskontroll med titeln **CustomerName**, förifylld med “John Doe”, och en platshållare som visar “Enter name here”.

### Förväntat resultat

| Plats i Word      | Visuellt resultat |
|-------------------|-------------------|
| Dokumentkropp     | En gråtonad textruta som innehåller **John Doe** (eller platshållaren om du tog bort `setText`). |
| Taggens egenskaper| Titel = *CustomerName*, Platshållare = *Enter name here*, Låst = *true* (om du aktiverade låsning). |

## Variationer och specialfall

### 1. Infoga andra taggtyper

`StructuredDocumentTagType`‑enumet innehåller flera alternativ:

| Type                | Användningsfall |
|---------------------|-----------------|
| `RICH_TEXT`         | Flerradig formaterad text |
| `DATE`              | Datumväljarkontroll |
| `CHECKBOX`          | Booleskt flagg |
| `COMBO_BOX`         | Rullgardinslista |
| `DROP_DOWN_LIST`    | Fördefinierad lista med värden |

Byt ut `PLAIN_TEXT` i anropet `insertStructuredDocumentTag` mot någon av ovanstående för att passa ditt scenario.

### 2. Lägg till taggen i en tabellcell

Om du behöver SDT i en tabell, skapa först tabellen med `DocumentBuilder`, flytta markören till önskad cell och anropa sedan `insertStructuredDocumentTag`. Exempel:

```java
builder.startTable();
builder.insertCell();
builder.write("Name:");
builder.insertCell();               // second cell
StructuredDocumentTag cellTag = builder.insertStructuredDocumentTag(
        StructuredDocumentTagType.PLAIN_TEXT, true);
cellTag.setTitle("TableCustomerName");
builder.endRow();
builder.endTable();
```

### 3. Upprepade taggar för datadrivna scenarier

När du genererar ett formulär för flera kunder, loopa över din datainsamling och infoga en ny tagg för varje post. Se till att varje tagg får en unik titel (t.ex. `CustomerName_1`, `CustomerName_2`) för att undvika kollisioner vid senare extraktion.

```java
int index = 1;
for (String name : customerNames) {
    StructuredDocumentTag tag = builder.insertStructuredDocumentTag(
            StructuredDocumentTagType.PLAIN_TEXT, true);
    tag.setTitle("CustomerName_" + index);
    tag.setText(name);
    index++;
}
```

### 4. Extrahera data från ett befintligt dokument

Om du får ett ifyllt formulär kan du läsa tillbaka värdena:

```java
for (StructuredDocumentTag tag : (Iterable<StructuredDocumentTag>) document.getChildNodes(
        NodeType.STRUCTURED_DOCUMENT_TAG, true)) {
    System.out.println(tag.getTitle() + ": " + tag.getText());
}
```

Detta demonstrerar hela rundresan: **infoga strukturerad dokumenttagg**, låt en användare fylla i den, och sedan **läsa taggens värde**.

## Vanliga fallgropar och hur du undviker dem

| Fallgrop                                                                 | Lösning |
|--------------------------------------------------------------------------|---------|
| Glömmer att anropa `builder.moveToDocumentEnd()` innan en andra tagg infogas. | Flytta markören explicit eller skapa en ny `DocumentBuilder`‑instans för varje infogningspunkt. |
| Använder en föråldrad Aspose.Words‑version som saknar stöd för `StructuredDocumentTag`. | Uppgradera till det senaste biblioteket (t.ex. 24.9) och kompilera om. |
| Sparar till en skrivskyddad katalog, vilket orsakar ett `IOException`. | Verifiera skrivbehörigheter eller välj en temporär mapp (`System.getProperty("java.io.tmpdir")`). |
| Låser inte taggen när innehållet måste förbli oförändrat. | Anropa `setLockContentControl(true)` eller `setLockContents(true)` efter behov. |

## Fullständig källkod (körbar)

```java
import com.aspose.words.*;

public class InsertSDTDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new empty document
        Document document = new Document();

        // Initialise DocumentBuilder to edit the document
        DocumentBuilder builder = new DocumentBuilder(document);

        // Step 3: Insert a plain‑text Structured Document Tag (content control)
        StructuredDocumentTag plainTextTag = builder.insertStructuredDocumentTag(
                StructuredDocumentTagType.PLAIN_TEXT, true);

        // Step 4: Set title and placeholder
        plainTextTag.setTitle("CustomerName");
        plainTextTag.setPlaceholderName("Enter name here");

        // Step 5: Provide default text (optional)
        plainTextTag.setText("John Doe");

        // Optional: lock the tag so users cannot modify it
        plainTextTag.setLockContentControl(true);

        // Step 6: Save the document
        document.save("output/CustomerForm.docx");
    }
}
```

Spara filen som `InsertSDTDemo.java`, kompilera med `javac` och kör med `java InsertSDTDemo`. Mappen `output` kommer att innehålla `CustomerForm.docx` med den infogade **structured document tag**.

## Slutsats

Du vet nu hur du **infogar strukturerad dokumenttagg** i ett Word‑dokument med Aspose.Words för Java. Handledningen täckte skapandet av dokumentet, användning av `DocumentBuilder`, konfigurering av `StructuredDocumentTag` (titel, platshållare, standardtext, låsning) och sparande av resultatet. Du såg också variationer för andra taggtyper, tabellinfogning, upprepade taggar och datautvinning.

Nästa steg är att utforska relaterade ämnen som **Java content control**‑validering, **Word‑dokumentautomatisering** med kopplad utskrift (mail‑merge) och att integrera lösningen i en Spring Boot‑REST‑endpoint som genererar personliga kontrakt i realtid. Experimentera med olika taggtyper för att bygga rika, interaktiva Word‑formulär som passar ditt affärsflöde.

## Vad bör du lära dig härnäst?

Följande handledningar täcker närliggande ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Använda Structured Document Tags (SDT) i Aspose.Words för Java](/words/english/java/document-manipulation/using-structured-document-tags/)
- [Hur man skapar strukturerad dokumenttagg i Java med Aspose.Words](/words/english/java/using-document-elements/how-to-create-structured-document-tag-in-java-using-aspose-w/)
- [Hur man lägger till innehållskontroll i ett Word‑dokument med Aspose.Words](/words/english/net/programming-with-sdt/how-to-add-content-control-word-in-a-word-document-using-asp/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}