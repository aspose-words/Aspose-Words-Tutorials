---
category: general
date: 2026-11-28
description: dölj bildord i ett Word-dokument med Java – steg‑för‑steg‑guide som innehåller
  kod för att dölja bild, hur man döljer bild, tar bort bildord och gör formen osynlig.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- hide image word
- how to hide picture
- remove image word
- make shape invisible
- hide picture code
language: sv
lastmod: 2026-11-28
og_description: Göm bildord i ett Word‑dokument med Java. Följ den här handledningen
  för att lära dig kod för att dölja bild, hur du döljer en bild, ta bort bildord
  och göra formen osynlig.
og_image_alt: Screenshot of a Word document after hide image word operation
og_title: Dölj bildord i Word med Java – komplett kodguide
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: hide image word in a Word document with Java – step‑by‑step guide that
    includes hide picture code, how to hide picture, remove image word and make shape
    invisible.
  headline: How to hide image word in a Word document using Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Hur man döljer bildord i ett Word-dokument med Java
url: /sv/java/images-shapes/how-to-hide-image-word-in-a-word-document-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Så döljer du bildord i ett Word-dokument med Java

Om du behöver **dölja bildord** i ett Word-dokument, visar den här guiden exakt hur du gör det med Java. Du kommer också att lära dig **hur du döljer bild** programatiskt, se **kod för att dölja bild**, och förstå hur du **tar bort bildord** eller **gör form osynlig** när det behövs.

I den här handledningen kommer du:

* Ladda en `.docx`-fil med Aspose.Words för Java.  
* Hitta den första bilden (eller någon form) i dokumentet.  
* Ställ in formens `hidden`-egenskap så att bilden inte visas i UI.  
* Spara den modifierade filen samtidigt som allt annat innehåll bevaras.

Stegen fungerar med Aspose.Words 23.12 (den senaste versionen vid skrivandet) och kräver bara en Java‑runtime 8 eller nyare.

## Förutsättningar

* Java 8 eller nyare installerat.  
* Maven eller Gradle för beroendehantering (exemplet använder Maven).  
* Aspose.Words för Java‑biblioteket – lägg till följande beroende i din `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>23.12</version>
</dependency>
```

* Ett Word‑dokument (`input.docx`) som innehåller minst en bild eller form som du vill dölja.

## Dölja bildord med Aspose.Words

Kärnan i lösningen är några API‑anrop som **döljer bildord** genom att markera formen som dold. Samma tillvägagångssätt uppfyller även kravet **gör form osynlig**.

```java
import com.aspose.words.*;

public class HideImageWordExample {
    public static void main(String[] args) throws Exception {
        // Step 1: Load the Word document
        Document doc = new Document("YOUR_DIRECTORY/input.docx");

        // Step 2: Retrieve the first shape (e.g., a picture) in the document
        Shape picture = (Shape) doc.getChild(NodeType.SHAPE, 0, true);
        if (picture == null) {
            System.out.println("No shape found – nothing to hide.");
            return;
        }

        // Step 3: Hide the shape so it will not be visible in the UI
        picture.setHidden(true);

        // Step 4: Save the modified document
        doc.save("YOUR_DIRECTORY/output.docx");
        System.out.println("Document saved. The image is now hidden.");
    }
}
```

### Varför detta fungerar

* `Document.getChild(NodeType.SHAPE, 0, true)` går igenom dokumentträdet och returnerar den första `Shape`‑noden, som representerar bilder, teckningar eller någon grafisk objekt.  
* `Shape.setHidden(true)` sätter den underliggande Word‑*Hidden*-attributet. Ordbehandlare behandlar dolda objekt som osynliga i UI samtidigt som de behåller dem i filstrukturen, vilket uppfyller **gör form osynlig**.  
* När dokumentet sparas skrivs det uppdaterade attributet tillbaka till `.docx`‑paketet, så alla program som respekterar den dolda flaggan (t.ex. Microsoft Word, LibreOffice) inte visar bilden.

## Så döljer du bild programatiskt

Om du föredrar att rikta in dig på bilder efter namn, alternativ bildtyp eller ett specifikt stycke, kan du iterera över alla former och bara dölja de som matchar. Detta demonstrerar **hur du döljer bild**‑mönstret och bygger vidare på den grundläggande **kod för att dölja bild**.

```java
for (Shape shape : (Iterable<Shape>) doc.getChildNodes(NodeType.SHAPE, true)) {
    if (shape.getShapeType() == ShapeType.IMAGE) {
        // Optional: hide only pictures that contain a specific file name
        String fileName = shape.getImageData().getFileName();
        if (fileName != null && fileName.endsWith(".png")) {
            shape.setHidden(true);
        }
    }
}
```

