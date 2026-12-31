---
category: general
date: 2026-12-31
description: Lär dig hur du skapar ett tomt Word‑dokument, grupperar former och döljer
  dem med Java. Den här guiden täcker gruppering och dölja av former i Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: sv
lastmod: 2026-12-31
og_description: Skapa ett tomt Word-dokument, gruppera former och dölj dem med Java.
  Följ den här kompletta handledningen för att behärska hantering av former i Aspose.Words.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Skapa ett tomt Word‑dokument och hantera former i Java – steg‑för‑steg‑guide
schemas:
- author: Aspose
  dateModified: '2026-12-31'
  description: Learn how to create a blank Word document, group shapes, and hide them
    using Java. This guide covers shape grouping and hiding in Aspose.Words.
  headline: How to create a blank Word document and manipulate shapes with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Hur man skapar ett tomt Word-dokument och manipulerar former med Java
url: /sv/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Så skapar du ett tomt Word-dokument och manipulerar former med Java

Om du behöver **skapa ett tomt Word-dokument** som senare innehåller anpassade grafik, visar den här handledningen exakt hur. Du kommer att se hur du grupperar flera ritobjekt, döljer hela gruppen och slutligen sparar resultatet som en `.docx`-fil — allt med Java och Aspose.Words.

Utöver huvudmålet kommer vi att gå igenom **how to group shapes** och **how to hide shapes** så att de inte visas när dokumentet öppnas. I slutet av den här guiden har du ett återanvändbart kodexempel som du kan lägga in i vilket Java‑projekt som helst.

## Förutsättningar

| Krav | Orsak |
|------|-------|
| Java 17 eller senare | De senaste språkfunktionerna och bättre prestanda |
| Aspose.Words for Java 24.10 (eller nyare) | Tillhandahåller `Document`, `DocumentBuilder`, `GroupShape` och `Shape` API:erna som används i exemplet |
| Maven eller Gradle byggverktyg | Förenklar tillägg av Aspose.Words‑beroendet |
| En IDE som IntelliJ IDEA eller Eclipse | För enkel kompilering och felsökning |

Lägg till Aspose.Words‑beroendet i din `pom.xml` om du använder Maven:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Eller till `build.gradle` för Gradle:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## Steg 1: Skapa ett tomt Word-dokument

Det första steget är att instansiera ett tomt `Document`‑objekt. Detta objekt representerar hela Word‑filen och börjar utan något innehåll.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Varför detta är viktigt*: Ett tomt dokument ger dig en ren arbetsyta. `DocumentBuilder` förenklar insättning av former, stycken och andra noder utan att manuellt navigera i dokumentträdet.

## Steg 2: Infoga en gruppform för att hålla andra ritobjekt

En **group shape** fungerar som en behållare; varje form du lägger till den flyttas och formateras tillsammans. Detta är kärnan i **how to group shapes** i Aspose.Words.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Varför detta är viktigt*: Att gruppera former är användbart när du behöver behandla flera grafikobjekt som en enhet — t.ex. flytta en logotyp och dess bildtext tillsammans.

## Steg 3: Lägg till en rektangelform i gruppen

Nu skapar vi en rektangel, sätter dess dimensioner och fäster den i den tidigare skapade gruppen.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Varför detta är viktigt*: Genom att lägga till rektangeln i `GroupShape` ärver den gruppens synlighet och positionering. Du kan lägga till så många former du behöver — linjer, bilder, textrutor — med samma `appendChild`‑metod.

## Steg 4: Dölj hela gruppen så att den inte syns när dokumentet öppnas

Ibland behöver du lagra metadata eller platshållargrafik som ska förbli osynlig tills ett senare steg. Detta är kärnan i **how to hide shapes**.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Varför detta är viktigt*: Att sätta `Hidden` till `true` markerar gruppen som osynlig i Word‑gränssnittet. Formdata förblir i filen, vilket gör att du kan göra den synlig igen programatiskt senare om så behövs.

## Steg 5: Spara dokumentet till disk

Till sist sparas dokumentet till en plats du väljer. Filen kommer att innehålla den dolda gruppformen.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Varför detta är viktigt*: Sparande slutför alla ändringar. `output`‑mappen bör finnas eller så kan du skapa den programatiskt med `new File("output").mkdirs();`.

