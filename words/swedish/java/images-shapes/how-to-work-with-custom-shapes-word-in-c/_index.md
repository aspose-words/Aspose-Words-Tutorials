---
category: general
date: 2026-12-01
description: Lär dig hur du använder anpassade former i Word med C# för att infoga
  en rektangel, gruppera flera former och dölja en Word-form i ett Word‑dokument.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: sv
lastmod: 2026-12-01
og_description: Custom shapes word i C# låter dig infoga en rektangel, gruppera flera
  former och dölja en ordform med bara några rader kod.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Anpassade former i Word med C# – infoga, gruppera och dölja former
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
title: Hur man arbetar med anpassade former i Word i C#
url: /sv/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Så arbetar du med anpassade former i Word i C#

Om du behöver arbeta med anpassade former i ett .docx‑fil, visar den här guiden hela processen. Du kommer att lära dig hur du infogar en rektangel, grupperar flera former och döljer en Word‑form med hjälp av Aspose.Words för .NET.

Att skapa och hantera former i Word‑dokument känns ofta som en separat UI‑uppgift, men programmatisk kontroll ger dig repeterbara, automatiserade resultat. Denna handledning täcker allt du behöver, från projektuppsättning till ett fullt körbart exempel.

## Förutsättningar

* .NET 6.0 SDK eller senare installerat  
* Visual Studio 2022 (eller någon IDE som stödjer .NET)  
* En Aspose.Words för .NET-licens (gratis provversion fungerar för testning)  

Du behöver också en referens till NuGet‑paketet `Aspose.Words`:

```bash
dotnet add package Aspose.Words
```

## Skapa anpassade former i Word med C#

Det första steget är att skapa ett nytt `Document`‑objekt och en `DocumentBuilder`. Buildern ger dig metoder för att placera former var som helst i dokumentet.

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

`Document`‑klassen representerar hela .docx‑filen, medan `DocumentBuilder` fungerar som en markör som låter dig lägga till stycken, tabeller och former.

## Infoga en rektangel

För att demonstrera **infoga rektangel**, anropa `InsertShape` med `ShapeType.Rectangle`. Metoden tar emot formtypen samt dess bredd/höjd i punkter (1 pt = 1/72 tum).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

Rektangeln finns nu på den aktuella sidan. Du kan flytta den senare genom att justera dess `Left`‑ och `Top`‑egenskaper om så behövs.

## Infoga en ellips (valfritt)

En vanlig följeslagare till en rektangel är en ellips. Att lägga till en ellips följer samma mönster.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Båda formerna är oberoende objekt som du kan manipulera individuellt.

## Gruppera flera former

När du vill behandla flera former som en enhet, **grupperar du former** genom att skapa en `GroupShape`. Gruppen fungerar som en behållare; alla transformationer som appliceras på gruppen påverkar alla underordnade former.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

Vid detta tillfälle är rektangeln och ellipsen **grupperade tillsammans**. Du kan rotera, ändra storlek eller flytta gruppen som helhet.

## Dölj en Word‑form

Ibland behöver du att en form finns i dokumentstrukturen men förblir osynlig för läsaren. `Hidden`‑egenskapen implementerar **dölj Word‑form**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

När `Hidden` är `true` visas inte formen i det renderade dokumentet, men den finns kvar i XML‑filen. Detta är användbart för att lagra metadata eller platshållare som du senare kan avslöja programmässigt.

## Spara dokumentet som innehåller de grupperade formerna

Till sist, skriv dokumentet till disk. Filen kommer att innehålla den dolda gruppen, vilket du kan verifiera genom att öppna dokumentet i Microsoft Word och slå på “Visa dold text” (File → Options → Display).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

När programmet körs skapas `GroupedShapes.docx` i utdata‑mappen. När du öppnar filen visas inga synliga former eftersom gruppen är dold, men XML‑filen refererar fortfarande till rektangeln och ellipsen.

![Exempel på anpassade former i Word](https://example.com/images/custom-shapes-word.png "Exempel på anpassade former i Word")

*Skärmdumpen illustrerar den dolda gruppen (synlig endast när dold text är aktiverad).*

## Vanliga variationer och kantfall

### Lägga till fler än två former

Du kan lägga till valfritt antal former till en `GroupShape`. Anropa bara `groupShape.AppendChild` för varje ny form. Tänk på att varje barn måste skapas med samma `DocumentBuilder`‑instans; annars får du ett `ArgumentException`.

### Ändra synlighet efter sparning

Om du senare behöver visa en dold form, ladda dokumentet, lokalisera gruppen och sätt `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Positionera former relativt text

Som standard är infogade former förankrade till det stycke där buildern är placerad. För att förankra dem till en specifik sida eller marginal, justera egenskaperna `RelativeHorizontalPosition` och `RelativeVerticalPosition`.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Kompatibilitet med äldre Word‑versioner

Aspose.Words skriver det moderna Open XML‑formatet, som Word 2007 och senare kan läsa. Om du behöver stödja Word 2003, spara dokumentet som `.doc` istället för `.docx`. Form‑API:erna förblir desamma.

## Praktiska tips

* **Proffstips:** Sätt `Shape.WrapType = WrapType.None` när du vill att formen ska flyta ovanför text utan att påverka layouten.  
* **Se upp för:** Att lägga till en form i en grupp som redan innehåller samma form‑instans kommer att kasta ett `InvalidOperationException`. Skapa alltid en ny form innan du lägger till den.  
* **Prestanda‑notering:** Att gruppera många former kan öka filstorleken eftersom varje forms geometri lagras separat. Om du bara behöver en visuell sammansättning, överväg att rita en enda form med en komplex bana istället för en grupp.

## Fullständig källkod

Nedan är det kompletta, färdiga programmet. Kopiera det till ett nytt konsolprojekt, återställ NuGet‑paketet och kör.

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

När programmet körs skapas `GroupedShapes.docx`. När du öppnar filen i Word visas inga synliga former om inte dold text visas, vilket bekräftar att **dölj Word‑form** fungerade som förväntat.

## Slutsats

Du vet nu hur du använder **anpassade former i Word** i C# för att infoga en rektangel, **gruppa flera former**, och **dölja Word‑form** när det behövs. Det kompletta exemplet visar ett praktiskt arbetsflöde som du kan anpassa till mer komplexa dokumentgenererings‑scenarier, såsom dynamiska diagram, platshållare för senare data eller interaktiva mallar.

**Nästa steg**

* Utforska andra formtyper som `ShapeType.Polygon` eller `ShapeType.Line`.  
* Kombinera grupperade former med innehållskontroller för att skapa återanvändbara mallar.  
* Lär dig hur du exporterar dokumentet till PDF samtidigt som du bevarar formens egenskaper.

Känn dig fri att experimentera med koden, justera dimensioner eller lägga till text i formerna. Att behärska anpassade former i Word öppnar dörren till sofistikerad Word‑automatisering som går bortom vanlig text. Lycka till med kodandet!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man infogar form och grupperar flera former med Aspose.Words DocumentBuilder i C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Skapa rektangel och gruppera flera former i C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [Hur man grupperar former i Word med C# och Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}