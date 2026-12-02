---
category: general
date: 2026-12-01
description: Leer hoe je aangepaste Word‑vormen in C# gebruikt om een rechthoekvorm
  in te voegen, meerdere vormen te groeperen en een Word‑vorm te verbergen in een
  Word‑document.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: nl
lastmod: 2026-12-01
og_description: Custom Shapes Word in C# laat je een rechthoekvorm invoegen, meerdere
  vormen groeperen en een Word‑vorm verbergen met slechts een paar regels code.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Aangepaste vormen in Word met C# – invoegen, groeperen en verbergen
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Hoe werk je met aangepaste vormen in Word in C#
url: /nl/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe werk je met aangepaste vormen in Word in C#

Als je met aangepaste vormen in een .docx‑bestand moet werken, laat deze gids je het volledige proces zien. Je leert hoe je een rechthoekvorm invoegt, meerdere vormen groepeert en een Word‑vorm verbergt met Aspose.Words voor .NET.

Het maken en beheren van vormen in Word‑documenten voelt vaak als een aparte UI‑taak, maar programmatische controle biedt herhaalbare, geautomatiseerde resultaten. Deze tutorial behandelt alles wat je nodig hebt, van projectconfiguratie tot een volledig uitvoerbaar voorbeeld.

## Vereisten

* .NET 6.0 SDK of later geïnstalleerd  
* Visual Studio 2022 (of een IDE die .NET ondersteunt)  
* Een Aspose.Words for .NET-licentie (de gratis proefversie werkt voor testen)  

Je hebt ook een referentie nodig naar het `Aspose.Words` NuGet‑pakket:

```bash
dotnet add package Aspose.Words
```

## Aangepaste vormen maken in Word met C#

De eerste stap is het maken van een nieuw `Document`‑object en een `DocumentBuilder`. De builder biedt methoden om vormen overal in het document te plaatsen.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`Document`‑klasse vertegenwoordigt het volledige .docx‑bestand, terwijl `DocumentBuilder` werkt als een cursor waarmee je alinea's, tabellen en vormen kunt toevoegen.

## Een rechthoekvorm invoegen

Om **een rechthoekvorm in te voegen** te demonstreren, roep je `InsertShape` aan met `ShapeType.Rectangle`. De methode neemt het vormtype en de breedte/hoogte in punten (1 pt = 1/72 inch).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

De rechthoek bevindt zich nu op de huidige pagina. Je kunt deze later verplaatsen door de `Left`‑ en `Top`‑eigenschappen aan te passen indien nodig.

## Een ellipsvorm invoegen (optioneel)

Een veelvoorkomende aanvulling op een rechthoek is een ellips. Het toevoegen van een ellips volgt hetzelfde patroon.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Beide vormen zijn onafhankelijke objecten die je afzonderlijk kunt manipuleren.

## Meerdere vormen groeperen

Wanneer je meerdere vormen als één eenheid wilt behandelen, **groepeer je vormen** door een `GroupShape` te maken. De groep fungeert als een container; elke transformatie die op de groep wordt toegepast, beïnvloedt alle onderliggende vormen.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

Op dit punt zijn de rechthoek en ellips **samengegroepeerd**. Je kunt de groep roteren, van grootte wijzigen of als geheel verplaatsen.

## Een Word‑vorm verbergen

Soms moet een vorm bestaan in de documentstructuur maar onzichtbaar blijven voor de lezer. De eigenschap `Hidden` implementeert **een Word‑vorm verbergen**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

Wanneer `Hidden` `true` is, verschijnt de vorm niet in het gerenderde document, maar blijft hij wel in de XML aanwezig. Dit is handig voor het opslaan van metadata of tijdelijke aanduidingen die je later programmatisch zichtbaar maakt.

## Het document met de gegroepeerde vormen opslaan

Schrijf tenslotte het document naar schijf. Het bestand bevat de verborgen groep, die je kunt verifiëren door het document in Microsoft Word te openen en “Verborgen tekst weergeven” in te schakelen (Bestand → Opties → Weergave).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