## Fullt, körbart exempel

När allt sätts ihop, här är ett självständigt Java‑program som du kan kompilera och köra direkt.

```java
import com.aspose.words.*;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class GroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Ensure output directory exists
        Path outDir = Path.of("output");
        if (!Files.exists(outDir)) {
            Files.createDirectory(outDir);
        }

        // 1️⃣ Create a blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Insert a group shape (400x300 points)
        GroupShape group = builder.insertGroupShape(400, 300);

        // 3️⃣ Create a rectangle (200x100 points) and add it to the group
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(200);
        rectangle.setHeight(100);
        group.appendChild(rectangle);

        // 4️⃣ Hide the whole group
        group.setHidden(true);

        // 5️⃣ Save the file
        String outputFile = outDir.resolve("GroupShapeExample.docx").toString();
        doc.save(outputFile);
        System.out.println("Document successfully created at: " + outputFile);
    }
}
```

**Förväntad output**

När du öppnar `GroupShapeExample.docx` i Microsoft Word visas dokumentet helt tomt eftersom gruppformen är dold. Om du inspekterar filen med Word‑verktyget “Selection Pane” (`Home → Editing → Select → Selection Pane…`) ser du en dold grupp med namnet “GroupShape”. Om du avmarkerar ögonikonen visas rektangeln.

## Vanliga frågor och hantering av kantfall

| Fråga | Svar |
|-------|------|
| *Kan jag göra gruppen synlig igen senare?* | Ja. Hämta gruppen via `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` och anropa `setHidden(false)`. |
| *Vad händer om jag behöver flera former i samma grupp?* | Anropa `group.appendChild(otherShape)` för varje extra form. Alla barn delar gruppens synlighet och transformation. |
| *Påverkar den dolda flaggan utskrift?* | Dolda former **skrivs inte ut** som standard, vilket stämmer överens med Words beteende. |
| *Finns det prestandapåverkan när många dolda grupper finns?* | Minimal. Dolda noder är fortfarande en del av dokumentträdet, men de ökar inte renderingstiden märkbart. |
| *Kan jag sätta andra egenskaper (t.ex. rotation) på gruppen?* | Absolut. Använd `group.setRotation(double angle)` eller `group.setLeft(double x)`, `group.setTop(double y)` för att ompositionera eller rotera hela gruppen. |

## Pro‑tips

- **Använd beskrivande namn**: Tilldela gruppen ett meningsfullt namn (`group.setName("LogoGroup")`) för att underlätta senare hämtning.
- **Batch-dölj/visa**: Om du behöver växla synlighet för flera grupper, loopa igenom dem och sätt `Hidden` i ett pass för att minska API‑anrop.
- **Kombinera med bokmärken**: Para dolda grupper med bokmärken för att skapa interaktiva mallar som kan avslöjas programatiskt baserat på användarens input.

## Nästa steg

Nu när du har bemästrat **create blank word document**, **how to group shapes** och **how to hide shapes**, kan du utforska:

- Lägga till bilder i en gruppform (`ShapeType.IMAGE`).
- Applicera kantlinjer och fyllningsfärger på former för rikare visuella element.
- Använda **Selection Pane** programatiskt för att lista alla dolda objekt.
- Konvertera den resulterande `.docx` till PDF samtidigt som dolda element bevaras (använd `doc.save("output.pdf")`).

Dessa tillägg låter dig bygga sofistikerade dokumentmallar, automatiserade rapportgeneratorer och dynamiska Word‑baserade UI‑komponenter.

---

*Du har lärt dig hur man skapar ett tomt Word‑dokument, grupperar ritobjekt, döljer dem och sparar filen med Java. Känn dig fri att anpassa koden för dina egna automatiseringsscenarier, och dela dina resultat i kommentarerna!*

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man skapar ett tomt Word-dokument och grupperar former i Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [Hur man skapar och infogar ellips- och rektangelformer i en gruppform i ett Word-dokument med Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Skapa ett Word-dokument programatiskt, lägg till och dölj en form i Java med Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)