*Loopen itererar genom varje form, kontrollerar om den är en bild och döljer den sedan baserat på anpassade kriterier. Detta är användbart när du bara behöver **ta bort bildord** under vissa förhållanden.*

## Ta bort bildord från dokumentet

Ibland kan du vilja radera bilden helt istället för att bara dölja den. Följande kodsnutt visar hur du **tar bort bildord** samtidigt som den omgivande texten förblir intakt.

```java
// Remove the shape from its parent node
Node parent = picture.getParentNode();
if (parent != null) {
    parent.removeChild(picture);
}
```

*Att ta bort noden eliminerar bilddata från dokumentpaketet, vilket kan minska filstorleken om många bilder tas bort.*

## Gör form osynlig – ytterligare alternativ

Word stöder också en *Visible*-egenskap på former. Att sätta `Visible` till `false` är ett annat sätt att uppnå **gör form osynlig**‑effekten, särskilt för äldre dokument som ignorerar den dolda flaggan.

```java
picture.setVisible(false);
```

*Använd denna egenskap när du stöter på ett dokument som fortfarande visar dolda bilder i vissa visare.*

## Kod för att dölja bild förklarad rad för rad

| Line | Explanation |
|------|-------------|
| `Document doc = new Document("YOUR_DIRECTORY/input.docx");` | Läser in käll‑`.docx`‑filen i minnet. |
| `Shape picture = (Shape) doc.getChild(NodeType.SHAPE, 0, true);` | Hämtar den första formen (vanligtvis den första bilden). |
| `picture.setHidden(true);` | Markerar formen som dold, vilket uppfyller kravet **dölja bildord**. |
| `doc.save("YOUR_DIRECTORY/output.docx");` | Skriver det modifierade dokumentet till disk och bevarar den dolda attributet. |

När programmet körs produceras `output.docx` där den ursprungliga bilden är osynlig i Words UI men fortfarande finns i filen, så att du kan avdölj den senare om så behövs.

## Förväntat resultat

Öppna `output.docx` i Microsoft Word:

* Bilden som ursprungligen var synlig har nu utelämnats från sidvyn.  
* Om du aktiverar “Visa dold text” (Word → Alternativ → Visning) kommer den dolda bilden att visas igen, vilket bekräftar att formen bara var dold, inte borttagen.  

Detta beteende matchar avsikten med **kod för att dölja bild** och visar hur du **gör form osynlig** utan att förlora den underliggande datan.

## Vanliga fallgropar och pro‑tips

* **Null‑kontroller** – Verifiera alltid att `doc.getChild(NodeType.SHAPE, …)` returnerar ett icke‑null‑objekt; annars får du ett `NullPointerException`.  
* **Flera bilder** – Exemplet döljer bara den första formen. Använd itereringsmönstret från avsnittet **hur du döljer bild** när dokument innehåller flera bilder.  
* **Prestanda** – För mycket stora dokument, överväg att bara ladda de sektioner som behövs med `LoadOptions` för att minska minnesanvändning.  
* **Kompatibilitet** – Den dolda flaggan respekteras av Word 2010 och senare. Äldre visare kan fortfarande visa bilden; i så fall, använd `setVisible(false)` som en reserv.

## Slutsats

Du vet nu hur du **döljer bildord** i ett Word‑dokument med Java, hur du skriver **kod för att dölja bild**, och hur du **tar bort bildord** eller **gör form osynlig** när ditt scenario kräver det. Genom att utnyttja Aspose.Words för Java förblir lösningen kortfattad, pålitlig och enkel att integrera i större automatiseringspipeline.

**Nästa steg**

* Utforska Aspose.Words‑API:et för att dölja eller avdölja former villkorligt baserat på anpassad metadata.  
* Kombinera denna teknik med dokumentkonvertering (t.ex. DOCX → PDF) för att skapa rena PDF‑filer utan dolda grafik.  
* Titta på **hur du döljer bild**‑mönstret för andra filtyper som Excel eller PowerPoint med motsvarande Aspose‑bibliotek.

Lycka till med kodningen!

## Vad bör du lära dig härnäst?

- [Skapa nytt Word-dokument med en dold bild – steg‑för‑steg guide](/words/english/java/images-shapes/create-new-word-document-with-a-hidden-picture-step-by-step/)
- [Skapa Word-dokument Java – Infoga och dölja bilder med Aspose.Words](/words/english/java/images-shapes/create-word-document-java-insert-and-hide-images-with-aspose/)
- [Hur man döljer form i ett Word-dokument med Java](/words/english/java/images-shapes/how-to-hide-shape-in-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}