Het uitvoeren van het programma maakt `GroupedShapes.docx` aan in de uitvoermap. Het openen van het bestand toont geen zichtbare vormen omdat de groep verborgen is, maar de XML verwijst nog steeds naar de rechthoek en ellips.

![Voorbeeld van aangepaste vormen in Word](https://example.com/images/custom-shapes-word.png "Voorbeeld van aangepaste vormen in Word")

*De screenshot illustreert de verborgen groep (alleen zichtbaar wanneer verborgen tekst is ingeschakeld).*

## Veelvoorkomende variaties en randgevallen

### Meer dan twee vormen toevoegen

Je kunt een willekeurig aantal vormen aan een `GroupShape` toevoegen. Roep gewoon `groupShape.AppendChild` aan voor elke nieuwe vorm. Houd er rekening mee dat elk kind moet worden gemaakt met dezelfde `DocumentBuilder`‑instantie; anders krijg je een `ArgumentException`.

### Zichtbaarheid wijzigen na opslaan

Als je later een verborgen vorm wilt onthullen, laad je het document, zoek je de groep en stel je `Hidden = false` in.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Vormen positioneren ten opzichte van tekst

Standaard worden ingevoegde vormen verankerd aan de alinea waar de builder zich bevindt. Om ze te verankeren aan een specifieke pagina of marge, pas je de eigenschappen `RelativeHorizontalPosition` en `RelativeVerticalPosition` aan.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Compatibiliteit met oudere Word‑versies

Aspose.Words schrijft het moderne Open XML‑formaat, dat Word 2007 en later kan lezen. Als je Word 2003 moet ondersteunen, sla je het document op als `.doc` in plaats van `.docx`. De shape‑API's blijven hetzelfde.

## Praktische tips

* **Pro tip:** Stel `Shape.WrapType = WrapType.None` in wanneer je wilt dat de vorm zweeft boven tekst zonder de lay-out te beïnvloeden.  
* **Let op:** Het toevoegen van een vorm aan een groep die al dezelfde vorm‑instantie bevat, zal een `InvalidOperationException` veroorzaken. Maak altijd een nieuwe vorm aan voordat je deze toevoegt.  
* **Prestatienota:** Het groeperen van veel vormen kan de bestandsgrootte vergroten omdat de geometrie van elke vorm afzonderlijk wordt opgeslagen. Als je alleen een visueel composiet nodig hebt, overweeg dan om één vorm met een complex pad te tekenen in plaats van een groep.

## Volledige broncode

Hieronder staat het volledige, kant‑klaar programma. Kopieer het naar een nieuw console‑project, herstel het NuGet‑pakket en voer het uit.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

Het uitvoeren van het programma genereert `GroupedShapes.docx`. Het openen van het bestand in Word toont geen zichtbare vormen tenzij verborgen tekst wordt weergegeven, wat bevestigt dat **een Word‑vorm verbergen** werkt zoals verwacht.

## Conclusie

Je weet nu hoe je **aangepaste vormen in Word** in C# kunt gebruiken om een rechthoekvorm in te voegen, **meerdere vormen te groeperen**, en **een Word‑vorm te verbergen** wanneer nodig. Het volledige voorbeeld toont een praktische workflow die je kunt aanpassen aan complexere document‑generatiescenario's, zoals dynamische diagrammen, tijdelijke aanduidingen voor latere gegevens, of interactieve sjablonen.

**Volgende stappen**

* Verken andere vormtypen zoals `ShapeType.Polygon` of `ShapeType.Line`.  
* Combineer gegroepeerde vormen met content‑controls om herbruikbare sjablonen te maken.  
* Leer hoe je het document naar PDF exporteert terwijl je vormeigenschappen behoudt.

Voel je vrij om met de code te experimenteren, afmetingen aan te passen of tekst binnen de vormen toe te voegen. Het beheersen van aangepaste vormen in Word opent de deur naar geavanceerde Word‑automatisering die verder gaat dan platte tekst. Veel programmeerplezier!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe een vorm in te voegen en meerdere vormen te groeperen met Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Rechthoekvorm maken en meerdere vormen groeperen in C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [Hoe vormen te groeperen in Word met C# en Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}